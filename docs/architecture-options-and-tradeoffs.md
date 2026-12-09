# Architecture Options and Trade-offs

> Part of [Business Architecture & Integration](../README.md). Status: proposed
> in a recruitment case. The assessment is qualitative; no scores were
> assigned.

![Three architecture routes](../assets/architecture-options.svg)

## Three routes for document creation

### Route A: integrate with existing document-creation services

Connect to the document-creation services the municipalities already use.

- **Expected opportunity:** use of existing services.
- **To validate:** new integrations, templates, the workflow and maintenance,
  in particular the feasibility and cost of the new integrations.

### Route B: reuse existing source code

Reuse suitable source code from an existing document-creation product.

- **Expected opportunity:** build on existing knowledge and possibly usable
  code.
- **To validate:** suitability, adaptation, dependencies and future
  maintenance.

### Route C: build a new capability

Develop a dedicated document-creation capability.

- **Expected opportunity:** design freedom.
- **To validate:** required functionality, development effort, template
  management and lifetime cost.

> **Combining routes is possible** if the added value outweighs the extra
> complexity.

## Decision criteria

All routes are compared on the same four qualitative criteria:

| Criterion | Question |
|---|---|
| **Municipal value** | Does it fit the municipalities' needs and ways of working? |
| **Delivery** | How feasible is it to realise? |
| **Maintenance and cost** | What does it take to maintain, and at what cost over its lifetime? |
| **Architecture and scalability** | Does it keep responsibilities separate and scale to more municipalities and documents? |

*The questions in the right-hand column are a subsequent portfolio refinement.
The original presentation named the four criteria without elaborating them.*

## Fair comparison

The team that owns the existing code is a partner in the assessment. Its
proposal is judged on the **same criteria** as the other routes.
