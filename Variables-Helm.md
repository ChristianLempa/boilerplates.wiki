# Helm Variables

**Module:** `helm`  
**Schema Version:** `1.0`  
**Description:** Manage Helm configurations

---

This page documents all available variables for the helm module. Variables are organized into sections that can be enabled/disabled based on your configuration needs.

## Table of Contents

- [General](#general)
- [Networking](#networking)
- [Database Configuration](#database-configuration)
- [Email Configuration](#email-configuration)
- [Traefik Ingress](#traefik-ingress)
- [Traefik TLS/SSL](#traefik-tlsssl)
- [Persistent Volumes](#persistent-volumes)

---

## General

**Required:** Yes

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `release_name` | `str` | _none_ | Helm release name |
| `namespace` | `str` | _none_ | Kubernetes namespace |

---

## Networking

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `network_mode` | `enum` | `ClusterIP` | Kubernetes service type<br>**Options:** `ClusterIP`, `NodePort`, `LoadBalancer` |

---

## Database Configuration

**Toggle Variable:** `database_enabled`

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `database_enabled` | `bool` | ✗ | Enable external database configuration |
| `database_type` | `enum` | `postgres` | Database type<br>**Options:** `postgres`, `mysql`, `mariadb` |
| `database_host` | `hostname` | _none_ | Database hostname |
| `database_port` | `int` | `5432` | Database port |
| `database_name` | `str` | _none_ | Database name |
| `database_user` | `str` | _none_ | Database username |
| `database_password` | `str` | _none_ | Database password<br>**Sensitive** |

---

## Email Configuration

**Toggle Variable:** `email_enabled`

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `email_enabled` | `bool` | ✗ | Enable email configuration |
| `email_host` | `hostname` | _none_ | SMTP server hostname |
| `email_port` | `int` | `587` | SMTP server port |
| `email_username` | `str` | _none_ | SMTP username |
| `email_password` | `str` | _none_ | SMTP password<br>**Sensitive** |
| `email_from` | `email` | _none_ | From email address |
| `email_use_tls` | `bool` | ✓ | Use TLS encryption |
| `email_use_ssl` | `bool` | ✗ | Use SSL encryption |

---

## Traefik Ingress

**Toggle Variable:** `traefik_enabled`

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `traefik_enabled` | `bool` | ✗ | Enable Traefik ingress |
| `traefik_host` | `hostname` | _none_ | Ingress hostname (FQDN) |

---

## Traefik TLS/SSL

**Toggle Variable:** `traefik_tls_enabled`  
**Depends On:** `traefik`

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `traefik_tls_enabled` | `bool` | ✓ | Enable TLS for ingress |
| `traefik_tls_certmanager` | `bool` | ✗ | Use cert-manager for TLS certificates |
| `certmanager_issuer` | `str` | `letsencrypt-prod` | Cert-manager cluster issuer name<br>**Needs:** `traefik_tls_certmanager=true` |
| `traefik_tls_secret` | `str` | _none_ | TLS secret name |

---

## Persistent Volumes

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `volumes_mode` | `enum` | `dynamic-pvc` | Volume configuration mode<br>**Options:** `dynamic-pvc`, `existing-pvc` • dynamic-pvc=auto-provision storage, existing-pvc=use existing PVC |
| `volumes_pvc_name` | `str` | _none_ | Existing PVC name<br>**Needs:** `volumes_mode=existing-pvc` |

---

## Notes

- **Required sections** must be configured
- **Toggle variables** enable/disable entire sections
- **Dependencies** (`needs`) control when sections/variables are available
- **Sensitive variables** are masked during prompts
- **Auto-generated variables** are populated automatically if not provided

---

_Last updated: Schema version 1.0_