# Week 1: How Agents Work

Started 26 Dec 2026.

## Day 1: The lethal trifecta

Reading: Simon Willison, "The lethal trifecta for AI agents"
(16 Jun 2025). https://simonwillison.net/2025/jun/16/the-lethal-trifecta/

An agent is an LLM running tools in a loop to achieve a goal. Most
of the security sits in the harness around the model: how context
is assembled, which tools are exposed, what limits apply, and what
gets logged. The prompt is the weakest control in the system.

The core problem is that the model cannot reliably distinguish
instructions from data. Both arrive in the same context. Anyone who
can get text into that context can potentially steer the agent.
Most agent attacks build on this.

Willison's lethal trifecta names the dangerous combination:

1. Access to private data
2. Exposure to untrusted content
3. Ability to communicate externally

With all three present, an attacker can use untrusted content to
direct the agent to private data and out through the external
channel. Removing any one leg breaks that attack class.

### Applied to my alert triage agent

Today the agent runs on synthetic alerts with local enrichment
tools, strict JSON output, and a 0.70 confidence threshold that
routes uncertain cases to human review. There is no SIEM
integration and no write-back, so the trifecta is mostly designed
out.

Production changes that. Real alerts are private data: hostnames,
users, IP addresses. Alert fields are attacker-influenced by
definition; a malicious hostname or URL is text an attacker wrote,
landing directly in the model's context. And the model API call is
itself egress, before we even consider writing back to a ticketing
system. A demo can avoid the trifecta. A deployed SOC agent cannot,
so the design question becomes which leg to constrain and how.

The practical answer is external communication. Private data is the
product's purpose and untrusted content is inherent to security
telemetry, so egress is where control belongs: private model
endpoints or field-level redaction, allowlisted destinations, and
no ticket write-back or auto-close without human approval.

One caveat matters. Cutting exfiltration does not prevent damage.
A manipulated agent can still suppress a real alert or downgrade
severity. State-changing actions need their own approval gate,
separate from egress controls.

### On the confidence threshold

The 0.70 threshold keeps ambiguous verdicts from being acted on
automatically and creates a measurable human review queue. It does
not address confident-but-wrong verdicts, injection that inflates
the confidence score along with the verdict, poisoned enrichment
data, or leakage through the rationale field. A self-reported
confidence score is not a calibrated probability; 0.85 does not
mean 85 percent correct until evals demonstrate it. That is Week 6.

Question for Willison: with persistent memory and multi-agent
systems, does the trifecta need a fourth leg for durable state or
authority to act, or does external communication already cover it?

## Day 2: MCP, A2A and durable execution

MCP standardises the agent-to-tool boundary. The host application
owns the model, the user interface and the security policy. It runs
one client per server. Servers expose three primitives: tools,
which are actions the model decides to call; resources, which are
read-only data the application attaches as context; and prompts,
which are templates the user invokes.

Who controls each primitive is the detail that matters. Tools are
model-controlled, which makes tool descriptions part of the attack
surface, a topic for Week 3. It is also worth noting that MCP
roots were always advisory scoping, never a security boundary.
Access control has to come from permissions and sandboxing.

A2A standardises the agent-to-agent boundary. Each agent publishes
an Agent Card describing its skills and authentication requirements.
Work runs as a task with a defined lifecycle, and results return as
artifacts. The remote agent stays opaque: its prompt, memory and
tools are not exposed. MCP and A2A are complementary, not competing
layers. One connects agents to tools, the other delegates between
agents.

### Practitioner: Roberto Rodriguez

Rodriguez leads AI for security operations work at NVIDIA, founded
the Open Threat Research community, and created Dapr Agents, now
part of the CNCF ecosystem. His central argument is that enterprise
agents need durable execution: deterministic workflow steps,
retries, recovery and observability, rather than a model loop
alone. He built Dapr Agents after finding that threat hunting
needed control over execution order and resilience when components
fail.

The product implication is direct. An agent that crashes halfway
through a remediation is a product failure a security team will not
tolerate twice. Reliability and auditability are features buyers
pay for, which is why Dapr Agents runs each invocation as a durable
workflow with a registry and OpenTelemetry tracing.

Question for Rodriguez: in a SOC agent, where do you draw the line
between deterministic workflow steps and model-decided steps? That
boundary is effectively the product design decision.

### Production architecture for the triage agent

Enrichment capabilities (indicator reputation, asset context,
ATT&CK mapping) become MCP tools. The triage agent exposes itself
over A2A to a SOAR orchestrator. Every verdict is recorded as a
task with an artifact an analyst can audit. That is the shape I
would defend in a design review.
