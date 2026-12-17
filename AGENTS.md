# Rotom Compose — Agent Instructions

Rotom Compose (RC) is the reviewed non-secret deployment configuration at `/srv/rotom/stacks`. The projects shortcut points to this same working tree.

Resolve Rotom Support with `rs path` and follow `runbook/02-Docker-Services.md`, especially **Update Rotom Compose Configuration**, before RC changes. RS owns operational and recovery procedures. Inspect the target and live state; preserve service ownership, persistent data, secrets and existing permissions. Use the documented repository-owner context for RC Git operations.

A configuration or Git change does not authorize a container lifecycle action. Apply only separately intended service actions and verify them under RS. This file grants no additional permissions or operational authority.
