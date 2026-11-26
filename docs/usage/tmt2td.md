---
layout: page
title: Microsoft TMT to Threat Dragon
nav_order: 2
path: /usage/tmt2td
group: Integrations
---

## Microsoft Threat Modeling Tool to Threat Dragon (TMT2TD)

`TMT2TD` is a migration utility that converts Microsoft Threat Modeling Tool (TMT) `.tm7` files into OWASP Threat Dragon
version 2.x `.json` threat models.

### Overview

Microsoft Threat Modeling Tool models are stored in XML format. `TMT2TD` parses the model XML tree and transpiles
stencils, data flows, boundaries, and STRIDE threats into schema-compliant Threat Dragon version 2.x JSON format.

### Features

- Generates schema-compliant Threat Dragon version 2.x JSON models.
- Maps TMT interactors, processes, data stores, data flows, and trust boundaries to Threat Dragon stencils.
- Transpiles STRIDE threats, priorities, statuses, descriptions, and mitigations.
- Supports headless CLI execution for automation pipelines as well as graphical file picker dialogs.

### Prerequisites

- Python version 3.8 or later.

### Usage

#### Command Line Interface (CLI)

Pass the path to the input `.tm7` file and optionally the destination `.json` file:

```bash
python3 utils/TMT2TD/TMT2TD.py path/to/model.tm7 [path/to/output.json]
```

If the destination path is omitted, the script saves to the same directory with a `.json` extension.

#### Graphical Interface

Run the script without arguments to open a file selection dialog:

```bash
python3 utils/TMT2TD/TMT2TD.py
```

### Model Structure Compatibility

The generated JSON file adheres to Threat Dragon version 2.x schema:

- Contains root `version: "2.0"` and metadata summaries.
- Cells include diagram element coordinates, types, and embedded threat lists.
- Models can be opened directly in the Threat Dragon desktop and web applications.
