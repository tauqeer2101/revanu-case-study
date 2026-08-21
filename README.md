# REVANU — Engineering Case Study

**A multi-agent B2B sales-automation platform — all engineering built and operated by one person.**
Live at [revanu-ai.com](https://revanu-ai.com). The production codebase is private (it contains
client data and operational configuration); this repository is the engineering write-up.

> **TL;DR:** ~630 Python modules, ~1,500 automated tests, 9 specialized AI agents behind one gated
> LLM gateway, multi-tenant PostgreSQL, an AI voice-calling channel, and a compliance-first design
> where *nothing* reaches a real recipient without passing unconditional safety gates and human approval.

---

## The problem

Cold B2B outreach is easy to automate badly and hard to automate responsibly. In Germany it is also
legally constrained (UWG §7, GDPR Art. 14): you cannot just scrape emails and blast sequences.
REVANU's premise is the opposite of "spray and pray" — an agent team that researches, verifies and
drafts, with a human approving every send, and a dashboard where every number is traceable to a
ledger entry.

## Architecture

```mermaid
flowchart LR
    subgraph Agents["Agent team (9 roles)"]
        ULTRON["ULTRON · CEO\ndaily plan & escalations"]
        KASIM["KASIM · lead scoring"]
        IDRIS["IDRIS · research & dossiers"]
        NOVA["NOVA · ICP intelligence"]
        SAIF["SAIF · email writer"]
        MIZAN["MIZAN · quality & compliance judge"]
        TARIQ["TARIQ · reply classification"]
        LAYTH["LAYTH · learning loop (bandits)"]
        AMIN["AMIN · CRM handoff"]
    end

    Agents -->|"all LLM calls"| GW["Gated LLM gateway\n(single choke-point to the Claude API)"]
    GW --> Gates["Safety gates\n· approval store (no bypass)\n· recipient allowlist\n· certification checklist\n· send-rate limits"]
    Gates --> Human["Human operator\nper-send approval"]
    Human --> Out["Delivery channels\nemail · AI voice calls (Retell)"]
    Out --> Ledger[("PostgreSQL\nmulti-tenant ledger")]
    Ledger --> Dash["Owner cockpit +\nread-only client dashboard"]
    Dash --> LAYTH
```

### Design decisions that mattered

**One gateway, not N integrations.** Exactly one module may touch the LLM SDK. Every agent's
"brain" is a doctrine file that becomes its system prompt through that gateway. With no API key the
entire product runs on deterministic mocks — which is what makes ~1,500 tests possible: the test
suite exercises the full pipeline offline, every run, without spending a cent or leaking data.

**Safety gates are unconditional.** The approval store has no bypass path — not for tests, not for
admins. `live_send` defaults to OFF; going live requires a 12-item certification checklist, a
recipient allowlist, and per-send human approval. This mirrors what my M.Sc. specialization
(High Integrity Systems) teaches about safety-critical design: don't rely on people remembering to
be careful; make the unsafe path not exist.

**Two ledgers, one truth.** Agent-side state and the platform ledger are reconciled so that every
dashboard number can be traced to source rows — no invented metrics, which became a selling point
("real data, documented origins") rather than just an engineering nicety.

**Multi-tenant from day one.** Each client is a workspace (profile, rules, banks, leads) on a
universal core — onboarding a client changes zero core code. A guided wizard (optionally an LLM
interviewer over meeting notes) produces a reviewable draft profile.

## The operational side

Running it in production meant owning the full DevOps story on a Linux VPS:

- **Deployment:** git-based deploys, environment/secret separation, nginx, service supervision
- **Voice channel:** AI calling via Retell with webhook handling and call-outcome ingestion
- **Email deliverability:** multi-domain strategy, SPF/DKIM, warm-up send limits, bounce &
  complaint registries wired into the safety gates
- **Data quality:** a lead-audit pipeline that scores acquired leads and quarantines anything
  unverifiable before it can enter a campaign
- **Guardrails learned the hard way:** after a test suite once wrote fixtures into the production
  database, I added a two-layer environment guard — tests now physically cannot reach prod

## What I'd tell an interviewer I learned

1. **Determinism first, LLM second.** Rule engines with *gated* LLM escalation are cheaper, more
   testable, and easier to certify than LLM-everywhere designs.
2. **Compliance is architecture,** not a checkbox — building UWG/GDPR constraints into the pipeline
   shaped the data model more than any technical requirement did.
3. **Solo ≠ small.** Boring discipline (single gateway, one ledger of truth, tests that run
   offline) is what lets one person operate a system of this size.

---

*Tauqeer Ahmed Shaikh · Frankfurt am Main ·
[LinkedIn](https://www.linkedin.com/in/tauqeer-shaikh) · tauqirsk2101@gmail.com*
