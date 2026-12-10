# Security Policy

This project is a portfolio prototype. Its API currently has no authentication or authorization layer, so it must not be exposed directly to the Internet. Deploy only in an isolated lab until authentication, authorization, TLS, registry credential handling, and abuse controls are implemented and reviewed.

Do not commit `.env` files, database credentials, registry tokens, scan reports containing private image metadata, or generated Kubernetes Secrets. Report vulnerabilities privately to the repository owner.
