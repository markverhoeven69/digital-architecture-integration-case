# Architecture and Scope

> Part of [Business Architecture & Integration](../README.md). Status: proposed
> in a recruitment case; not implemented. This is a conceptual view, not a
> technical specification.

![Scope and responsibilities](../assets/scope-and-responsibilities.svg)

## One connected chain, with clear responsibilities

| Step | Responsibility | Scope |
|---|---|---|
| **Application** | Supplies case data and the document request | In scope |
| → *new integration* | | To validate |
| **Document creation** | Merges data and template | In scope |
| **Recording** | Municipal case file or records system | Out of scope: connects to the municipal follow-up process |
| **Distribution** | Municipal dispatch process | Out of scope: connects to the municipal follow-up process |

**To validate:** the new integration, and how the supplier's integration
platform would be used and configured.

## Common Ground as the guiding principle

[Common Ground](https://commonground.nl) is a public architecture vision for
Dutch municipal information systems. In this case it serves as the direction:

- **separate responsibilities:** the application does not become a
  document-creation or archiving system;
- **connect where appropriate** to existing municipal services and standards,
  instead of duplicating them.

This is why recording and distribution are treated as dependencies to connect
to, rather than functions to rebuild.
