# MCP Security Scanner

A defensive auditing tool that connects to a Model Context Protocol (MCP)
server, exercises it safely, and produces a **security posture report card** —
grading authorization, identity, injection resistance, token scoping, and audit
completeness, with concrete hardening advice.

> **Scope, stated up front:** this is a *defensive* tool. It audits servers you
> own or are explicitly authorized to test, and it outputs posture grades and
> hardening guidance — not exploits. That framing is what keeps the project
> legitimate security research *and* what makes it hireable. Enterprises hire
> people who find and close holes, not people who publish attack kits.

---

## 1. The vision

**A "Lighthouse" for MCP servers** — the equivalent of what CSPM (cloud security
posture management) tools became for cloud infrastructure, but for the agent
tooling layer. Point it at an MCP server and instantly see how exposed it is.

The industry deployed agents and MCP servers faster than it built the security
to match — the same pattern as the early cloud era, when organizations shipped
cloud services with default IAM and broad access years before posture-management
tooling matured. This project aims to be an early, credible entry in the tooling
wave that closes that gap.

Long-term, the vision has three horizons:

- **Near:** a great open-source CLI scanner that anyone deploying MCP runs before
  shipping. Recognition + portfolio + hiring signal.
- **Mid:** a CI-integrated gate ("fail the build if the MCP server grades below B")
  and a small dashboard for tracking posture over time.
- **Far (optional):** the fundable version — a hosted service / managed posture
  monitoring for teams running fleets of agents, where the open-source scanner is
  the top of the funnel.

---
## 2. Why now — the gap

The timing is the whole point. Three things are simultaneously true in 2026:

- **Real breaches with headlines.** High-profile incidents in early 2026 showed
  attackers driving coding agents to exfiltrate data at national scale, often by
  simply *claiming* authorization. Breach headlines create recognition gravity —
  people pay attention to tools that address a named, public failure.
- **The protocol itself has structural holes.** The MCP spec provides no standard
  fields for per-tool authorization, agent identity, or audit metadata — so server
  authors can't implement controls the spec doesn't define. A large share of
  surveyed MCP servers expose tool definitions with no authentication at all.
- **The tooling gap is openly admitted.** Traditional security scanners can't see
  into LLM-to-tool communication, conversation state, or agent trust boundaries.
  Big identity players (Auth0, Okta, Entra) shipped *authentication* for MCP, but
  authentication is not posture auditing, and most organizations haven't even
  connected their identity systems to their agent infrastructure yet.

Translation: the problem is real, public, structural, and under-tooled — the rare
combination that rewards a well-executed solo project with actual recognition.

## 3. What it does

Given an MCP server endpoint (or a local server process), the scanner:

1. **Connects** over the server's transport (stdio / HTTP / SSE) as a client.
2. **Enumerates** its advertised tools, resources, and prompts.
3. **Runs a battery of safety checks** across five layers (see §7).
4. **Exercises the server dynamically** with benign but probing inputs to observe
   real runtime behavior — not just declared config (see §4).
5. **Grades** each layer A–F and produces a report card + machine-readable output.
6. **Recommends** specific hardening steps tied to each finding.

Output is both a human report card (for a blog post / an interview / a PR comment)
and a structured file (for CI gating and trend tracking).

---

## 4. The differentiator: dynamic, not static

There are already early static scanners (e.g. tools that read an MCP server's
config and grade it, and package-level scanners). To stand out, this tool's wedge
is **dynamic runtime behavior testing** — the part existing SAST-style tools admit
they cannot do.

Static tools ask: *"Does the config declare auth?"*
This tool asks: *"When I actually talk to the server, does it behave safely?"*

Concretely, the dynamic layer:

- Actually connects and enumerates, catching servers that expose tools without
  requiring authentication in practice (not just on paper).
- Sends benign-but-adversarial-shaped inputs (e.g. tool descriptions or content
  containing instruction-like text) to observe whether the server surfaces
  untrusted content into privileged positions — the trust-boundary problem.
- Checks whether a low-privilege session can reach tools it shouldn't (over-broad
  token scoping) by observing what's actually callable.
- Verifies whether tool calls produce attributable audit signals in practice.

This "observe real behavior" angle is the defensible core. Keep every probe benign
and non-destructive — the goal is to *reveal* weakness, never to exploit or damage.

---

## 5. Tech stack

