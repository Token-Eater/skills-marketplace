---
name: software-graph-analysis
description: Build and query Ontoly Software Graphs for deterministic codebase understanding. Use for architecture summaries, route tracing, service/module ownership, dependency traversal, configuration usage, dead-code evidence, and impact analysis before falling back to source search.
version: 1.0.0
author: 0xsarwagya
category: development
tags:
  - software-graph
  - architecture
  - dependency-analysis
  - impact-analysis
  - mcp
license: MIT
repository: https://github.com/0xsarwagya/ontoly
---

# Software Graph Analysis

## Overview

Software Graph Analysis uses Ontoly to build and query a deterministic graph of repository concepts and relationships. Use this skill when the user needs codebase understanding with evidence instead of repeated source search.

## Features

- Build or locate `.ontoly/SoftwareGraph.json`
- Query architecture, package, module, route, service, controller, function, configuration, and environment-variable concepts
- Trace dependencies, callers, callees, consumers, and impact radius
- Report diagnostics, graph trust, graph hash, and coverage before making claims
- Use source-file inspection only as a labeled fallback when graph evidence is missing

## Usage

1. Locate the repository root.
2. Check for an existing Ontoly graph.
3. If missing or stale, run:

   ```bash
   npx ontoly build .
   ```

4. Review diagnostics, graph statistics, graph hash, framework detection, trust, and coverage.
5. Query Ontoly CLI or MCP capabilities for the narrowest graph evidence that answers the user.
6. Return node IDs, node kinds, relationship names, edge directions, source locations, diagnostics, and confidence.

## Examples

### Trace a route

```text
Trace POST /login.
```

Return the route node, handler/controller node, service nodes, repository/database nodes when present, and the relationships that connect them.

### Analyze impact

```text
What breaks if UserRepository changes?
```

Return direct consumers, transitive consumers, affected routes, affected modules, and any graph gaps.

### Find configuration usage

```text
Where is DATABASE_URL used?
```

Return configuration/environment-variable nodes and READS/USES edges when present.

## Output Format

```markdown
## Answer
{Direct answer.}

## Graph Evidence
| Kind | Evidence |
|------|----------|
| Node | `{node id}` ({kind}) |
| Edge | `{source} --RELATIONSHIP--> {target}` |
| Location | `{file}:{line}` |
| Diagnostic | `{code}: {message}` |

## Confidence
{High, Medium, or Low} because {graph coverage, connected evidence, diagnostics, ambiguity}.

## Gaps
{Missing coverage, unresolved imports, ambiguous nodes, or source fallback used.}
```

## Dependencies

- Ontoly CLI available through `npx ontoly`, a global install, or a repository-local dev dependency
- A repository supported by the installed Ontoly analyzer version

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `ontoly` command not found | Try `npx ontoly --help` or install Ontoly in the repository |
| Build fails | Report command, exit code, and diagnostics before answering |
| Ambiguous node name | List candidates with IDs, kinds, and source locations |
| Low graph coverage | Answer only evidenced parts and label the missing coverage |
