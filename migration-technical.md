# AWS Migration — Technical Reference

> Last updated: March 2026

---

## Quick Reference

### Live URLs
| Service | URL | Status |
|---|---|---|
| Rhea Backend API | `https://backend.rhea.africa/api/health/` | ✅ Live on AWS |
| Rhea Frontend | `https://frontend.rhea.africa` | ✅ Live on AWS |
| Agripad Backend API | `https://agripad-api.rhea.africa/api/health/` | ✅ Live on AWS |
| Agripad Frontend | `https://agripad-frontend.rhea.africa` | ✅ Live on AWS |
| API Docs (Rhea) | `https://backend.rhea.africa/api/docs/` | ✅ Live on AWS |

### AWS Entry Point
- **Public ALB DNS**: `prod-rhea-alb-public-399083168.us-east-1.elb.amazonaws.com`
- **Region**: `us-east-1`
- **Account**: `700030738169`
- **Profile**: `lumuin-tech`
- **ECS Cluster**: `prod-rhea-cluster`

### Infrastructure Verification Commands
```bash
# Health checks
curl https://backend.rhea.africa/api/health/
curl https://agripad-api.rhea.africa/api/health/

# ECS service status
aws ecs describe-services --cluster prod-rhea-cluster \
  --services rhea-backend rhea-frontend agripad-backend agripad-frontend \
  --profile lumuin-tech --region us-east-1 \
  --query 'services[].{name:serviceName,status:status,running:runningCount,desired:desiredCount}'

# Target group health
aws elbv2 describe-target-health \
  --target-group-arn arn:aws:elasticloadbalancing:us-east-1:700030738169:targetgroup/rhea-backend-public-tg/bd00ab854af49b13 \
  --profile lumuin-tech --region us-east-1
```

### Key Resource IDs
| Resource | ID |
|---|---|
| VPC | `vpc-0598dd53b6c7ee30b` |
| ECS Security Group | `sg-047d0938864dbdbba` |
| Public ALB | `prod-rhea-alb-public` |
| Private ALB | `prod-rhea-alb-private` |
| RDS MariaDB | `prod-rhea-mariadb.ci9eqi06cjfu.us-east-1.rds.amazonaws.com` |
| RDS PostgreSQL | `prod-rhea-postgres.ci9eqi06cjfu.us-east-1.rds.amazonaws.com` |
| ElastiCache Redis | `prod-rhea-cache.hk69ff.ng.0001.use1.cache.amazonaws.com` |
| S3 Media Bucket | `prod-rhea-media` |

---

## 1. Database Cloning

Both databases were cloned from DigitalOcean into AWS RDS. The originals on DigitalOcean remain live and untouched — both environments run independently from the point of cloning (March 5–6, 2026).

### MariaDB (Rhea Backend)
- Dumped `rheaafri_sitedb` (~50+ tables) from DigitalOcean droplet
- Launched temporary bastion EC2 in public subnet to reach private RDS
- Restored into **RDS MariaDB** `prod-rhea-mariadb.ci9eqi06cjfu.us-east-1.rds.amazonaws.com:3306`
- Cleaned up bastion + security group rules after restore
- DigitalOcean MariaDB still running independently

### PostgreSQL (Agripad Backend)
- Dumped `rheaagripad` from DigitalOcean managed PostgreSQL
- Restored into **RDS PostgreSQL** `prod-rhea-postgres.ci9eqi06cjfu.us-east-1.rds.amazonaws.com:5432`
- 4 schemas restored: `public`, `main`, `rhea`, `kilimo`
- DigitalOcean managed PostgreSQL still running independently

---

## 2. Infrastructure

