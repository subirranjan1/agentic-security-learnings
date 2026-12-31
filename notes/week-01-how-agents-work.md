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

## Day 3: Memory, RAG and grounding

An agent's context window is working memory. It holds the system
prompt, the conversation, tool results and retrieved documents for
one run, then it is gone. Anything the agent needs across runs has
to live outside the model: a database, a vector store, files, or
summaries written back into future context. That external store is
where memory becomes a security problem, because it persists.

There are four kinds worth separating. Working memory is the
context window. Episodic memory is records of past runs and
decisions. Semantic memory is knowledge: documents, runbooks,
policies, usually retrieved through RAG. Procedural memory is how
to do things: skills, playbooks, tool definitions. Each has a
different owner, a different update path, and a different blast
radius when poisoned.

RAG is retrieval, not understanding. Documents are chunked,
embedded into vectors, and stored. At query time the system embeds
the question, retrieves the nearest chunks, optionally reranks
them, and places them in context. The model then answers with
those chunks in front of it. Grounding means the answer is tied to
retrieved evidence rather than the model's prior knowledge. It
reduces hallucination. It does not eliminate it, and it introduces
a new dependency: whoever controls the corpus controls part of the
answer.

The failure modes follow from that. Stale documents produce
confident, outdated answers. Poor chunking separates a rule from
its exception. Retrieval returns text that is similar but not
relevant, and the model treats presence in context as authority.
Citations can be attached to claims the cited chunk does not
support. And because retrieved text enters the same context as
instructions, a poisoned document is an injection vector that
survives across sessions. OWASP lists this as ASI06, memory and
context poisoning, in its Agentic Top 10.

### Applied to the triage agent

Three memory surfaces matter here. Asset context is semantic
memory: which hosts are critical, who owns them, what normal looks
like. If that store is wrong or manipulated, severity judgements
shift silently. Runbooks and detection logic retrieved through RAG
shape the recommended next step; a poisoned or stale runbook
produces a plausible but wrong response. Past verdicts are episodic
memory, and the most dangerous of the three. If analyst feedback
and prior verdicts are fed back as examples, an attacker who can
influence a few early verdicts can train the agent's future
behaviour. Feedback loops need the same controls as training data.

The controls are mostly unglamorous. Provenance on every memory
write: who or what wrote it, when, from what source. A write gate,
so the agent cannot persist its own conclusions without review.
Expiry, so context decays instead of becoming permanent truth.
Tenant and user isolation in the vector store, enforced by the
database rather than by prompt. Retrieval filters applied before
ranking, not after. And evaluation that tests grounding directly:
does the verdict change when the runbook changes, and does the
agent say so when retrieved evidence conflicts with the alert?

The design principle is the same one from Day 1. Memory is data
the model reads, not instructions it obeys, and the system has to
enforce that distinction because the model will not.

## Day 4: Multi-agent orchestration and lifecycle

A multi-agent system splits work across specialised agents: one
investigates, one enriches, one writes the report, one checks the
others. The patterns are consistent. In supervisor or
orchestrator-worker designs, a lead agent decomposes the task and
delegates to workers. In handoff designs, control passes from one
agent to the next, each owning a stage. In debate or critic
designs, a second agent reviews the first agent's output before it
is acted on.

The honest engineering view is that multi-agent is a cost, not a
feature. Every additional agent adds latency, token spend,
coordination overhead and new failure modes, and agents are poor
at passing complete context to each other. The cases where it earns
its keep are narrow: genuine specialisation with different tools
or permissions, parallelism on independent sub-tasks, and
separation of duties, where the agent that acts is not the agent
that approves. A single agent with good tools beats a committee
for most workflows, and vendors who lead with agent count are
usually selling architecture, not outcomes.

Security changes shape when agents talk to each other. An
orchestrator that trusts worker output inherits every worker's
compromises; a poisoned sub-agent result becomes the lead agent's
ground truth. Delegation also blurs authority. When agent A asks
agent B to act, whose credentials does B use, whose permissions
bound the action, and who is accountable in the audit log? OWASP
covers this ground with ASI07, insecure inter-agent communication,
and ASI08, cascading failures, where one agent's error propagates
through dependent agents faster than a human can intervene. The
controls mirror distributed systems practice: authenticate agents
to each other, scope delegated authority to the task, validate
inputs and outputs at every boundary, and cap fan-out, spend and
recursion depth in the harness.

Lifecycle is the other half of the topic, and the part demos skip.
A production agent has an identity that is provisioned, scoped,
rotated and revoked. It has versions: prompt, model, tools and
policy change independently, and each change can alter behaviour
without a code deploy. It has state that must survive restarts,
which is the durable execution point from Day 2. It needs
observability at the level of decisions, not just requests: what
the agent saw, what it called, what it concluded, and what a human
approved. And it needs a kill switch that works when the agent is
mid-task, plus a decommissioning path that revokes credentials and
deletes or archives its memory. Most agent incidents in production
will not be exotic attacks. They will be an agent with stale
permissions, an unreviewed prompt change, or a runaway loop with a
credit card attached.

### Applied to the triage agent

The defensible design is one triage agent, enrichment as tools,
and a separate verifier step rather than a second free-running
agent: a deterministic check that the verdict is consistent with
the enrichment evidence, plus human review below the confidence
threshold. If a SOAR orchestrator delegates to the triage agent
over A2A, the delegation must carry scoped, short-lived authority
and every verdict returns as an auditable artifact. Separation of
duties is the one multi-agent pattern worth paying for here: the
agent that recommends closing an alert should never be the agent
that closes it.
