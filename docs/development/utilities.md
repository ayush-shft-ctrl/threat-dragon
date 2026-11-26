---
layout: page
title: Utilities
nav_order: 6
path: /development/utilities
group: Development
---

## Threat Dragon Utilities

The `utils/` directory contains helper utilities and migration scripts maintained for the Threat Dragon ecosystem.

### Directory Structure

| Utility | Location | Description |
| ------- | -------- | ----------- |
| Dragon Threat Extractor | `utils/DragonExtractor/` | Exports model threats into CSV format for testing and backlog tracking |
| TMT to Threat Dragon | `utils/TMT2TD/` | Converts Microsoft Threat Modeling Tool `.tm7` files to Threat Dragon v2 |
| Jira Sync (threat-mvp) | `utils/threat-mvp/` | Bi-directional synchronization between threat models and Jira issues |

### Version 2.x Compatibility

All reinstated utility scripts support Threat Dragon version 2.x schemas while retaining backward compatibility
for version 1.x files.

- **Cells and Threat Access**: Version 2.x stores elements and threat lists within `diagram.cells`, where each element
  encapsulates a `data` block with associated threats.
- **Migration & Transpilation**: `TMT2TD` generates native version 2.x diagrams ready for immediate use.
- **Validation**: Generated models comply with the JSON schema definitions located in `td.vue/src/assets/schema/`.

### Contributing to Utilities

When adding or modifying utilities in `utils/`:

1. Maintain compatibility with the current Threat Dragon version 2.x schema.
2. Provide a standalone `README.md` in the utility directory with clear usage instructions.
3. Update corresponding documentation pages under `docs/`.
4. Ensure all documentation passes markdown lint checks (`npm run markdown:lint`).