### Pre-existing (AWS Infrastructure Team — Terraform)
The following was already provisioned before Lumuin's engagement:
- VPC, subnets, NAT Gateway, security groups
- RDS MariaDB + RDS PostgreSQL (with data already cloned from DigitalOcean)
- ElastiCache Redis cluster
- ECS Fargate cluster (`prod-rhea-cluster`)
- SSL certificate `*.rhea.africa`
- Public ALB (`prod-rhea-alb-public`) + Private ALB (`prod-rhea-alb-private`)
- ECR repos: `rhea-backend`, `rhea-frontend`
- IAM roles for Rhea backend + frontend
- ECS services: `rhea-backend` (deployed, failing health checks), `rhea-frontend` (desiredCount=0)
- Target groups for Rhea backend + frontend (rhea-backend-public-tg misconfigured on port 80)
- CloudWatch log groups for Rhea
- IAM user `github-cicd-deployer` + base `GithubCICDECSDeployment` policy
- Base GitHub Actions workflows for Rhea backend + frontend

### Provisioned by Lumuin

### ECR Repositories
| Repository | Status | Notes |
|---|---|---|
| `rhea-backend` | Active | Pre-existing — AWS infra team |
| `rhea-frontend` | Active | Pre-existing — AWS infra team |
| `agripad-backend` | Active | Created by Lumuin |
| `agripad-frontend` | Active | Created by Lumuin |

### IAM Roles
| Role | Type | Notes |
|---|---|---|
| `rhea-backend-20260220072956972900000002` | Execution | Pre-existing — AWS infra team (Terraform) |
| `rhea-backend-20260220072956996100000003` | Task | Pre-existing — AWS infra team (Terraform) |
| `rhea-frontend-20260220072956924900000001` | Execution | Pre-existing — AWS infra team (Terraform) |
| `rhea-frontend-20260220072956999300000004` | Task | Pre-existing — AWS infra team (Terraform) |
| `agripad-backend-execution-role` | Execution | Created by Lumuin — `AmazonECSTaskExecutionRolePolicy` + `CloudWatchLogsCreateGroup` |
| `agripad-backend-task-role` | Task | Created by Lumuin — `S3MediaAccess` inline policy |
| `agripad-frontend-execution-role` | Execution | Created by Lumuin — `AmazonECSTaskExecutionRolePolicy` + `CloudWatchLogsCreateGroup` |
| `agripad-frontend-task-role` | Task | Created by Lumuin |

### Target Groups (8 total)
| Name | Port | Health Check | Notes |
|---|---|---|---|
| `rhea-backend-public-tg` | 8000 | `/api/health/` | Pre-existing but recreated by Lumuin — original misconfigured with port 80 |
| `rhea-backend-tg` | 8000 | `/api/health/` | Pre-existing — AWS infra team |
| `rhea-frontend-public-tg` | 3000 | `/` | Pre-existing — AWS infra team |
| `rhea-frontend-tg` | 3000 | `/` | Pre-existing — AWS infra team |
| `agripad-backend-public-tg` | 8000 | `/api/health/` | Created by Lumuin |
| `agripad-backend-tg` | 8000 | `/api/health/` | Created by Lumuin |
| `agripad-frontend-public-tg` | 3000 | `/` | Created by Lumuin |
| `agripad-frontend-tg` | 3000 | `/` | Created by Lumuin |

### ALB Listener Rules

| ALB | Listener | Priority | Host Header | Target Group | By |
|---|---|---|---|---|---|
| `prod-rhea-alb-public` | HTTPS :443 | 2 | `frontend.rhea.africa` | `rhea-frontend-public-tg` | AWS infra team |
| `prod-rhea-alb-public` | HTTPS :443 | 3 | `backend.rhea.africa` | `rhea-backend-public-tg` | AWS infra team |
| `prod-rhea-alb-public` | HTTPS :443 | 4 | `agripad-api.rhea.africa` | `agripad-backend-public-tg` | Lumuin |
| `prod-rhea-alb-public` | HTTPS :443 | 5 | `agripad-frontend.rhea.africa` | `agripad-frontend-public-tg` | Lumuin |
| `prod-rhea-alb-private` | HTTP :80 | — | `backend.rhea.local` | `rhea-backend-tg` | AWS infra team |
| `prod-rhea-alb-private` | HTTP :80 | — | `frontend.rhea.local` | `rhea-frontend-tg` | AWS infra team |
| `prod-rhea-alb-private` | HTTP :80 | — | `agripad-api.rhea.local` | `agripad-backend-tg` | Lumuin |
| `prod-rhea-alb-private` | HTTP :80 | — | `agripad-frontend.rhea.local` | `agripad-frontend-tg` | Lumuin |

