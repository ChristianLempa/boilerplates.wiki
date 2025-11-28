# Kubernetes Variables

**Module:** `kubernetes`  
**Schema Version:** `1.0`  
**Description:** Manage Kubernetes configurations

---

This page documents all available variables for the kubernetes module. Variables are organized into sections that can be enabled/disabled based on your configuration needs.

## Table of Contents

- [General](#general)

---

## General

**Required:** Yes

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `playbook_name` | `str` | _none_ | Ansible playbook name |

---

## Notes

- **Required sections** must be configured
- **Toggle variables** enable/disable entire sections
- **Dependencies** (`needs`) control when sections/variables are available
- **Sensitive variables** are masked during prompts
- **Auto-generated variables** are populated automatically if not provided

---

_Last updated: Schema version 1.0_