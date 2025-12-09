# Kubernetes Variables

**Module:** `kubernetes`  
**Schema Version:** `1.0`  
**Description:** Manage Kubernetes configurations

---

This page documents all available variables for the kubernetes module. Variables are organized into sections that can be enabled/disabled based on your configuration needs.

## Table of Contents

- [General](#general)
- [Resource Limits](#resource-limits)
- [Traefik](#traefik)
- [Traefik TLS/SSL](#traefik-tlsssl)
- [Database](#database)
- [Email Server](#email-server)
- [Authentik SSO](#authentik-sso)

---

## General

**Required:** Yes

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `resource_name` | `str` | _none_ | Kubernetes resource name |
| `namespace` | `str` | `default` | Kubernetes namespace |

---

## Resource Limits

**Toggle Variable:** `resources_enabled`

Set CPU and memory limits for the resource.

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `resources_enabled` | `bool` | ✗ | Enable resource limits |
| `resources_cpu_limit` | `str` | `1` | Maximum CPU cores (e.g., 100m, 500m, 1, 2) |
| `resources_cpu_request` | `str` | `250m` | Requested CPU cores |
| `resources_memory_limit` | `str` | `1Gi` | Maximum memory (e.g., 512Mi, 1Gi, 2Gi) |
| `resources_memory_request` | `str` | `512Mi` | Requested memory |

---

## Traefik

**Toggle Variable:** `traefik_enabled`

Traefik routes external traffic to your service.

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `traefik_enabled` | `bool` | ✗ | Enable Traefik ingress configuration |
| `traefik_host` | `str` | _none_ | Service subdomain or full hostname (e.g., 'app' or 'app.example.com') |
| `traefik_domain` | `str` | `home.arpa` | Base domain (e.g., example.com) |

---

## Traefik TLS/SSL

**Toggle Variable:** `traefik_tls_enabled`  
**Depends On:** `traefik`

Enable HTTPS/TLS for Traefik with certificate management.

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `traefik_tls_enabled` | `bool` | ✓ | Enable HTTPS/TLS |
| `traefik_tls_certresolver` | `str` | `cloudflare` | Traefik certificate resolver name |

---

## Database

**Toggle Variable:** `database_enabled`

Connect to external database (PostgreSQL or MySQL)

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `database_enabled` | `bool` | ✗ | Enable external database integration |
| `database_type` | `enum` | `postgres` | Database type<br>**Options:** `sqlite`, `postgres`, `mysql`, `mariadb` |
| `database_host` | `str` | `database` | Database host |
| `database_port` | `int` | _none_ | Database port |
| `database_name` | `str` | _none_ | Database name |
| `database_user` | `str` | _none_ | Database user |
| `database_password` | `str` | _none_ | Database password<br>**Sensitive** • **Auto-generated** |

---

## Email Server

**Toggle Variable:** `email_enabled`

Configure email server for notifications and user management.

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `email_enabled` | `bool` | ✗ | Enable email server configuration |
| `email_host` | `str` | _none_ | SMTP server hostname |
| `email_port` | `int` | `25` | SMTP server port |
| `email_username` | `str` | _none_ | SMTP username |
| `email_password` | `str` | _none_ | SMTP password<br>**Sensitive** |
| `email_from` | `str` | _none_ | From email address |
| `email_encryption` | `enum` | _none_ | Email encryption method to use<br>**Options:** `none`, `starttls`, `ssl` |

---

## Authentik SSO

**Toggle Variable:** `authentik_enabled`

Integrate with Authentik for Single Sign-On authentication.

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `authentik_enabled` | `bool` | ✗ | Enable Authentik SSO integration |
| `authentik_url` | `url` | _none_ | Authentik base URL (e.g., https://auth.example.com) |
| `authentik_slug` | `str` | _none_ | Authentik application slug |

---

## Notes

- **Required sections** must be configured
- **Toggle variables** enable/disable entire sections
- **Dependencies** (`needs`) control when sections/variables are available
- **Sensitive variables** are masked during prompts
- **Auto-generated variables** are populated automatically if not provided

---

_Last updated: Schema version 1.0_