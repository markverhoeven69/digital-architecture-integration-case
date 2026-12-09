# Validation and Handover

> Part of [Business Architecture & Integration](../README.md). Status:
> proposed next steps; the workshops did not take place.

![Recommendation and validation flow](../assets/recommendation-and-validation.svg)

## From advice to action: two targeted workshops

### Municipal workshop

**With** representatives of the municipal collaboration and municipal users.

**Goals:**

- understand the current way of working and one concrete document;
- discuss desired outcomes and first success criteria;
- collect differences in process and templates.

### Technical workshop

**With** the integration team, the team owning the existing document-creation
code, development and the relevant architects.

**Goals:**

- explore the three routes;
- discuss interfaces, usable code and dependencies;
- get a first estimate of effort, capacity and expertise.

> **One document is the starting point. The other two are validated
> afterwards.**

## From decision to live use: four distinct stages

*Portfolio refinement, added after the presentation.* The presentation moved
from the workshops to "start with one document". The stages below make explicit
that a technical proof of concept and a decision gate come **before** any live
pilot, and that each stage answers a different question.

| Stage | Question it answers | Scope | Exit / gate |
|---|---|---|---|
| **1 · Technical proof of concept** | Is the chosen route technically feasible? | One document, test data, the preferred route's integration (for Route A: one document-creation service), no live users | **Decision gate:** route confirmed, adjusted or reconsidered on feasibility, effort and maintainability evidence. No live pilot without passing this gate |
| **2 · Operational pilot** | Does it work in the real municipal workflow? | One document in one or two municipalities, real staff, agreed fallback to the manual process | Staff can produce the document correctly in their workflow; issues and template differences logged |
| **3 · Business outcome measurement** | Does it deliver the expected value? | Drafting time and manual corrections against the baseline set before the pilot | Outcomes compared with the baseline; decision to extend to the other two documents and municipalities |
| **4 · Handover and ownership** | Who runs and maintains it? | Ownership of the integration, templates, support, storage and distribution agreed between supplier and municipalities | Signed-off ownership and support model before scaling |

Technical feasibility (stage 1) is not evidence of operational fit (stage 2),
and neither is evidence of business value (stage 3).

## Product Champion involvement and handover

The Product Champion receives a concise brief:

**problem · intended outcomes · preliminary preference · risks · proposed next step**

The Product Champion can join the relevant workshop and help shape the direction
early. **Day-to-day analysis and elaboration remain with the team.**