### Security Group Rules Added
| Rule | Direction | Port | Reason |
|---|---|---|---|
| ECS SG → MariaDB SG | Egress | 3306 | ECS containers couldn't reach RDS MariaDB |
| ECS SG → ElastiCache SG | Egress | 6379 | ECS containers couldn't reach Redis |
| ECS SG → PostgreSQL SG | Egress | 5432 | Agripad migrations failing — missing rule |
| Public ALB SG → ECS SG | Egress | 8000 | **Critical** — health checks timing out, ALB couldn't reach backend |

### S3 Bucket
- `prod-rhea-media` — private bucket (account-level Block Public Access enforced)
- Media served via **presigned URLs** generated by django-storages
- S3 read/write policy attached to `agripad-backend-task-role`

### CloudWatch Log Groups (pre-created)
- `/aws/ecs/agripad-backend/agripad-backend`
- `/aws/ecs/agripad-frontend/agripad-frontend`
- Reason: execution role's `AmazonECSTaskExecutionRolePolicy` does not include `logs:CreateLogGroup` — tasks were failing before container start

### IAM Policy (`GithubCICDECSDeployment`) — Version History
| Version | Changes |
|---|---|
| v1 | Initial: ECR, ECS update/describe, PassRole rhea-*, CloudWatch logs |
| v2 | Added ECR cleanup actions |
| v3 | Added `ecs:CreateService`, `ecs:DeleteService`, PassRole for `agripad-*`, ELB describe |
| v4 | Minor cleanup |

---

## 3. ECS Services & Task Definitions

### `rhea-backend` — `prod-rhea-cluster`
- **3 containers**: `daphne` (essential, port 8000), `celery-worker`, `celery-beat`
- CPU: 512 / Memory: 1024 MB
- Migrations: one-off Fargate task (`python manage.py migrate --noinput`)
- Status: ✅ Live on AWS — `backend.rhea.africa`

### `rhea-frontend`
- **1 container**: port 3000
- CPU: 256 / Memory: 512 MB
- Status: ✅ Live on AWS — `frontend.rhea.africa`

### `agripad-backend`
- **1 container**: Gunicorn, port 8000
- CPU: 256 / Memory: 512 MB
- Migrations: one-off Fargate task (`python manage.py migrate_schemas --shared --noinput`)
- Task definition iterations (:1 → :9) resolving: CloudWatch permissions, PostgreSQL SG egress, health check routing, CORS middleware ordering, tenant schema routing
- Status: ✅ Healthy and live

### `agripad-frontend`
- **1 container**: Next.js standalone, port 3000
- CPU: 256 / Memory: 512 MB
- Status: ✅ Healthy and live

---

## 4. CI/CD Workflows (`deploy-aws.yml`)

### Rhea Backend — fixes applied
- Shell env parsing → Python (`str.partition()`) — shell broke on special characters in passwords
- AWS overrides injected post-decryption: RDS MariaDB host/user/password, ElastiCache Redis URL
- Target group ARNs updated after TG recreation
- Create-or-update logic: checks `loadBalancers` count before deciding update vs recreate

### Rhea Frontend — fixes applied
- `.env` was in `.dockerignore` — `NEXT_PUBLIC_*` vars not available at `next build`
- Fixed: decrypt to `.env.production` instead (Next.js reads this in production mode)
- Added Python override: `NEXT_PUBLIC_DEFAULT_API_ROOT` → `https://backend.rhea.africa/api`

### Agripad Backend — rewritten
- Python env parsing
- AWS overrides: RDS PostgreSQL endpoint/credentials, `AWS_STORAGE_BUCKET_NAME=prod-rhea-media`, `ALLOWED_HOSTS_PROD=*`, `DEBUG_MODE=False`
- `AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY` stripped from env — ECS task role handles S3 auth
- Dynamic TG ARN lookup by name (not hardcoded)
- Triggers on every push to `main` (no `DEPLOY_TO_AWS` gate)

