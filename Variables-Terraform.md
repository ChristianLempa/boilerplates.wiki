# Terraform Variables

**Module:** `terraform`  
**Schema Version:** `1.0`  
**Description:** Manage Terraform configurations

---

This page documents all available variables for the terraform module. Variables are organized into sections that can be enabled/disabled based on your configuration needs.

## Table of Contents

- [General](#general)
- [Dependencies](#dependencies)
- [Lifecycle](#lifecycle)
- [Tags](#tags)

---

## General

**Required:** Yes

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `resource_name` | `str` | `resource` | Terraform resource name (alphanumeric and underscores only) |

---

## Dependencies

**Toggle Variable:** `depends_on_enabled`

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `depends_on_enabled` | `bool` | ✗ | Enable resource dependencies |
| `dependencies` | `str` | _none_ | Comma-separated list of resource dependencies |

---

## Lifecycle

**Toggle Variable:** `lifecycle_enabled`

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `lifecycle_enabled` | `bool` | ✗ | Enable lifecycle rules |
| `prevent_destroy` | `bool` | ✗ | Prevent resource destruction |
| `create_before_destroy` | `bool` | ✗ | Create replacement before destroying |
| `ignore_changes` | `str` | _none_ | Comma-separated list of attributes to ignore changes for |

---

## Tags

**Toggle Variable:** `tags_enabled`

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `tags_enabled` | `bool` | ✗ | Enable resource tags |
| `tags_json` | `str` | `{}` | Resource tags in JSON format (e.g., {"Environment": "Production"}) |

---

## Notes

- **Required sections** must be configured
- **Toggle variables** enable/disable entire sections
- **Dependencies** (`needs`) control when sections/variables are available
- **Sensitive variables** are masked during prompts
- **Auto-generated variables** are populated automatically if not provided

---

_Last updated: Schema version 1.0_