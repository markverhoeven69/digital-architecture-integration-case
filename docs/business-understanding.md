# Business Understanding

> Part of [Business Architecture & Integration](../README.md). Status: proposed
> in a recruitment case; not implemented.

## Central question

> **How should a future municipal application create three documents that fit
> the needs of the municipalities using it?**

Approach: **Understand → Design → Weigh → Advise → Validate**

The scope and starting points were agreed in advance with the case owner, so
the analysis started from a shared definition of the problem.

## Sharpening the scope first

| | |
|---|---|
| **In scope** | Document creation from the future application |
| **Out of scope, but a dependency** | Storage, archiving and distribution. These were included in the exploration because the chosen route must connect to them |

## What is confirmed, assumed and still to validate

| Category | Content |
|---|---|
| **Confirmed (assignment context)** | A group of collaborating municipalities is involved. No active integration exists yet for this application |
| **Assumption** | Each municipality uses one of two common document-creation services. The required data is correct and complete |
| **To validate** | Municipal needs and technical feasibility, and whether source code from an existing document-creation product can be reused. There was no access to the environment |

Separating these three categories up front made it possible to give a
preliminary recommendation without presenting assumptions as facts.

## Problem and intended outcome

| Today | Intended future |
|---|---|
| **Manual work.** The process and its document creation are manual. The application does not exist yet | **Documents from the application.** Staff create the right documents within their municipal workflow |

### Expected outcomes, still to validate

- time saved;
- fewer errors;
- better overview.

These are expected outcomes, not results. The baseline, goals and KPIs would be
set together with the municipalities, for example by measuring average drafting
time and the number of manual corrections.
