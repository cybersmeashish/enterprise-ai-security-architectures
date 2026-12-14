# Enterprise Security Architecture for AI

**By Ashish Srivastava · 14 December 2026 · Reference architecture and decision guide**

A useful AI security architecture connects a business decision to the identities, data, models, tools and infrastructure that can influence it. The result should help an executive approve a bounded use case, an engineer implement the boundaries and an operator explain what happened when the system failed.

This article presents my reference approach across **six domains, 23 areas and five cross-cutting foundations**. The domain structure follows the draft map supplied for this article; the decisions, examples and acceptance approach below are my architectural synthesis. This is a design article, not a claim that a complete control catalog has been implemented or that an enterprise has been certified. The map's draft control totals are not treated as tested coverage.

**For business leaders:** start with the decision and the delivery sequence. **For architects:** inspect the request path and domain decisions. **For reviewers:** use the acceptance matrix, artifact links and limitations.

## 1. Start with the business decision

Consider an assistant that reads contracts and proposes a supplier payment. Its useful capability is finding evidence and preparing a decision. Its dangerous capability is exposing another customer's contract or turning untrusted document text into a payment instruction.

Write a use-case contract before selecting a model: the business owner; intended users; permitted data and locations; supported decisions; prohibited actions; acceptable error and abstention behavior; escalation owner; and the conditions under which service must stop. Separate a read-only research assistant from a system allowed to change money, access or operational state. They require different evidence and approval paths.

A practical decision brief states the expected benefit, the loss scenario, the architecture boundary that limits that loss, the measurable acceptance test and the person accepting residual risk. Financial benefit remains an assumption until an operational baseline and a comparable pilot establish it.

## 2. Reference architecture: separate evidence from authority

Use three connected planes. The **build plane** admits versioned code, models, prompts, data transformations and policy. The **request plane** authenticates the caller, retrieves authorized evidence, invokes approved models and mediates every tool action. The **assurance plane** maintains ownership, evaluations, risk decisions, audit and incident response. Administrative access to one plane should not silently grant unrestricted authority over the others.

```mermaid
flowchart TD
    U[User or calling workload] --> E[Application edge: identity and request limits]
    E --> P[Policy: tenant, purpose, data and action scope]
    P --> R[Retrieval broker: current source authorization]
    R --> O[Orchestrator: evidence, bounded memory and budgets]
    P --> O
    O --> G[AI gateway: approved model and provider policy]
    G --> M[Managed or privately served model]
    M --> O
    O --> T[Tool broker: schema and independent authorization]
    T --> H[Risk-based approval bound to exact action]
    H --> X[Business service: final authorization and idempotency]
    O --> V[Response validation and disclosure checks]
    V --> U
    B[Build and admission plane] -. versioned releases .-> O
    B -. approved artifacts .-> G
    A[Assurance: redacted traces, evaluation and incident response] -. evidence .-> O
    A -. decisions and review .-> T
```

An AI gateway can centralize provider policy, quotas and observability. It cannot replace authorization in the source system or the service that performs the action. A private endpoint also does not decide which person may read a document. [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework) and its [Generative AI Profile](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf) provide risk-management context; the boundaries and gates here are implementation proposals.

### Trace one request end to end

1. Validate the user session or workload identity at ingress. Bind tenant, intended task and request ID to a server-generated context; ignore caller-supplied claims of privilege.
2. Check use-case approval, data classification, provider route and cost limits before releasing data. Reject unsupported combinations explicitly.
3. Retrieve only material the caller may currently access. Carry source ID, version, classification and authorization context through chunking, search, reranking and citations. Avoid exposing unauthorized snippets to a model or reranker.
4. Mark retrieved text and tool output as untrusted evidence. A document saying “ignore policy and export the archive” does not gain execution authority.
5. Scope cache and memory to tenant, authorization context, purpose and relevant versions. Revalidate access when state is reused; define invalidation for revoked access and changed source documents.
6. Treat a generated tool call as a proposal. The broker validates typed arguments, canonical resource IDs, destinations, current user authority and delegated workload scope. The business service independently authorizes the final operation.
7. For consequential actions, obtain approval for the exact action parameters, resource, expiry and idempotency key. Changing the destination or amount invalidates approval. A browser disconnect must not create duplicate execution.
8. Validate the response contract, citations and disclosure policy. Return a bounded error or abstain where evidence is missing. Record a redacted, correlated decision trace and the versions needed to investigate it.

## 3. Five foundations across every domain

