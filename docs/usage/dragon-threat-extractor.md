---
layout: page
title: Dragon Threat Extractor
nav_order: 1
path: /usage/dragon-threat-extractor
group: Integrations
---

## Threat Dragon Threat Extractor

The Threat Dragon extractor utility converts threat models into structured CSV artifacts for security testing,
quality assurance tracking, and issue management.

### Overview

The utility parses Threat Dragon version 2.x and version 1.x model files to extract all open threats,
mitigations, and element details into a format suitable for import into systems such as Jira, Azure DevOps,
or GitHub Issues.

### Features

- Exports open threats from diagrams into CSV format.
- Merges constant key-value metadata columns from the command line into each record.
- Formats work items with `<Element Name>:<Threat Title>`.
- Preserves STRIDE category annotations when the `Tags` or `Labels` key is supplied.
- Operates directly with Node.js without third-party dependencies.

### Prerequisites

- Node.js version 18 or later.

### Usage

```bash
node utils/DragonExtractor/DragonThreatExtractor.js <model-file> <Key1=Value1> <Key2=Value2>... [> output.csv]
```

### Example

To extract threats from a version 2.x threat model:

```bash
node utils/DragonExtractor/DragonThreatExtractor.js ThreatDragonModels/v2-threat-model.json \
  "Work Item Type=Todo" \
  "State=Draft" \
  "Story Points=2" \
  "Tags=SecurityDesignReview;" > import.csv
```

### Output Columns

The resulting CSV contains:

- `Title`: Structured title prefixed with element context.
- `Description`: Threat description concatenated with recorded mitigations.
- Custom metadata fields supplied as CLI arguments.
- STRIDE threat classification appended when `Tags` or `Labels` column is provided.
