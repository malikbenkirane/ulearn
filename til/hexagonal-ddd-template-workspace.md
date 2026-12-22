# Enforcing hexagonal architecture with a literature-verified template workspace

TLDR;
- I shipped [hexagonal-go](https://github.com/malikbenkirane/hexagonal-go),
  a template workspace that keeps hexagonal/DDD rules enforceable instead of
  aspirational: an attributed standards doc, a claims ledger, and one
  canonical Go example that every other doc points at,
- the trick is refusing unattributed claims: every architectural rule is
  tagged CANON / EXTENSION / OPINION against the primary sources (Cockburn,
  Evans, Vernon, Fowler, Martin), so opinions can't quietly become "best
  practices",
- and keeping exactly one worked example (`example/`, a billing domain with
  in-memory and Stripe adapters) that must stay `go build`/`go vet`/`go test`
  green — reference docs link to it instead of carrying drifting code copies.

Now, hexagonal architecture is one of those topics where the diagram is easy
and the discipline is not. Most "hexagonal" repos fail review because the
rules live in a senior's head: the domain quietly imports a driver, enums
travel as raw ints, and a second copy of the "example" code starts drifting
from the first.

The workspace attacks both failure modes. `HEXAGONAL_STANDARDS.md` states
each rule mechanically — dependency direction, package layout, domain
purity, boundary translation, a testing matrix per layer — and maps every
claim to its source in §12, so a reviewer can answer "is this canon or is
this your taste?" by lookup. `LEDGER.md` then audits an existing skill's
reference documents claim by claim, with verdicts like CANON, EXTENSION,
OPINION-KEPT and OPINION-CUT, which turns "rewrite the skill" into a
checklist instead of a vibe.

The example module is the other half. It is boring on purpose: a `billing`
aggregate that owns its invariants, ports named by intention
(`ForStoringInvoices`), adapters that own all technology translation, and
e2e tests that run with `go test ./...` and no containers. When a reference
doc needs code, it points at the example rather than re-implementing it —
drift between copies is the failure mode the whole setup exists to prevent.

The same artifacts double as guardrails for AI agents. A coding agent asked to
extend the standards faces a hallucination fence: every claim needs a verdict
tag and a source, so "the literature says" becomes checkable instead of
trusted. When the agent cites code, it cites the one example that compiles
and is tested on every run, with `go build`/`go vet`/`go test` as the
gate. The §11 review checklist reads directly as acceptance criteria for
agent-generated changes, and the skill maintains its reference docs as
pointers into the workspace — improving the workspace improves every agent
that loads the skill, without either side editing the other.

If you maintain an architecture standard for your team, the transferable
move is not the hexagon: it's (1) attribute every rule to a source, (2) audit
existing guidance against those sources in public, and (3) keep one green
canonical implementation that the docs reference. Those three also happen to
be what makes the standard machine-enforceable, which is where an agent can
actually help.