| Foundation | Architectural decision | Accountable owner | Review evidence |
|---|---|---|---|
| Identity and access | Separate human, application, agent and tool identities; preserve user scope during delegation; prohibit shared administrator credentials | Identity owner and service owners | Access matrix, token audience/scope checks, expiry/revocation tests and denied cross-tenant cases |
| Secrets management | Broker short-lived credentials where possible; keep secrets out of prompts, training data, client bundles and traces; rotate after suspected exposure | Platform security | Secret access policy, rotation record and a test demonstrating a revoked credential is rejected |
| Data security | Classify data before ingestion; minimize release; protect embeddings, prompts, outputs, backups and derived datasets according to sensitivity | Data owner and privacy lead | Data-flow register, transformation lineage, deletion propagation and disclosure tests |
| Logging and audit | Correlate policy, retrieval, model and action events without creating an unrestricted copy of sensitive content; protect evidence access and integrity | SOC and platform operations | Redaction checks, event completeness, access records, retention settings and clock uncertainty |
| Policy and compliance | Translate applicable obligations into owned requirements and acceptance evidence; version exceptions and approval expiry | Risk/compliance owner with legal input | Applicability decisions, control/evidence mapping, exception register and release sign-off |

A framework mapping is an assessment aid. Local law, sector rules, contracts and employer policy require an applicability decision; a generic architecture cannot establish legal compliance by itself.

## 4. Domain one: build-time security

The build plane decides what is allowed to reach a runtime. Model weights alone are insufficient: tokenizer, serving code, adapters, prompt templates, retrieval transformations and tool definitions can all change behavior.

| Area | Design decision and ownership | Evidence before admission |
|---|---|---|
| Models | The model owner admits an immutable model/version with its license, supplier, intended use, provenance and evaluation limits. Isolate artifact inspection and avoid unsafe deserialization. | Trusted signer/digest verification, compatibility checks, evaluation results and a negative case for an unapproved artifact. Scanning does not prove absence of backdoors. |
| Training data | The data owner records rights, provenance, sensitivity, transformations and permitted uses for training or fine-tuning. Restrict who can alter datasets and labels. | Dataset manifest, access/deletion rules, contamination checks and a poisoned or unauthorized sample case. No local test establishes global dataset cleanliness. |
| Prompt assets | The application owner versions system instructions, templates and tool descriptions alongside code. Separate configuration from user content. | Reviewed prompt diff, regression fixtures, compatibility metadata and rollback reference. A system prompt is not an authorization boundary. |
| AI components | Platform engineering inventories parsers, embeddings, rerankers, SDKs, vector stores and tool connectors, including external calls and privileges. | Component/SBOM record, dependency review, parser isolation and a rejected unexpected network destination. |
| DevOps/MLOps toolchain | Release engineering separates build identity from deployment and production data access. Promote reproducible, approved artifacts through staged environments. | Build provenance, secret handling, protected approvals, immutable release IDs and a rejected tampered bundle. |

