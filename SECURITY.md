# Security policy

This repository contains documentation, screenshots and diagrams only. It contains no application source code, configuration, credentials or user data.

## Reporting a vulnerability in Hopmigo

If you believe you have found a security or privacy problem in the live app at https://hopmigo.vercel.app:

- Please **do not** open a public issue with exploit details.
- Email **hopmigo.official@gmail.com** with the subject “Security report”, or open a GitHub issue titled “Security contact request” with no technical details and a private channel will be arranged.
- Do not access, modify or delete other people’s data, and do not run automated scanning, load tests or social engineering against the live service.

There is no bug bounty and no guaranteed response time; Hopmigo is maintained by one person.

## Scope

In scope: authorisation bypasses, exposure of names, email addresses, phone numbers or home locations to people who should not see them, cross-account access, and secrets in public assets.

Out of scope: findings that need a compromised device, missing best-practice headers with no demonstrated impact, and anything on third-party services (Supabase, Vercel, Cloudflare, Geoapify).

How Hopmigo is secured is described in [docs/SECURITY_ARCHITECTURE.md](docs/security/architecture.md).
