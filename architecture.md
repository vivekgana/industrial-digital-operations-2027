# Reference architecture (proposed)
```mermaid
flowchart TD
 A[Client or agent] --> B[SemanticShield policy gateway]
 B --> C[Scoped service API]
 C --> D[SLayer metrics and telemetry]
 C --> E[SemanticPassport evidence]
 C --> F[SemanticForge compilation]
 C --> G[SemanticCompute benchmark and routing]
 C --> H[SemanticMotion simulation adapter]
 H --> I[Local guarded hardware service]
```
Start with Python/FastAPI, typed JSON schemas, PostgreSQL, OpenTelemetry and local containers. Evaluate OPA/Cedar for policy, ROS 2 for Motion, OpenLineage for provenance; verify licenses. Shared contracts: tenant, principal, tool, resource, schema version, correlation ID, approval digest, timestamps and evidence hash. Default deny, least privilege, tenant isolation, short-lived credentials, replay prevention, redacted logs, human approval for irreversible actions. No remote public actuation; independent local safety controls. Separate commerce and robot identities. Use synthetic data and mock integrations initially. Deploy only after tests, threat review, backup/rollback and cost review. No claim of functional safety or regulatory compliance.