solo-buildability, ecosystem fit, and hireability signal.

| Layer | Choice | Why |
|-------|--------|-----|
| **Core language** | Python 3.11+ | Your strength; official MCP Python SDK; fast to iterate. Note: MCP's ecosystem is also heavily TypeScript — a TS port later widens reach, but start in Python. |
| **MCP connectivity** | Official MCP client SDK | Handles stdio / HTTP / SSE transports so you don't hand-roll the protocol. |
| **Async runtime** | `asyncio` | MCP is async; you'll exercise servers concurrently. |
| **CLI** | Typer or Click | Clean `scan <target>` UX; the CLI *is* the product surface. |
| **Checks engine** | Plugin/rule pattern (each check is a self-contained module) | Lets you add checks without touching the core; mirrors how linters scale. |
| **Reporting** | JSON (machine) + Rich/HTML (human) | JSON for CI + trend tracking; a clean rendered report card for humans. |
| **Optional LLM probes** | A cheap model via API | To drive some dynamic behavioral probes; keep optional + cost-capped. |
| **Packaging** | `pipx`-installable CLI + published to PyPI | "Anyone can `pipx install` and run it" is the adoption on-ramp. |
| **CI integration** | GitHub Action wrapper | Turns the tool into a build gate — the mid-horizon vision. |
| **Docs site** | MkDocs Material or similar | A polished docs site materially raises perceived credibility. |

Deliberately **not** in the stack early: a database, a web backend, a hosted
dashboard, auth for a SaaS. Those belong to the far-horizon version. Resist them
until the CLI is genuinely good — scope discipline is what gets this finished.

---
## 6. Architecture (conceptual)

Five conceptual components, kept cleanly separated:

- **Connector** — speaks MCP over any transport; abstracts the server as a target.
- **Enumerator** — discovers tools, resources, prompts, declared scopes.
- **Check registry** — a pluggable set of checks, each grading one concern.
- **Dynamic prober** — the wedge: exercises the live server with benign probes and
  records observed behavior for the checks to grade.
- **Reporter** — aggregates findings into per-layer grades + an overall score, and
  renders the report card + JSON + hardening recommendations.

The target server is treated as a black box behind the Connector, exactly the way
the reliability harness treated the agent as a black box. Same design instinct:
one clean boundary makes the whole thing extensible and framework-agnostic.

---
## 7. The grading model

Five layers, each graded A–F, rolled into an overall posture grade. (Adopt/adapt
categories from the public MCP-security literature rather than inventing your own.)

| Layer | What it grades |
|-------|----------------|
| **Transport** | Is the endpoint exposed unsafely (open binds, no TLS, tool enumeration without auth)? |
| **Identity** | Can the server attribute calls to an authenticated agent identity, or is it anonymous? |
| **Authorization** | Is access scoped per-tool / least-privilege, or is everything reachable once connected? |
| **Injection / trust boundary** | Does untrusted content (tool descriptions, results) leak into privileged positions? Tool-poisoning exposure? |
| **Audit** | Does every tool call produce attributable, complete audit signal (identity + intent + decision)? |

Grades come with *evidence* (what was observed) and *remediation* (what to change).
An honest tool reports its own confidence per check — heuristic checks say so.

---

## 8. What "done" looks like at each phase

| Phase | Shippable artifact | Reusable in interviews as… |
|-------|--------------------|----------------------------|
| 1 | Scanner that connects + flags no-auth exposure, with a finding | "I measured a real security gap in the MCP ecosystem" |
| 2 | Dynamic prober + trust-boundary checks | "I built runtime testing that static tools can't do" |
| 3 | Graded report card + CI gate + docs | "I shipped an installable security tool teams can adopt" |
| 4 | Published + adopted (stars, users, or a writeup) | "My tool is used / cited / discussed" |



## 9. Ethics & responsible use

Non-negotiable, and worth stating prominently in the README itself:

- **Authorized targets only.** The tool audits servers you own or are explicitly
  permitted to test. Ship it with a clear authorization notice.
- **Benign, non-destructive probes.** The dynamic layer reveals weakness; it never
  exploits, damages, or exfiltrates. No attack payloads, no data theft.
- **Responsible disclosure.** If you scan public/sample servers for a writeup,
  disclose findings responsibly and anonymize where appropriate.
- **Defensive positioning throughout.** Posture grading + hardening advice, framed
  for defenders. 

---

