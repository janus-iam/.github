# About Janus ✨

*Janus* aims to be a vendor-neutral, centralized identity platform that can serve as a single source of truth for user identities and access policies across multiple applications.

## Etymology 📚

In ancient Roman religion and myth, **Janus** ( `Iānus` in Latin) is the god of beginnings, gates, transitions, time, duality, doorways, passages, frames, and endings. 

## Key features 🔐

Janus provides many interesting features:
- User-centric account management experience with stats and metrics for security posture and prevention.
- Multi-factor authentication (MFA): TOTP, email verification, recovery paths, and extensible factors.
- SSO integrations: support for external identity providers.
- Role-based access control (RBAC): fine-grained permissions for applications.
- High-availability strategy with multi-cloud and multi-region objectives.

## Architecture 🏗️

- Our [monorepo](https://github.com/janus-iam/monorepo) is the main codebase, which includes:
    - The landing page
    - A user account management application (frontend + backend with tRPC)
    - Integration with Keycloak Admin API for identity and permissions management

- External components:
    - Keycloak deployment on Kubernetes with PostgreSQL(backup and replication), monitoring with [OpenTelemetry](https://opentelemetry.io)
    - [Keycloak Infrastructure-as-code module](https://github.com/janus-iam/keycloak-conf-as-code)
    - An [AgentSkill](https://github.com/janus-iam/janus-iam-skill) used across all of our repositories

## What we hope to achieve 🚀

- Use your FranceConnect account as a gateway for other apps.
- Become a recognized identity provider like GitHub, Google, and Facebook on the web.
- Enforce user security with MFA 🔒
- Achieve robust multi-region, multi-cloud replication, backup, and disaster recovery with appropriate RPO and RTO targets 🌍
- Provide disk encryption for databases 🔑
- Allow developers to create new apps with public credentials to use **Janus** through OIDC.
- Get funded through user generosity and donations ❤️
- Offer a portal for users to see where their identity is being used and which app uses which data.
- Send emails when new connections are created
- Apply GeoIp to detect abnormal new connection
- Offer a subscription package and make it purchasable through works council benefits.
- Package the subscription with out-of-the-box applications to replace GAFAM tools (for example, a Drive alternative, Google Photos).
- Get audited for GDPR, SOC 2 Type II, ISO 27001, NIS 2, HDS, and SecNumCloud 3.2 🛡️
- Offer address, identity and student status verification 🪪