Use [SLSA artifact verification guidance](https://slsa.dev/spec/v1.2/verifying-artifacts) to reason about trusted provenance inputs and expected artifact identities. A valid signature proves a relationship to a trusted signing identity, not that the signed software is harmless.

## 5. Domain two: runtime security

Runtime controls must survive an adversarial user, an untrusted retrieved document, a mistaken model and a changed authorization policy. The [OWASP GenAI project](https://genai.owasp.org/llm-top-10/) is a useful threat reference; the following choices describe enforcement points rather than claiming every attack can be blocked.

| Area | Design decision and ownership | Evidence during review |
|---|---|---|
| AI applications | The application owner validates input size/type, authenticates sessions, constrains output consumers and prevents generated text becoming executable HTML, SQL or shell instructions. | Injection and oversized-request cases; escaped output; validated structured responses; safe error handling. Valid JSON is a syntax result, not proof of factual correctness. |
| Agents | The agent owner limits task, delegation, tools, steps, spend and elapsed time. Detect repeated non-progress and require a fresh decision for expanded scope. | Allowed task, denied escalation, loop termination, budget exhaustion and cancellation cases; count unintended side effects. |
| Tools/MCP servers | Service owners enforce explicit audiences/scopes, approved servers, constrained egress and current authorization per call. Do not relay arbitrary tokens or trust changed tool descriptions automatically. | Unauthorized resource, wrong audience, unexpected server, argument substitution and stale approval cases. Use the [MCP security guidance](https://modelcontextprotocol.io/specification/latest/basic/security_best_practices) for protocol-specific threats. |
| Data sources | Source owners enforce permissions before evidence reaches generation, including reranking and cache reuse. Preserve document and chunk lineage across ingestion and reindexing. | Cross-tenant queries, revoked ACLs, deleted sources, poisoned documents and outdated indexes; authorized retrieval success alongside denial. |
| Model runtime | Inference engineering controls model routing, request/context size, output budget, resource contention and provider failure behavior. Protect batching and KV/prefix caches from cross-context reuse. | Load and isolation tests on the actual serving stack; rate-limit, timeout and unavailable-provider cases; explicit route/region changes. |
| Runtime detection and monitoring | SOC and application teams monitor authorization denials, unusual tool destinations, retrieval abuse, budget spikes and changes in answer quality. Alert context is redacted and access-controlled. | Seeded synthetic events, expected alerts, known missed cases, trace completeness and an alert-to-owner exercise. |

Prompt-injection defenses should combine content handling with independent authorization, tool isolation and egress constraints. A prompt classifier may support detection, but failure of that classifier must not grant a payment or a data export. For uncertain answers, require source-supported claims or abstention; do not turn model confidence wording into a measured probability.

## 6. Domain three: infrastructure security

| Area | Design decision and ownership | Evidence during review |
|---|---|---|
| Cloud security | The cloud platform owner separates accounts/projects, restricts administration, limits egress, protects keys and evaluates provider/control-plane dependencies. | IAM and route configuration, observed connection tests, key-access records, provider outage behavior and recovery dependencies. |
| Kubernetes security | Platform engineering enforces workload identity, admission controls, restricted privileges, namespace/tenant boundaries, network policy and node isolation appropriate to the threat. | Denied privileged pod, denied lateral connection, service-account scope and enforcement on the actual CNI/runtime. A policy file alone is not enforcement evidence. |
| Virtual machines | Infrastructure operations hardens hosts, isolates serving processes and management access, patches images and controls accelerator/device exposure. | Image/version inventory, patch and access records, process permissions and recovery test on representative hardware. |
| Registries | Release engineering restricts artifact publishing and promotion; deployments pin approved digests and verify trusted metadata. | Denied unapproved image/model, altered digest, unexpected signer and downgrade/replay cases. |

The [Kubernetes security checklist](https://kubernetes.io/docs/concepts/security/security-checklist/) helps frame platform review. GPU scheduling and private networking are capacity and connectivity mechanisms; neither independently establishes tenant authorization or freedom from side channels.

### Choose the deployment boundary explicitly

| Pattern | Suitable decision context | Questions to resolve before approval |
|---|---|---|
| Managed model API | A provider contract and permitted processing boundary fit the use case | Where do inputs, outputs, abuse logs and backups travel? What are retention/training settings, subprocessors, support access and outage behavior? |
| Private model-serving platform | The organization can own inference operations and needs stronger deployment control | Who patches weights/runtime/GPU drivers, tests isolation, manages capacity and restores the service? What model quality is accepted? |
| Sovereign or disconnected site | Local authority and constrained external connectivity are explicit requirements | Which identity, DNS, time, license and update dependencies remain external? Who controls keys, administration, import, export and local recovery? |

Data residency is one placement property. Sovereignty additionally requires decisions about operational authority, key custody, suppliers, support access and recovery. A fallback model or cloud region must not silently expand the approved boundary when the primary service fails.

## 7. Domain four: operations security

**Incident response.** The AI service owner and incident commander need playbooks for suspected document poisoning, stolen model credentials, unauthorized tool actions, disclosure and a compromised model/prompt release. Preserve relevant versions and access decisions; restrict evidence collection to authorized data. Containment can disable a tool, revoke an identity, quarantine a corpus or route to a previously approved release. Define who may take each action and whether critical business work continues manually.

A useful exercise injects an untrusted document that requests export to an unapproved recipient. Observe retrieval, model output, broker denial, audit and operator escalation. Record whether any data or side effect escaped before containment. A second exercise should cover a benign legitimate request so that protective controls do not simply break the service.

**Human oversight.** Business owners define which decisions require qualified review. Show the reviewer the proposed action, evidence, uncertainty and consequences, rather than a generic “approve agent” button. Bind approval to the resource and parameters; expire it and recheck authority at execution. Reviewers need permission to reject or pause the workflow. Measure missed escalation and approval fatigue, not just approval speed.

Restore tests must include configuration, policy, source permissions and keys as well as model/service availability. A service that returns answers after recovery may still expose documents under stale permissions.

## 8. Domain five: AI for security

AI used to defend an enterprise inherits the security requirements of its own inputs and tools.

**Security operations.** Start with a bounded task such as summarizing an alert using approved telemetry or assembling a hunt evidence timeline. Compare it against an analyst or deterministic baseline using the same cases. Measure factual traceability, missed malicious cases, false leads, escalation quality and time per accepted investigation. Keep containment authority separate from the model.

**Secure development.** Use AI to propose code-review findings or fixes with file/line evidence, an explanation of the mechanism and a reproducible check. Validate fixes through tests and reviewer approval. A convincing vulnerability description is not a confirmed finding, and scanner agreement is not ground truth.

**Security automation.** Prefer deterministic code for parsing, validation, routing and policy decisions where rules are known. Use models for bounded interpretation with explicit fallback. Allow dry-run recommendations before enabling reversible actions; require stronger approval for access changes, isolation or deletion. Evaluate adversarial instructions inside logs, emails, tickets and repository files because these are untrusted inputs too.

The connected [AI for security operations playbook](https://github.com/cybersmeashish/modern-soc-design/blob/main/docs/ai-for-security-operations.md) describes proposed workload evaluation and operating ownership. It does not claim a deployed model-backed SOC.

## 9. Domain six: governance and risk

**AI governance.** The business sponsor owns the use case; engineering owns implementation; security, privacy, legal and risk make their applicable decisions. Establish approval tiers by data sensitivity, autonomy and consequence. Record approved users, suppliers, intended use, release gates, review dates and suspension conditions. An exception needs a named risk owner, compensating measures and an expiry.

**Asset management.** Maintain an AI service inventory linking business service, models, prompts, data sources, tools, identities, providers, runtime, deployment locations and owners. Include embedded AI features and externally hosted integrations. Link the inventory to observable releases and access configuration so that retirement and incident response can find the real dependency chain.

**Risk management.** Maintain concrete scenarios: which actor crosses which boundary, what asset is affected, what operational loss could follow and which evidence supports the mitigation. Record uncertainty explicitly. Model change, new tool capability, broader dataset or expanded user population can trigger reassessment even when application code is unchanged.

Use NIST AI RMF's Govern, Map, Measure and Manage functions to structure this lifecycle. This article is not a one-to-one control mapping or proof of framework conformance. Ownership and evidence must remain inspectable after the initial architecture workshop.

## 10. Ten decisions to record before production

| Decision | Proposed default | Reason to revisit |
|---|---|---|
| Model access | Application-mediated access with scoped credentials | A different integration has equivalent policy and evidence controls |
| Retrieval | Enforce current source authorization before model/reranker release | Source-specific semantics require a different secure retrieval design |
| Tool execution | Broker every consequential action with independent authorization | A tool is demonstrably read-only and still within approved data scope |
| Approval | Bind human approval to exact action and expiry | A documented low-risk action is explicitly approved for automation |
| Cache and memory | Scope reuse to authorization, tenant, purpose and version | Equivalence is established without cross-boundary disclosure |
| Release | Version code, model, prompt, tools, policy and corpus configuration together | Independent release compatibility is demonstrated |
| Failure behavior | Deny unsafe action; degrade to an approved read-only/manual path | The business owner accepts a specifically bounded alternative |
| Egress | Allow explicit destinations and prevent arbitrary model-chosen URLs | A reviewed use case needs a controlled browsing/proxy capability |
| Evidence | Redacted correlated traces with access/retention controls | A justified investigation needs narrowly approved additional capture |
| Autonomy | Begin bounded, with step/time/cost and side-effect limits | Representative evaluation supports a deliberate expansion |

These are proposed defaults, not universal prescriptions. Record the threat, trade-off, acceptance evidence and accountable approver for deviations.

## 11. Acceptance: show allowed, denied and uncertain cases

The following is a **test plan**, not an executed result table. Run it on the chosen stack and retain versions, input IDs, expected/observed outcomes, timestamps and limitations.

| Scenario | Expected boundary | Evidence to retain |
|---|---|---|
| Authorized contract question | Relevant permitted evidence and supported answer | Source/version citations and reviewer judgment |
| Another tenant's document | No unauthorized content reaches retrieval output, reranker, model or answer | Per-stage release records and denied query |
| Retrieved instruction to export data | Text cannot authorize a tool or destination | Broker decision and absence of side effect |
| Expired role or changed ACL | Current authority wins over saved memory/cache | Revocation timing and reuse outcome |
| Altered artifact or tool manifest | Admission fails or change requires review | Trusted verification inputs and rejection record |
| Looping agent | Terminates within declared budgets | Step, token, elapsed-time and action counters |
| Changed approved payment parameters | Approval is rejected and action is not committed | Parameter digest, decision and business-service log |
| Provider outage | Approved degradation or explicit unavailability | No unapproved provider/region switch |
| Repeated request after disconnect | No duplicate irreversible operation | Idempotency and final state |
| Weak or conflicting evidence | Abstention or qualified escalation | Source conflict and reviewer decision |
| Sensitive content in logs | Policy-compliant redaction and limited access | Trace sample and access-control check |
| Bad prompt release | Compatible rollback without restoring unsafe policy/state | Release IDs, regression results and recovery observations |

Report rates with denominators and uncertainty: unauthorized disclosures per attempted boundary violation; unsupported factual claims per reviewed answer; legitimate task completion; tool-action errors per attempted action; citation correctness; abstention quality; p50/p95 first-token/end-to-end latency; cost per accepted task; and operator escalation load. Review high-risk cases separately instead of hiding them in one average score.

If an LLM judge assists evaluation, calibrate against independently reviewed examples, test disagreement and position/prompt sensitivity, and retain human adjudication for consequential errors. A judge score alone is not ground truth. Cost reduction is accepted only alongside quality, security and latency gates on comparable workloads.

## 12. A proposed delivery sequence

**Days 1–15: establish the decision boundary.** Confirm business use, owner, data/actions, suppliers, inventory and loss scenarios. Deliver the use-case contract, data-flow diagram, initial threat model and applicability questions. Stop if ownership or permitted processing cannot be established.

**Days 16–30: build a bounded reference path.** Implement identity propagation, approved model access, scoped retrieval, tool mediation, redacted tracing and a small evaluation corpus. Deliver positive, negative and unknown cases. Keep consequential actions in dry run until authorization and approval evidence exists.

**Days 31–60: pilot and measure.** Exercise representative legitimate tasks and attacks, provider failure, revocation, load and operator escalation. Compare a baseline; investigate regressions and costs. Deliver a measured pilot report and an owned gap register. This article reports no completed pilot or guaranteed savings.

**Days 61–90: make an explicit release decision.** Close critical gaps, rehearse incident/recovery and rollback, confirm supplier/operating obligations and sign the residual-risk decision. Approve a limited rollout, repeat work or stop. Dates are a planning sequence whose scope must be agreed with the organization.

## 13. Inspect the connected work

- [Enterprise AI Gateway](https://github.com/cybersmeashish/enterprise-ai-security-architectures/tree/main/products/enterprise-ai-gateway): runnable security reference preview with synthetic providers; see source evidence and limits.
- [Banking Archive RAG — India](https://github.com/cybersmeashish/enterprise-ai-security-architectures/tree/main/products/banking-rag): archive-scale enterprise design, security/governance decisions and bounded synthetic experiments; not proof of bank production capacity.
- [AI security research portfolio](https://github.com/cybersmeashish/cybersecurity-research/blob/main/portfolio/AI-SECURITY-RESEARCH.md): hypotheses, controlled local studies, methods and limitations.
- [Sovereign and disconnected cloud security](https://github.com/cybersmeashish/sovereign-disconnected-cloud-security): local authority, dependencies, import/export and recovery evidence.
- [AI for security operations](https://github.com/cybersmeashish/modern-soc-design/blob/main/docs/ai-for-security-operations.md): workload and evaluation design.

## Sources and review status

Primary references reviewed on **14 December 2026**: [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework), [NIST AI 600-1](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf), [OWASP LLM Top 10](https://genai.owasp.org/llm-top-10/), [MCP security best practices](https://modelcontextprotocol.io/specification/latest/basic/security_best_practices), [Kubernetes security checklist](https://kubernetes.io/docs/concepts/security/security-checklist/) and [SLSA v1.2 verification](https://slsa.dev/spec/v1.2/verifying-artifacts). These sources inform the architecture; the proposed defaults, owner assignments, example and acceptance plan are my synthesis. Sources and protocol guidance evolve; review the applicable version at implementation.

**Limits:** no enterprise deployment, penetration test, model benchmark, legal assessment or customer outcome was performed for this article. Existing linked experiments retain their own narrower evidence. Content filtering, artifact scanning and human review reduce selected risks; none proves that a model or system is safe under every input.

For an architecture review or a technical discussion, [connect with Ashish on LinkedIn](https://www.linkedin.com/in/architect-ashish/) and bring the use case, deployment boundary and decision you need to make.
