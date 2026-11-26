---
layout: page
title: Jira Synchronization
nav_order: 3
path: /usage/threat-mvp
group: Integrations
---

## Jira Threat Modeling Synchronization (threat-mvp)

`threat-mvp` provides automated synchronization between OWASP Threat Dragon threat models and Atlassian Jira issue backlogs.

### Overview

The utility reads Threat Dragon version 2.x (and version 1.x) models and creates corresponding Jira Stories under
designated Project Epics. When issues are marked closed in Jira, their status in the threat model is updated to `Mitigated`.

### Features

- Synchronizes threats directly from threat model diagrams into Jira backlog stories.
- Reconciles mitigated threats when Jira tickets are marked closed.
- Associates STRIDE labels and maps severity (`High` to `Major`, `Medium` to `Normal`, `Low` to `Minor`).
- Supports single-file execution and recursive directory scanning.
- Compatible with Threat Dragon version 2.x cell schemas and version 1.x schemas.

### Prerequisites

- Python version 3.8 or later.
- Required Python packages: `requests`, `gitpython`.

```bash
pip install requests gitpython
```

### Configuration

Edit `utils/threat-mvp/config.ini` to provide repository paths, Jira URL, credentials, and notification preferences:

```ini
[jira]
url = https://jira.example.com
user = jira-user
passwd = secret-token
```

### Usage

1. Tag the threat model diagram title in Threat Dragon with the Jira Epic key in square brackets, for example:
   `Architecture Flow [PROJ-101]`.
1. Execute synchronization for an individual model:

```bash
python3 utils/threat-mvp/itmj.py utils/threat-mvp/td_json/test1.json
```

1. Or process all models in the configured repository directory:

```bash
python3 utils/threat-mvp/itmj.py
```
