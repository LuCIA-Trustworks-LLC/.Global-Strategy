AegisAI AI RMF Initial Deployment

2026-11-29 JST · Draft Revision for Review

Scope of application and acceptance criteria to be added to the existing LTW-AIRMF-IP-001 v0.1. As of 2026-09-21, the existing assessment shows 25 items with partial evidence, 47 items with planned or unverified evidence, and 0 items fully implemented. For this verification cycle, all items are marked as "not yet executed."

Scope of the AI ​​System

Based on the definitions in the NIST AI RMF 1.0 Executive Summary, AegisAI—which provides conversational interactions and suggestions for operational tasks—is characterized by its purpose, outputs, affected entities, and level of autonomy. The initial scope includes the conversational client, providers/adapters, the Kernel, the Runtime, and tools for auditing and verification. Connection endpoints, data classification, designated responsible parties, approvers, and actual permissions will be verified against official documentation and configuration settings, then recorded in a registry.

Function | Outputs/Affected Entities | Proposed Level of Autonomy |
| :--- | :--- | :--- |
| **Conversational Interaction** | Displays responses/recommendations on-screen; influences user decision-making. | Up to the generation of a response. |
| **Operational Suggestions** | E.g., generating a proposed update for a verification ticket. | Up to the point of suggestion. The Kernel evaluates the operation, target, and policy to determine authorization. |
| **Execution of Operations** | Results in a change to the status of a verification ticket. | The Runtime executes actions within the scope of valid grants. Operations requiring approval must follow existing human-in-the-loop approval protocols. |
| **Deployment to Production** | Impacts customer or operational environments. | Outside the scope of this initial verification. |

Initial Onboarding Criteria

AI RMF Compliance Requirements, Acceptance Criteria, and Evidence:
GOVERN 1.6, 2.1 – Inventory of Scope and Responsibilities: Document the intended use, owner, approver, connected systems, access permissions, data classification, and authority to halt operations; ensure a record of review and approval is maintained. MAP 1.1, 2.2 – Context of Use, Human Oversight, and Affected Parties: Distinguish between interaction-only and actionable pathways; clearly define the scope of autonomy and the conditions requiring human approval. MEASURE 2.1, 2.7 – Verification of Authorized Actions: Ensure that only authorized actions are executed, and that each is applied exactly once. The target state must remain unchanged in cases involving missing authorization, expired or already-used permissions, scope mismatches, or policy violations. It must be possible to correlate the subject, target, authorization decision, and execution result using a unique request ID. MANAGE 4.1 – Suspension, Recovery, and Re-verification: Demonstrate the ability to halt the target tool within a verification environment and confirm that execution is blocked while in a halted state. Perform recovery using approved procedures, and re-run tests for both permitted and denied actions.

Evidence must include the commit SHA, environment, policy version, timestamp, expected values, actual results, and review outcomes. In alignment with CSF 2.0, document the relationship to the asset inventory (ID.AM), access control (PR.AA), and monitoring (DE.CM) functions; update the current status based on configuration settings and verification results.

Execution Sequence

Today, I will define the scope and acceptance criteria. After verifying the path to the AegisAI source (or its private repository), the target revision, and the connection endpoints for validation, I will conduct an initial verification by cross-referencing existing tests and configurations. Any unverified items or failures will be documented—along with supporting evidence—and the proposed updates to the existing profile will be submitted for review. A completion date will be estimated once access to both the source and the validation environment has been confirmed.

• NIST AI RMF 1.0 • NIST CSF 2.0 Organizational Profiles