### Agripad Frontend — written from scratch
- Triggers on `aws` branch only (DigitalOcean workflow uses `main`)
- Single image build (replaces old 3-tenant matrix)
- Python overrides: both API roots → `https://agripad-api.rhea.africa/api`
- Create-or-update service logic with load balancer

---

## 5. Backend Code Changes

### Coexistence Rule
All changes are **env-var gated** — DigitalOcean deployments are unaffected. Pattern: `if os.getenv("AWS_STORAGE_BUCKET_NAME"):` activates S3; otherwise falls back to filesystem.

### Agripad Backend
| File | Change |
|---|---|
| `requirements.txt` | Added `django-storages[s3]`, `boto3` |
| `main/storageclasses.py` | Created `CustomS3Boto3Storage` (UUID filenames, same as Rhea) |
| `project/settings.py` | S3 storage gated on `AWS_STORAGE_BUCKET_NAME`; `CorsMiddleware` moved before `TenantMainMiddleware`; `CORS_ALLOW_HEADERS` added `x-tenant-schema`; `HealthCheckMiddleware` + `TenantWithFallbackMiddleware` added to MIDDLEWARE |
| `project/middleware.py` | `HealthCheckMiddleware` — bypasses tenant routing for `/api/health/` (ELB IPs not in domain DB); `TenantWithFallbackMiddleware` — reads `X-Tenant-Schema` header, activates correct PostgreSQL schema (`main`/`rhea`/`kilimo`) + urlconf, falls back to public schema for auth |
| `main/urls.py` | Added `/api/health/` to public schema URLconf |
| `Dockerfile` | Multi-stage slim build (`python:3.11-slim`) |

### Agripad Frontend (`aws` branch)
| File | Change |
|---|---|
| `config/config.ts` | `makeRequestOne` sends `X-Tenant-Schema` header (from `agripad_selected_tenant` cookie) on every API call |
| `config/constants.js` | `TENANT_CONFIGS`, `TENANT_COOKIE_KEY` added |
| `providers/appProvider.tsx` | `tenant` + `setTenant` added to context, persisted in cookie |
| `components/auth/TenantSelector.tsx` | New component — 3 Mantine cards for org selection |
| `pages/auth/login.tsx` | Two-step login: org selection → credentials |
| `pages/_app.tsx` | Generic "Agripad" title (single-build, all tenants) |
| `Dockerfile` | Updated for Next.js standalone output |

---

## 6. GitHub Branches

| Repo | Branch | Purpose |
|---|---|---|
| `Rhea-Backend` | `main` | Single branch — deploys to both DigitalOcean and AWS |
| `Rhea-Frontend` | `main` | Single branch — deploys to both Contabo VPS and AWS |
| `agripad-multitenant-backend` | `main` | Single branch — deploys to both DigitalOcean and AWS |
| `agripad-frontend` | `main` | DigitalOcean deploy (build_and_push_image.yml) |
| `agripad-frontend` | `aws` | **New** — AWS ECS deploy with tenant selection UI |

---

## 7. DNS Status

| Domain | Target | Status | Previous Server |
|---|---|---|---|
| `backend.rhea.africa` | Public ALB | ✅ Pointing to AWS | DigitalOcean droplet (still running) |
| `frontend.rhea.africa` | Public ALB | ✅ Pointing to AWS | Contabo VPS (still running) |
| `agripad-api.rhea.africa` | Public ALB | ✅ Pointing to AWS | DigitalOcean droplet (still running) |
| `agripad-frontend.rhea.africa` | Public ALB | ✅ Pointing to AWS | DigitalOcean droplet (still running) |

All original servers remain live. DNS is the only change — no servers were modified or decommissioned.

---

## 8. One-time Scripts

- `setup-agripad-aws.sh` — idempotent script (Rhea-Backend repo root) that provisions all Agripad AWS resources in one run: ECR repos, IAM roles, target groups, ALB rules, IAM policy update

