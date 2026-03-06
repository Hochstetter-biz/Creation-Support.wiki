# Creation Tools

## Overview

`Creation Tools` is a Business Central app that provides administrative tooling for faster setup and data migration preparation.
The current implementation focuses on creating RapidStart configuration packages for selected tables.

## App Information

| Property | Value |
|---|---|
| App name | Creation Tools |
| Publisher | Benjamin Hochstetter |
| Version | 27.0.0.0 |
| Target | Cloud |
| Runtime | 15.0 |
| Application | 26.0.0.0 |
| Dependency | Creation LIB (27.0.0.0) |

## Included Functionality

### 1) Create RapidStart Configuration Packages

Object: `Report 73106675 "HCRL CreateRapidStartPackages"`

Purpose:
- Creates one RapidStart package and adds selected tables automatically.
- Optionally filters tables that contain records.
- Supports field validation and trigger behavior settings per table.

Where to run:
- Business Central search: `Create RapidStart Config. Packages`
- Usage category: `Administration`

### 2) Permission Set

Object: `PermissionSet 73106675 "HCRL Creation Tools"`

Grants execute permission for:
- `Report "HCRL CreateRapidStartPackages"`

## How To Use

1. Open **Create RapidStart Config. Packages**.
2. Set **Start No. Config. Package** (required).
3. Set optional switches based on your migration/import strategy.
4. Filter table range using **Object ID** filter.
5. Run the report.

If no tables match your filter, the app returns an error.
If the start number is empty, the app returns an error.

## Option Reference

| Option | Meaning |
|---|---|
| Start No. Config. Package | Number for the first generated package (required). |
| Only Tabs with Records | Includes only tables that currently contain data. |
| Validate Field | Enables field validation during package import (`Check fields`). |
| Set fields validation for PK fields | Controls validation behavior for primary key fields. |
| Skip table trigger | Imports can skip table triggers during data load. |
| Exclude Field Nos Filter | Excludes selected field numbers from package content. |

## Notes and Limitations

- System tables (`Object ID >= 2000000000`) are skipped.
- Read permission is checked before table inclusion.
- This tool is intended for administrators and implementation scenarios.

## Support

For support requests and questions:
- Issues (contact form): https://github.com/Hochstetter-biz/Creation-Support/issues
- Discussions (community/forum): https://github.com/Hochstetter-biz/Creation-Support/discussions
