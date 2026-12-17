# Secure Django Portfolio on AWS
 
A Django portfolio site deployed on AWS with no public server and no admin page on the internet. Visitors reach the site only through CloudFront. The admin is reachable only through an IAM-authenticated SSM tunnel. The server has no outbound internet access while it runs.
 
**Status:** Built and tested, then removed and imported into Terraform to avoid ongoing cost. The screenshots show the site and its controls while it ran.
 
**Evidence:** screenshots of every control working are in the [evidence gallery](docs/evidence/README.md), starting with [what a guest can reach and how the admin gets in](docs/evidence/README.md#live-site-guest-and-admin).
 
The site runs on a separate multi-account platform: [aws-landing-zone](https://github.com/emmanuelal99/aws-landing-zone). What the portfolio expects from that platform is listed in [platform-dependencies.md](docs/platform-dependencies.md).
 
## Architecture
 
<img src="docs/architecture.png" alt="Architecture of the secure Django portfolio on AWS" width="600">
 
The diagram source is [architecture.svg](docs/architecture.svg).
 
**How a visitor's request travels:**
 
1. The browser connects to CloudFront over HTTPS. Plain HTTP is redirected to HTTPS.
2. Requests for `/admin` or `/dashboard` are stopped at the edge with `403 Forbidden`.
3. Requests for `/media/*` go to the private S3 bucket, which only this distribution can read.
4. Everything else goes through a CloudFront VPC origin to the EC2 instance in a private subnet, on port 8000.
5. On the instance, the public Django container answers. It does not contain the admin.
 
**How the admin gets in:** an IAM-authenticated SSM port-forwarding tunnel from a laptop to `localhost:8001` on the instance, where the admin container listens. Nothing on the network can reach it.
 
## AWS resources used
 
### Managed by this repository (Terraform, 20 resources)
 
All defined in [terraform/main.tf](terraform/main.tf), in the Dev account, region `eu-west-2`.
 
| Area | Resource | Name | Purpose |
|---|---|---|---|
| **Compute** | EC2 instance | `portfolio` | `t4g.small` (Graviton, arm64) in the private subnet. No public IP, no key pair, IMDSv2 only, termination protection on. |
| | EBS volume (root) | `portfolio` | 20 GB `gp3`, encrypted. Holds the operating system, Docker images and the PostgreSQL data. |
| | Security group | `portfolio-app-sg` | Inbound port 8000 from the CloudFront VPC origin service group only. No SSH. Outbound HTTPS only. |
| **Identity** | IAM role | `portfolio-ec2-role` | The instance's identity. No access keys anywhere. |
| | Instance profile | `portfolio-ec2-role` | Attaches the role to the instance. |
| | Managed policy attachment | `AmazonSSMManagedInstanceCore` | Lets Session Manager reach the instance (sessions and the admin tunnel). |
| | Inline policy | `portfolio-app-access` | Read its own parameters (`/portfolio/prod/*`), read and write its own bucket, pull its own image only. |
| **Container registry** | ECR repository | `portfolio` | Stores the app image. Immutable tags, scan on push, AES-256 encryption. |
| | ECR lifecycle policy | | Deletes untagged images after 7 days and keeps the 10 most recent images. |
| **Media storage** | S3 bucket | `portfolio-media-<account>-eu-west-2-an` | Images uploaded through the admin page (`media/projects/<year>/<month>/`). |
| | Block Public Access | | All four settings on. |
| | Ownership controls | | ACLs disabled (`BucketOwnerEnforced`). |
| | Default encryption | | SSE-S3 (AES-256) with a bucket key. Customer-provided keys (SSE-C) blocked. |
| | Versioning | | On, so an overwritten or deleted image can be recovered. |
| | Bucket policy | | Denies any request without HTTPS. Allows `s3:GetObject` only for this CloudFront distribution. |
| **CloudFront** | Distribution | `portfolio-site` | The only public entry point. HTTP/2, IPv6, HTTPS redirect, default `*.cloudfront.net` certificate. |
| | VPC origin | `portfolio-vpc-origin` | Connects CloudFront to the private instance on port 8000, with no public IP or load balancer. |
| | Origin access control | `portfolio-media-oac` | Signs CloudFront's requests to S3, so only this distribution can read the bucket. |
| | CloudFront function | `portfolio-block-admin` | Returns `403` for `/admin*` and `/dashboard*` at the edge. |
| | Origin request policy | `portfolio-django-origin` | Forwards `Host`, `CloudFront-Forwarded-Proto` and query strings to Django. No cookies. |
| | Response headers policy | `portfolio-security-headers` | HSTS (1 year), `nosniff`, `X-Frame-Options: DENY`, `strict-origin-when-cross-origin`. |
 
**CloudFront routing (in order):**
 
| Path | Goes to | Caching |
|---|---|---|
| `/admin*`, `/dashboard*` | Blocked by the edge function (`403`) | None |
| `/media/*` | S3 bucket through OAC | `Managed-CachingOptimized` |
| `/static/*` | Django (WhiteNoise) | `Managed-CachingOptimized` |
| Everything else | Django | `Managed-CachingDisabled` |
 
### Created by hand, not in Terraform
 
| Resource | Name | Purpose |
|---|---|---|
| SSM Parameter Store, SecureString | `/portfolio/prod/django_secret_key` | Django secret key |
| SSM Parameter Store, SecureString | `/portfolio/prod/db_password` | PostgreSQL password |
| SSM Parameter Store, String | `/portfolio/prod/cloudfront_domain` | The site's `*.cloudfront.net` domain |
| SSM Parameter Store, String | `/portfolio/prod/media_bucket` | The media bucket name |
 
These stay out of Terraform on purpose: importing SecureString parameters would store the secrets in plain text in the Terraform state.
 
### Read from AWS or the landing zone, never managed here
 
| Resource | Owner | Used for |
|---|---|---|
| VPC `portfolio-vpc` | Landing zone | The network the instance and security group sit in |
| Private subnet `portfolio-private-a` | Landing zone | Where the instance runs |
| Private route table and S3 gateway endpoint | Landing zone | Media uploads and ECR image layers reach S3 without the NAT |
| NAT gateway (on demand, `nat-on.sh` / `nat-off.sh`) | Landing zone | Outbound access during deployments only |
| Security group `CloudFront-VPCOrigins-Service-SG` | AWS (created with the first VPC origin) | The only source allowed into the app's security group |
| Cache policies `Managed-CachingDisabled` and `Managed-CachingOptimized` | AWS | CloudFront caching rules |
| Developer and PortfolioAdmin permission sets | Landing zone | Launching the instance, and the admin tunnel |
| GuardDuty, CloudTrail, SCPs, tag policy, EBS encryption and IMDSv2 defaults | Landing zone | Monitoring, logging and guardrails that cover the portfolio automatically |
 
### On the instance (Docker Compose)
 
Defined in [compose.prod.yaml](compose.prod.yaml). All three containers run on the one EC2 instance.
 
| Container | Image | Listens on | Notes |
|---|---|---|---|
| `web` | `portfolio` from ECR | `0.0.0.0:8000` | Public site. Admin URLs are not routed. Read-only file system, all Linux capabilities dropped. 384 MB memory limit. |
| `admin` | `portfolio` from ECR | `127.0.0.1:8001` | Admin and dashboard. Loopback only, so it is reachable only through the SSM tunnel. 256 MB memory limit. |
| `db` | `postgres:16-alpine` | No published port | Reachable only by the app containers on the internal Docker network. Data in the `pg_data` volume. 512 MB memory limit. |
 
## Software and tools
 
| Layer | Tools |
|---|---|
| Application | Python 3.13, Django 5.2, Gunicorn, PostgreSQL 16 |
| Django packages | WhiteNoise (static files), django-storages (S3 uploads), django-axes (login lockout after 5 failed attempts), Pillow (images), python-decouple (settings), django-cleanup (removes replaced files) |
| Containers | Docker (non-root user, `python:3.13-slim` base), Docker Compose |
| Infrastructure as code | Terraform with the AWS provider, separate state from the landing zone |
| Security checks | Trivy (image scan before push), ECR scan on push, Dependabot (weekly pip and Docker updates), Prowler (account review) |
| Access | AWS IAM Identity Center (SSO), AWS CLI, Session Manager plugin |
 
## Security controls
 
| Control | How | Evidence |
|---|---|---|
| No public server | EC2 in a private subnet with no public IP. Inbound only through a CloudFront VPC origin. | [Guest requests](docs/evidence/README.md#live-site-guest-and-admin), [instance with no public IP](docs/evidence/README.md#server-and-network) |
| Only CloudFront can reach the app | Security group allows port 8000 from the CloudFront VPC origin service group only | [Security group](docs/evidence/README.md#server-and-network) |
| HTTPS only | CloudFront redirects HTTP to HTTPS | [301 for `http://`](docs/evidence/README.md#live-site-guest-and-admin) |
| Security headers | HSTS, `nosniff`, `X-Frame-Options: DENY`, referrer policy, set at the edge | [Headers policy](docs/evidence/README.md#edge-protection-cloudfront) |
| Admin not on the internet | An edge function returns 403 for `/admin` and `/dashboard`. The public container does not contain the admin. The admin container listens on localhost only. | [403 at the edge](docs/evidence/README.md#live-site-guest-and-admin), [404 from the public container](docs/evidence/README.md#admin-isolation-on-the-server) |
| Admin access needs IAM | SSM port forwarding with a role that cannot open a shell | [Tunnel and admin pages](docs/evidence/README.md#live-site-guest-and-admin) |
| Login lockout | django-axes locks the login for 1 hour after 5 failed attempts | [Lockout page and log](docs/evidence/README.md#application-code) |
| Private media | S3 bucket readable only by this CloudFront distribution (OAC), HTTPS only | [Bucket settings and policy](docs/evidence/README.md#media-bucket), [P-002](docs/findings.md#p-002-media-images-did-not-load-through-cloudfront) |
| No outbound internet at runtime | NAT gateway created for deployments only, then removed | [No NAT or Elastic IP, site still up](docs/evidence/README.md#server-and-network) |
| Secrets out of code | Parameter Store SecureString values, written at deploy time to root-only files | [Root-only files](docs/evidence/README.md#secrets) |
| Hardened instance | IMDSv2 only, encrypted volume, no key pair, termination protection | [Instance hardening](docs/evidence/README.md#server-and-network) |
| Hardened containers | Non-root user, read-only file system, all Linux capabilities dropped, `no-new-privileges` | [`compose.prod.yaml`](compose.prod.yaml), [ports](docs/evidence/README.md#admin-isolation-on-the-server) |
| Image supply chain | Immutable ECR tags, scan on push, Trivy before push, Dependabot | [ECR scan](docs/evidence/README.md#container-image), [image-scan.md](docs/image-scan.md) |
| Least-privilege instance role | Read only its own parameters, its own bucket, pull only its own image | [Role and policies](docs/evidence/README.md#instance-role-and-permissions) |
 
## Deployment
 
1. Build the image for arm64, scan it with Trivy, and push it to ECR with an immutable tag.
2. Turn the NAT gateway on (`nat-on.sh` in the landing zone).
3. Open an SSM session to the instance.
4. `sudo ./fetch-secrets.sh` writes the environment files from Parameter Store.
5. `docker compose -f compose.prod.yaml up -d` starts the web, admin and database containers.
6. Run database migrations in the admin container.
7. Turn the NAT gateway off (`nat-off.sh`).
 
To reach the admin afterwards, run [admin-tunnel.sh](admin-tunnel.sh) and open `http://localhost:8001/dashboard/login/`.
 
## Infrastructure as code
 
All AWS resources for the workload are in [terraform/main.tf](terraform/main.tf), in their own Terraform state, separate from the landing zone. The network is read from the landing zone with data sources and is never managed here.
 
- Resources refer to each other instead of using typed IDs. For example, the bucket policy uses the distribution's ARN, which prevents the mistake in finding P-002.
- Parameter Store values are not managed by Terraform, so secrets never reach the state file.
- The environment was imported with a read-only role, and every import was checked to show no changes first ([final plan](docs/evidence/README.md#infrastructure-as-code)). The method is described in the landing zone's [D-008](https://github.com/emmanuelal99/aws-landing-zone/blob/main/docs/design-decisions.md#d-008-how-the-existing-environment-was-brought-into-terraform).
 
## Findings
 
[findings.md](docs/findings.md):
 
- **[P-001](docs/findings.md#p-001-session-manager-not-ready-straight-after-the-nat-is-turned-on):** after the NAT gateway was turned on, the instance showed `Online` but sessions were refused. The SSM agent's session channel reconnects separately from its status channel.
- **[P-002](docs/findings.md#p-002-media-images-did-not-load-through-cloudfront):** media images failed for two reasons: the S3 origin used the global endpoint (307 and a region error), then the bucket policy had a `0` where the distribution ID has the letter `O` (403). Both were diagnosed from the response headers and error codes.
 
## Security review
 
The workload's resources were scanned with Prowler and every finding was triaged ([prowler-triage.md](docs/prowler-triage.md)). The scan screenshots are in the [landing zone evidence](https://github.com/emmanuelal99/aws-landing-zone/blob/main/docs/evidence/README.md#security-review-prowler), because the scan covered the whole Dev account. Most open items share one cause, the default `*.cloudfront.net` certificate, and are deferred until a custom domain is added.
 
## Not yet in place
 
- Custom domain with an ACM certificate (would also raise the minimum TLS version)
- AWS WAF in front of CloudFront
- Daily EBS snapshots for the database volume
 
## Repository structure
 
```
portfolio_site/       Django project settings
projects/             The portfolio app (models, views, admin)
templates/, static/   Page templates and static files
Dockerfile            App image: non-root user, static files built in
compose.prod.yaml     Production containers: web, admin, db
docker-compose.yml    Local development
fetch-secrets.sh      Writes environment files from Parameter Store
admin-tunnel.sh       Opens the SSM port forwarding tunnel to the admin
terraform/            Terraform for the workload's AWS resources
docs/                 Findings, Prowler triage, image scan, platform dependencies
docs/evidence/        Screenshots of each control, with private details covered
docs/architecture.*   Architecture diagram (PNG, with SVG source)
.github/              Dependabot configuration
```
 