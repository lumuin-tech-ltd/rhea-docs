# AWS Migration — Project Overview

> Prepared by: Lumuin Tech
> Period: February – March 2026

---

## At a Glance

### All Systems Live on AWS

| Application | Live URL | Status |
|---|---|---|
| Rhea Backend | `https://backend.rhea.africa` | ✅ Live |
| Rhea Frontend | `https://frontend.rhea.africa` | ✅ Live |
| Agripad Backend | `https://agripad-api.rhea.africa` | ✅ Live |
| Agripad Frontend | `https://agripad-frontend.rhea.africa` | ✅ Live |

### What Was Done
- Production databases cloned from DigitalOcean into AWS managed database services (originals still running)
- Rhea Backend and Frontend made fully operational on AWS (were deployed but not working correctly)
- Agripad Backend and Frontend deployed to AWS for the first time
- Automated deployment pipelines built or fixed for all four applications
- All four domains switched to AWS

### Current State
- **Both environments are live simultaneously** — DigitalOcean, Contabo, and AWS are all running
- AWS is now receiving production traffic for all four applications
- The existing servers remain intact and have not been modified or decommissioned

### Key Outcomes
- All four applications now run on AWS with zero-downtime automated deployments
- Databases fully replicated and independently operational on AWS
- All infrastructure inside a private, secured network
- Media files stored in encrypted, access-controlled cloud storage
- DigitalOcean and Contabo servers serve as a live fallback

---

## What This Migration Is

Rhea Africa's technology infrastructure is being migrated from independently managed virtual servers (DigitalOcean and Contabo) to **Amazon Web Services (AWS)** — a globally recognised, enterprise-grade cloud platform. This document outlines the work completed, what was built, and the current state of each system.

The migration is being executed in parallel — existing servers continue to serve live traffic while the AWS environment is prepared and validated. The switch to AWS for each service is the final step and happens independently per service with no downtime.

---

## Systems Being Migrated

Rhea Africa operates four distinct applications, all being moved to AWS:

| Application | What It Does |
|---|---|
| **Rhea Backend** | Core API — handles bookings, payments (M-Pesa), property listings, IoT sensors, push notifications, background jobs |
| **Rhea Frontend** | Customer-facing web application |
| **Agripad Backend** | Agricultural data platform — multi-organisation API serving farming data across three client organisations |
| **Agripad Frontend** | Web application for Agripad, serving three client organisations (Main, Rhea, Kilimo) |

---

## Infrastructure Overview

### Provided by the AWS Infrastructure Team
The following was already in place before Lumuin began this engagement, provisioned via Terraform by the AWS infrastructure team:

- Private networking (VPC, subnets, security groups, NAT Gateway)
- RDS managed databases (MariaDB for Rhea, PostgreSQL for Agripad) — with production data already cloned from DigitalOcean
- ElastiCache Redis cluster (for Rhea Backend background jobs and real-time messaging)
- ECS Fargate cluster (`prod-rhea-cluster`) — the serverless container hosting platform
- SSL certificate covering `*.rhea.africa`
- Two load balancers (public internet-facing + private internal)
- Container image repositories (ECR) for Rhea Backend and Rhea Frontend
- IAM roles for Rhea Backend and Rhea Frontend services
- ECS services for Rhea Backend and Rhea Frontend (deployed but not fully functional)
- A dedicated CI/CD deployment user with base AWS permissions
- Base GitHub Actions deployment workflows for Rhea Backend and Rhea Frontend

### Built and Configured by Lumuin Tech

**Rhea Backend — stabilised and made production-ready:**
- Identified and fixed misconfigured load balancer routing (was pointing to wrong port — causing all health checks to fail silently)
- Added missing network rules allowing the application to reach its database and cache
- Fixed the automated deployment pipeline (env variable handling, correct AWS endpoints, deployment logic)

**Agripad — fully provisioned on AWS from scratch:**
- Container image repositories (ECR) for Agripad Backend and Frontend
- IAM service roles for Agripad Backend and Frontend (with correct permissions for logging and file storage)
- Load balancer routing rules for all Agripad domains
- Traffic target groups for Agripad Backend and Frontend (public and internal)
- Added missing network rule allowing Agripad containers to reach the PostgreSQL database
- S3 private file storage bucket (`prod-rhea-media`) for application-uploaded media
- Centralised logging setup (CloudWatch log groups)
- Updated CI/CD deployment permissions to cover Agripad services
- Fully automated CI/CD deployment pipelines for Agripad Backend and Frontend (written from scratch)
- Infrastructure provisioning script (`setup-agripad-aws.sh`) for repeatable setup

**Application code changes — all four apps:**
- Changes to run on AWS while keeping DigitalOcean/Contabo deployments fully working in parallel (no code changes break the existing servers)
- S3 media file integration for Agripad Backend
- Health check endpoints that work correctly behind AWS load balancers
- CORS configuration for cross-domain API access from the frontend
- Multi-tenant database routing so a single Agripad API domain serves all three organisations correctly

**Agripad Frontend — new `aws` branch:**
- New organisation selection screen at login (users choose Main, Rhea, or Kilimo)
- Single application build serving all three organisations (previously required three separate builds and deployments)
- Every API request automatically carries the selected organisation context to the backend

---

## Agripad — Notable Architecture Decision

The original Agripad setup required three separate application builds — one per client organisation — each deployed independently. On AWS, this was simplified: a **single application build serves all three organisations** (Main, Rhea, Kilimo). The user selects their organisation at login, and the application routes all data requests to the correct database partition automatically. This reduces infrastructure cost, deployment complexity, and maintenance overhead.

---

## Current Status

| Service | AWS URL | Previous Server | Status |
|---|---|---|---|
| Rhea Backend | `https://backend.rhea.africa` | DigitalOcean droplet | ✅ Live on AWS — DigitalOcean still running |
| Rhea Frontend | `https://frontend.rhea.africa` | Contabo VPS | ✅ Live on AWS — Contabo still running |
| Agripad Backend | `https://agripad-api.rhea.africa` | DigitalOcean droplet | ✅ Live on AWS — DigitalOcean still running |
| Agripad Frontend | `https://agripad-frontend.rhea.africa` | DigitalOcean droplet | ✅ Live on AWS — DigitalOcean still running |

All four services are live on AWS and receiving production traffic. The original servers on DigitalOcean and Contabo remain fully operational and untouched.

---

## Next Steps (When Ready)

1. **Validate AWS stability** — monitor all services on AWS over time before touching existing servers
2. **Decommission DigitalOcean droplets** — once AWS is confirmed stable for all services
3. **Decommission Contabo VPS** — once Rhea Frontend is confirmed stable on AWS
4. **Decommission DigitalOcean managed databases** — once the cloned AWS databases are confirmed as the source of truth
