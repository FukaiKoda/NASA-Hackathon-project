# Security

The legacy static application must not contain API keys or other credentials.
Browser code is public to every visitor, so AI-provider requests are disabled
until they can be routed through a server-side service with protected secrets,
input validation, rate limiting, and auditable outputs.

Any credential previously committed to this repository must be revoked at its
provider. Removing a value from the current source tree does not remove it from
Git history or make an exposed credential safe to reuse.
