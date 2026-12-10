# Business Architecture & Integration

<img src="assets/cover.png" width="100%" alt="Case 04 cover: Business Architecture & Integration, scalable document creation through reuse and integration. A business need is weighed across integrate, reuse and build routes before a decision gate. Recruitment case, proposal.">

### Scalable document creation through reuse and integration

**Portfolio case:** 04 of 5
**Case type:** Independent recruitment case study
**My role:** Individual author of the strategic proposal
**Status:** Presented. A proposed approach, not implemented or independently validated.
**Context:** A software supplier serving a group of collaborating municipalities (anonymised)

---

## 1. Executive summary

| | |
|---|---|
| **Challenge** | A new municipal application had to produce three standard documents that fit each municipality's way of working. Should the supplier integrate, reuse or build? |
| **My contribution** | I developed and presented the analysis and advice individually: business understanding, stakeholder map, scope, three architecture routes, a recommendation and a validation plan. |
| **Key decisions** | A preliminary preference for **integrating with existing municipal document-creation services**, with an explicit condition for reversing it; all routes judged on the same four criteria; two targeted workshops to turn advice into a decision. |
| **Rationale** | Reusing services, templates and ways of working that municipalities already have keeps responsibilities separate, in line with Common Ground, and avoids building what already exists. |
| **Proposed value** | Staff create the right documents from within their workflow; expected time savings, fewer errors and a better overview, all still to be validated. |
| **Evidence status** | Proposal only. No workshops, integrations or implementation took place. Key assumptions are stated and untested. |

## 2. Context and my role

I prepared and presented this proposal individually during a recruitment
process, using five steps: **Understand → Design → Weigh → Advise → Validate**.
The scope and starting points were agreed in advance with the case owner. The
proposal reflects the assignment context and my own reasoning, not any
organisation's actual plans.

## 3. Business problem and desired outcomes

| Today | Intended future |
|---|---|
| The process and its document creation are manual. The new application does not exist yet. | Staff create the right documents from within the application, as part of the municipal workflow. |

**Expected outcomes, to be validated:** time saved, fewer errors and a better
overview. Baselines and targets, such as average drafting time and the number
of manual corrections, would be agreed with the municipalities.

## 4. Users and stakeholders

Two perspectives matter. **Municipal:** process owners, staff who create the
documents, and information and document management. **Supplier:** the
integration team, the team that owns existing document-creation code, and
development and architecture. Asking each the same questions lets need,
feasibility and maintainability be judged on one basis for every route. See
[stakeholder analysis](docs/stakeholder-analysis.md).

## 5. Strategic options and trade-offs

![Three architecture routes, assessed on the same four criteria](assets/architecture-options.svg)

Every route is assessed on **municipal value · delivery · maintenance and cost
· architecture and scalability**.

| Route | Expected opportunity | Still to validate |
|---|---|---|
| **A: integrate with existing services** | Use services, templates and ways of working municipalities already have | Feasibility and cost of new integrations |
| **B: reuse existing source code** | Build on existing knowledge and possibly usable code | Suitability, adaptation and maintenance |
| **C: build a new capability** | Design freedom | Functionality, effort and maintenance |

Routes can be combined if the added value outweighs the complexity. The team
that owns the existing code is a partner in the assessment, and its proposal is
judged on the same criteria. See
[architecture options and trade-offs](docs/architecture-options-and-tradeoffs.md).

## 6. Architecture recommendation

![Scope and responsibilities: application, document creation and municipal follow-up](assets/scope-and-responsibilities.svg)

**One connected chain with clear responsibilities.** The application supplies
data and the document request; document creation merges data and template;
recording and distribution connect to municipal processes outside scope,
treated as dependencies. **Common Ground** is the guiding principle: separate
responsibilities and connect to existing services and standards.

**Preliminary choice: Route A**, because it matches the starting assumption
that municipalities already use one of two common document-creation services,
reuses existing templates, and keeps the application separate from document
creation.

**Reversal condition:** if Route A proves insufficiently suitable, feasible or
affordable, the route is reconsidered, possibly as a combination. See
[recommendation and risks](docs/recommendation-and-risks.md).

## 7. Data & AI considerations

AI is **not** required for document creation here. As a separate follow-up, I
framed one hypothesis: **AI summarises a case file with references to its
sources; the employee checks it and remains responsible for the assessment.**
It would be explored only once case-file data is confirmed to be available and
usable responsibly. See [responsible AI opportunities](docs/responsible-ai-opportunities.md).

## 8. Governance and risks

| Risk | How I would test or mitigate it |
|---|---|
| Complex or costly integrations | Explore them with the integration and development teams |
| Templates or processes differ more than expected | Validate the documents and processes with the municipalities |
| Unclear maintenance or handover | Agree ownership, cost and support up front |

## 9. Roadmap and success metrics

![Recommendation and validation flow](assets/recommendation-and-validation.svg)

1. **Municipal workshop:** the current way of working, one concrete document,
   desired outcomes and differences between municipalities.
2. **Technical workshop:** the three routes, interfaces, usable code,
   dependencies and a first effort estimate.
3. **Decide and extend:** confirm or reconsider the route; start with one
   document, then validate the other two.

*Portfolio refinement:* before any live pilot, a **technical proof of concept**
on one document and a **decision gate** confirm the route. Technical
feasibility, an operational pilot, business outcome measurement and handover
and ownership are then treated as four separate stages, each with its own exit
criteria.

A **Product Champion** is involved early to shape direction, while day-to-day
analysis stays with the team. **Proposed measures:** drafting time and manual
corrections, with baselines set later. None were measured. See
[validation and handover](docs/validation-and-handover.md).

## 10. Evidence and validation status

| Element | Status |
|---|---|
| Scope; no existing integration | **Given** in the assignment context |
| Municipalities use one of two services; data is complete | **Assumption** |
| Municipal needs, technical feasibility, code reuse | **To be validated** |
| Routes, criteria, preference for Route A | **Proposed** |
| Time saved, fewer errors, better overview | **Expected, not validated** |
| AI case-file summarisation | **Hypothesis**, outside the core case |
| Workshops, decision, implementation | **Not claimed** |

## 11. Key learnings and next steps

*Reflection added for this portfolio after the presentation:*

- Separate what is confirmed, assumed and still to be validated before choosing.
- A preliminary preference is only useful with a stated reversal condition.
- Judging every route, including an internal team's proposal, on the same
  criteria keeps the decision fair.
- Not every business problem needs AI; adding it later, bounded, is often more
  responsible.

**If pursued,** the first step would be the municipal workshop on one concrete
document.

---

**Supporting documents:**
[Business understanding](docs/business-understanding.md) ·
[Stakeholder analysis](docs/stakeholder-analysis.md) ·
[Architecture and scope](docs/architecture-and-scope.md) ·
[Architecture options and trade-offs](docs/architecture-options-and-tradeoffs.md) ·
[Recommendation and risks](docs/recommendation-and-risks.md) ·
[Validation and handover](docs/validation-and-handover.md) ·
[Responsible AI opportunities](docs/responsible-ai-opportunities.md)

**Confidentiality:** the supplier, municipalities, products, teams, people and
the specific municipal process are anonymised. The original presentation is
not published.

Part of the [portfolio of Mark Verhoeven](https://github.com/markverhoeven69).

[← Previous: 03 AI-first B2B SaaS Product Strategy](https://github.com/markverhoeven69/ai-first-product-strategy-case) · [Portfolio overview](https://github.com/markverhoeven69/markverhoeven69) · [Next: 05 AI Lifestyle Companion →](https://github.com/markverhoeven69/ai-product-strategy)
