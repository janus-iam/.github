# About Janus ✨

*Janus* aims to be a vendor-neutral, centralized identity platform that can serve as a single source of truth for user identities and access policies across multiple applications.

## Etymology 📚

In ancient Roman religion and myth, **Janus** ( `Iānus` in Latin) is the god of beginnings, gates, transitions, time, duality, doorways, passages, frames, and endings. 

## Key features 🔐

Janus provides many interesting features:
- Multi-factor authentication (MFA): TOTP, email verification, recovery paths, and extensible factors.
- Role-based access control (RBAC): fine-grained permissions for applications.
- User-centric account management experience with stats and metrics for security posture and prevention.
- SSO integrations: support for external identity providers.
- High-availability strategy with multi-cloud and multi-region objectives.

## Architecture 🏗️

- Our [monorepo](https://github.com/janus-iam/monorepo) is the main codebase which includes :
    - The landing page
    - User account management application (frontend + backend with tRPC)
    - Integration with Keycloak Admin API for identity and permissions management

- External components:
    - Keycloak deployment on Kubernetes with PostgreSQL, backup, and replication
    - [Keycloak Infrastructure-as-code module](https://github.com/janus-iam/keycloak-conf-as-code)
    - An [AgentSkill](https://github.com/janus-iam/janus-iam-skill) used in all of our repo

## What we hope to achieve 🚀

- Can use your FranceConnect account as a gateway for others apps.
- Become used as recognized Identity Provider like Github, Google and Facebook through www.
- Enforce user security with MFA 🔒
- Achieve perfect multi-region, multi-cloud provider replication, backup and disaster recoveries with more than correct RPO and RTO 🌍
- Provide disk encryption for db 
- Get audited to apply to GRPD, SOC2 type 2, ISO 27001, NIS 2, HDS, SecNumCloud 3.2
- Allow developers to create a new app with public credentials to use **Janus** through OIDC
- Get funded by users generosity donations ❤️