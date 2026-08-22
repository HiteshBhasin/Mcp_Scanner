# Roadmap

Each phase ends in something shippable. ~10–15 hrs/week assumed;
compress or stretch freely. The one rule: **ship Phase 1 before polishing.**

### Phase 0 — Orient (this week)
- Learn MCP internals properly: transports, the tool/resource/prompt model, the
  handshake. You must understand the protocol before you can audit it.
- Read the current MCP-security landscape (the state-of-agent-security writeups,
  the enterprise MCP-security guides, the identity-standards pieces).
- Study the existing scanners (what AgentsID and package-level scanners do) so you
  know exactly where your dynamic wedge differs.
- **Gate:** you can explain, in two sentences, why the MCP spec makes strong
  security structurally hard — and where a dynamic tool sees things a static one can't.

### Phase 1 — Connect & enumerate (Weeks 1–2)
- Build the Connector + Enumerator: connect to a real MCP server, list its tools.
- Implement the first, highest-signal static checks (unauthenticated tool
  enumeration; missing identity; open transport).
- Emit a first, ugly report card against a deliberately-insecure test server you
  stand up yourself.
- **Artifact → career:** repo + short writeup: *"I scanned N public/sample MCP
  servers and here's how many expose tools with no auth."* Already interview-worthy.

### Phase 2 — The dynamic wedge (Weeks 2–5)
- Build the Dynamic Prober: exercise the live server with benign probes; record
  observed behavior.
- Add trust-boundary / tool-poisoning-exposure checks and over-broad-scope checks
  based on *observed* behavior, not declared config.
- This is the defensible core and the part that makes people say "how did you build
  this?"
- **Gate:** hand-verify a sample of findings — does the tool agree with your eyes?
  Report its accuracy honestly.

### Phase 3 — Grade, report, gate (Weeks 5–7)
- Finalize the A–F grading model across all five layers with evidence + remediation.
- Polish the report card (human) and JSON (machine).
- Ship the GitHub Action wrapper so it can gate a build ("fail below grade B").
- **Artifact → career:** the polished tool. Repo, docs site, sample report,
  `pipx install`, CI demo. Portfolio centerpiece.

### Phase 4 — Amplify (Weeks 7+)
Pick by goal:
- **Job search:** publish widely (blog, LinkedIn, HN, security + MCP communities);
  a live demo + a clean scary-number finding travels far. Practice the 60-second
  explanation of the trust-boundary gap.
- **OMSCS / research:** write it up (workshop / short paper) — the dynamic
  behavioral-testing methodology is a real contribution.
- **Startup optionality:** the hosted posture-monitoring version, with the CLI as
  the funnel. Only after the open-source tool has traction.
- **Breadth:** a TypeScript port to reach MCP's native ecosystem.

---








