# Demo team

The team that owns `demo-app`. Everything here is invented for the proof of
concept; no real product, system or customer is referred to anywhere.

## Glossary

- **Gig** — a single shift of work a user can apply for
- **Application** — a user's request to take a gig
- **Daily limit** — the cap on applications one user may submit in a day

## Conventions

- One spec file per feature, not per project
- Requirement IDs are `<PREFIX>-001`, three digits, one prefix per spec. The
  prefix is chosen when the spec is first drafted and never changes; a
  withdrawn requirement keeps its ID and is never reused.
- Requirement IDs are assigned by Claude, never typed by the BA
- Requirement folders are named `REQ-001`, `REQ-002`, and so on. There is no
  Azure Boards instance yet, so these are minted here — `/draft-spec` reads
  the existing folders and takes the next free number. When a board does
  exist, its number is **added** to the spec's `tickets:` list rather than
  replacing ours: `tickets: [REQ-004, DEMO-160]`.
- The spec's own `spec:` value is `<project-short>-<feature>` — `demo-claims`
  for the `claims` feature of `demo-app`. It is the identity key the gate uses
  to find which approved tags belong to a document, so it never changes once
  the first version is approved.
