---
name: business-flow-diagram
description: >
  Generate professional business flow diagrams with color-coded nodes, phase containers,
  decision branches, retry loops, and script/file annotations.
  Use when the user asks to: draw a flowchart, create a flow diagram, visualize a workflow,
  create a process map, generate an architecture flow, map out a pipeline, or when the user
  has a skill/system and wants its process visualized as a diagram.
  Trigger phrases: "draw a flowchart", "create a process diagram", "visualize this workflow",
  "画流程图", "画业务流程", "生成流程图", "可视化工作流", "画个图看看", "画架构图",
  "系统流程图", "flowchart", "process flow".
  Also use when updating or iterating on an existing flow diagram (v2, v3).
---

# Business Flow Diagram

Generate professional business flow diagrams via the draw.io MCP tool (`mcp__drawio__create_diagram`) using draw.io XML.

## Workflow

1. **Understand the flow** — Read the relevant code/skill/docs to map the process
2. **Identify structure** — Entry point, phases, steps, branches, outputs, error paths, utilities
3. **Generate XML** — Call `mcp__drawio__create_diagram` with draw.io XML following the style guide below
4. **Iterate** — User may request v2/v3; preserve structure and update changed sections

## Visual Style Guide

Always use **draw.io XML** (not Mermaid) — these diagrams need containers, custom colors, and multi-line labels.

### Color Palette

| Element | Fill | Stroke | When |
|---------|------|--------|------|
| Phase container | `#FFF2CC` | `#D6B656` | Group steps by phase |
| Process node | `#DAE8FC` | `#6C8EBF` | Normal processing steps |
| User interaction | `#E1D5E7` | `#9673A6` | Human decisions, confirmations |
| Entry point / success | `#D5E8D4` | `#82B366` | Trigger & final output |
| Error / cancel | `#F8CECC` | `#B85450` | Failure, escalation |
| Utility / tool | `#F5F5F5` | `#666666` | Helper scripts outside main flow |

### Node Label Format

HTML multi-line (`html=1`):

```
<b>Step Name</b><br>script_name.py<br>Brief description
```

Line 1: **Bold title**. Line 2: Script/file name. Line 3: Key detail.

### Layout Patterns

- **Phase containers**: `swimlane;startSize=24;` with yellow fill, children use relative coords
- **Tool/utility area**: Top-left corner container for repair/utility scripts
- **Entry point**: Rounded green node at top center
- **Decision diamonds**: `rhombus` for branching (success/fail, user choice)
- **Retry loops**: Edge labeled "fail < 3" looping back; max retries → escalation
- **Parallel paths**: Multiple branches from one node into separate containers
- **Standalone modules**: Right-side column for independent skills/phases (labeled boxes, not connected)

### XML Conventions

1. Always XML, never Mermaid
2. `html=1` in every cell style
3. `rounded=1` on all rectangular nodes
4. Edges: `edgeStyle=orthogonalEdgeStyle;rounded=1;html=1;`
5. Cross-container edges: `parent="1"`
6. Node sizes: process ~160x70, diamond ~120x80, entry ~160x60
7. For complex flows with heavy containers, **omit `postLayout`** (a parameter on the MCP tool call, not XML) and hand-place on grid (col*200, row*120)
8. For simpler flows without containers, pass `postLayout: "elk"` and `direction: "vertical"` as MCP tool parameters
9. If the user writes in Chinese, all node labels and annotations must be in Chinese

### Complexity Scaling

- **Simple** (<10 nodes): Single column, no containers
- **Medium** (10-25 nodes): Phase containers, 1-2 parallel paths
- **Complex** (25+ nodes): Multiple phase containers, utility area, parallel paths, retry loops, escalation path

## Complete Example

Refer to [references/example-simple.xml](references/example-simple.xml) for a working draw.io XML demonstrating all conventions: utility area, entry point, phase containers, process nodes, decision diamond, success output, error node, and edge styles with HTML labels.

## Input Checklist

Before drawing, identify:

1. **Entry point** — What triggers the flow?
2. **Phases** — Logical groupings
3. **Steps** — Operations with script/file names
4. **Decisions** — Branch points
5. **Error handling** — Retries, escalation
6. **Outputs** — What the flow produces
7. **Utilities** — Standalone helper tools
8. **External deps** — APIs, LLM calls, services
