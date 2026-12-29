# 10-Week Study Plan

I built this plan from the market, not from a course catalogue. I
reviewed 15 Principal, Director and Staff level PM postings in AI
agents and agentic security across Microsoft, Amazon, CrowdStrike,
OpenAI, Anthropic, Google DeepMind, ServiceNow, Okta, Palo Alto
Networks, NVIDIA and SentinelOne.

The requirements that repeat across those postings:

- Hands-on building with AI. Several roles say this explicitly: show
  what you have built, not only what your team shipped.
- Evals and measurable quality: safety and effectiveness metrics,
  detection quality, false positive economics, adversarial testing.
- Agent runtime fluency: loops, harness, tools, memory, retrieval,
  MCP and A2A.
- Security depth: SOC and SecOps, identity, detection and response.
- Agent identity and governance: delegated authorization, scoped
  credentials, policy enforcement, auditability.
- Framework fluency: OWASP LLM and Agentic Top 10, MITRE ATLAS,
  NIST AI RMF.
- Enterprise product leadership: roadmap, packaging and pricing,
  GTM, executive communication.

Generic AI commentary does not appear anywhere in that list. That
shaped the plan: every week pairs study with a concrete output.

## The weeks

1. **How agents work.** Agent loops, harness, tools, memory, MCP,
   A2A. Output: architecture diagram of my alert triage agent, marking where
   untrusted content enters and where data can leave.
2. **Prompt injection.** Direct and indirect injection, the lethal
   trifecta. Output: threat model of my own agent.
3. **MCP and tool attacks.** Tool poisoning, shadowing, rug pulls,
   mcp-scan. Output: scan a configuration I own and document what the scan cannot
   prove.
4. **Frameworks.** OWASP LLM Top 10, OWASP Agentic Top 10, MITRE
   ATLAS, NIST AI RMF, and how they differ. Output: map my agent to ASI01-ASI10 with a control or an honest gap for each.
5. **Identity for agents.** OAuth2/OIDC, delegated authorization,
   RBAC, credential scoping, audit trails. Output: agent identity design document.
6. **Evals and red teaming.** Safety and quality evals, detection
   quality, mean time to contain, human-in-the-loop thresholds.
   Output: a live eval run with real numbers, including failures.
7. **Agentic SOC teardown.** Microsoft Perception, CrowdStrike
   Charlotte AI, ServiceNow Security Incident Response. Output: one teardown per company, separating vendor claims from evidence.
8. **Securing agents teardown.** AWS Continuum and AgentCore, Okta
   for AI Agents, Zenity, Prompt Security, Palo Alto Prisma AIRS.
   Output: market map of who builds, who buys, and where consolidation is happening.
9. **Product strategy.** Zero to one to revenue, packaging and
   pricing, GTM, cost and safety trade-offs. Output: a two-page product memo with metrics and kill criteria.
10. **Build sprint.** Extend the alert triage agent based on what
    the previous weeks exposed, then write about the result.
