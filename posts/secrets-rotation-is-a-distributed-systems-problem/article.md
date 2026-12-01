# Rotating a Secret Is a Distributed Systems Problem

*A practical architecture guide for Java, Spring Boot, PostgreSQL, Kubernetes and cloud identity.*

> A secret is not truly rotated just because a vault says that a new value exists. It is rotated when consumers have adopted the replacement, dependencies remain healthy, and the old credential is safely invalidated.

## The problem hidden behind "Rotate now"

A database password, OAuth client secret, GitHub App key, or third-party API token may have dozens of consumers. Those consumers refresh at different speeds. Some cache values. Others hold long-lived connections. Some do not support overlapping credentials or a secondary key.

Rotating the producer before preparing the consumers creates an outage. Leaving the old credential active indefinitely weakens the original security objective.

The correct architecture is a **credential lifecycle workflow**, with dependency discovery, transition states, health checks, rollback criteria and auditability.

## First classify the credential

The controls depend on the type of secret:

| Type | Recommended approach | Typical challenge |
|---|---|---|
| Cloud workload identity | Short-lived, automatically issued identity credentials | Trust boundary and IAM policy |
| Database credential | Dynamic leased credential, or dual-user rotation when supported | Existing pools and active sessions |
| Third-party API key | Overlap old and new keys when the provider permits | Unknown consumer inventory |
| Signing key | Key IDs, acceptance window and explicit verification policy | Tokens signed before the cutover |
| Webhook secret | Validate both versions temporarily and enforce a deadline | Out-of-order or delayed events |

Do not assume a uniform rotation algorithm for all providers.

## Rotation as a state machine

```mermaid
stateDiagram-v2
    [*] --> INVENTORIED
    INVENTORIED --> PREPARED: dependencies + policy verified
    PREPARED --> ISSUED: create replacement
    ISSUED --> DISTRIBUTING: make available to consumers
    DISTRIBUTING --> VALIDATING: consumers refresh
    VALIDATING --> ACTIVATED: health + adoption gate passed
    VALIDATING --> ROLLBACK: readiness/health failure
    ACTIVATED --> REVOKED: old version drained
    REVOKED --> COMPLETED: audit recorded
    ROLLBACK --> PREPARED: safe retry
    COMPLETED --> [*]
```

Each transition should be idempotent, observable and persisted. A retry must resume the same operation rather than issuing a new uncontrolled credential.

## A Java/Spring orchestration boundary

Represent rotation state explicitly. The following types model the *domain contract* rather than a complete implementation:

```java
enum RotationPhase {
    INVENTORIED, PREPARED, ISSUED, DISTRIBUTING,
    VALIDATING, ACTIVATED, REVOKED, COMPLETED, ROLLBACK
}

record RotationRequest(UUID operationId, String secretRef) {}

record RotationSnapshot(
    UUID operationId,
    String secretRef,
    String oldVersionRef,
    String newVersionRef,
    RotationPhase phase
) {}

interface CredentialProviderPort {
    String issueReplacement(String secretRef, UUID operationId);
    void revokeVersion(String secretRef, String versionRef);
}

interface ConsumerReadinessPort {
    boolean allRequiredConsumersReady(String secretRef, String versionRef);
}
```

A durable `rotation_operations` table can record an operation ID, planned consumer set, old and new **version references**, transition times and last error. Never persist raw secret values or write them to logs. Use provider-native identity and least-privilege access to retrieve material.

An orchestration service may choose the next safe transition by evaluating the persisted state and the provider's current state. Protect against two concurrent rotation workflows for the same secret with a serialized coordinator or fencing token. Always verify external state after timeout before retrying a side-effecting operation.

## What happens to Java connection pools?

For a database password, updating a secret store does not automatically replace existing HikariCP connections. Existing authenticated sessions may continue until their lifecycle ends, while *new* connections may start failing if the new password and pool configuration disagree.

Plan a bounded rollover: provision replacement credentials, update connection factories/pools, verify queries using the new identity, drain old connections, and only then revoke the old identity. The exact mechanisms depend on the database, pool and deployment approach. Avoid assuming that changing a Kubernetes environment variable changes a running process.

Alternating database users can provide an overlap window. AWS Secrets Manager documents alternating-user rotation for databases; Vault supports dynamic database credentials and leases. These are related patterns, not interchangeable guarantees.

## Consumer discovery is the hard part

Before rotation, determine:

- Which applications, CI/CD pipelines, scheduled jobs and humans use the credential?
- Who owns each consumer and what is the approved maintenance window?
- Can the provider issue two active keys, or must this be a coordinated cutover?
- How often do consumers refresh secrets? Is a restart required?
- What constitutes a successful probe for each consumer?
- Can the old credential be revoked immediately or only after a documented drain window?

When inventory is incomplete, treat automatic global revocation as a dangerous operation.

## Kubernetes considerations

Kubernetes Secret objects are not a full secret lifecycle system. Encryption at rest, RBAC, audit trails and external secret injection have separate responsibilities. Credentials injected as environment variables are not transparently refreshed in existing processes; mounted Secret volumes have update behavior but applications must still re-read them and support reconfiguration.

For sensitive systems, prefer workload identity or short-lived credentials over long-lived static keys where the provider supports them.

## Security and operational guarantees

**Security**
- Least privilege for rotation workers and consumers.
- No plaintext secrets in logs, exceptions, metrics or catalog exports.
- Signed and authenticated provider callbacks where applicable.
- Version references and immutable audit events, not secret payloads.
- Approval gates for high-impact or non-reversible revocations.

**Reliability**
- Version-aware consumers and explicit acceptance window.
- Idempotent execution with per-secret mutual exclusion.
- Timeout classification: unknown outcome is not a failed issuance.
- Health probes before revocation.
- Recovery procedure with a known-good version where supported.
- Alert on partial rollout, expired lease, unexpected old-version usage and drift.

## The trade-off

A centralized rotation plane can standardize policy and audit, but it must not become a single account with universal destructive access. Provider adapters should hold narrow permissions. Federated identity and dynamic credentials can eliminate parts of the rotation workflow entirely.

The goal is not a "rotate everything" button. The goal is an architecture that can prove the replacement works before removing what worked yesterday.

## Verification checklist

- [ ] Credential inventory includes owner, provider, consumers and risk classification.
- [ ] Rotation policy matches provider support (dual-key, alternating-user, dynamic lease or forced cutover).
- [ ] Replacement creation is idempotent and durable.
- [ ] Consumers refresh or restart predictably.
- [ ] Health and adoption checks gate revocation.
- [ ] Rollback and unknown-outcome handling are documented.
- [ ] Old credentials are revoked after the agreed grace period.
- [ ] Logs and audit trails contain references, never secret values.

## Official references

- [AWS Secrets Manager: rotation strategies](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotation-strategy.html)
- [AWS Secrets Manager: alternating users](https://docs.aws.amazon.com/secretsmanager/latest/userguide/tutorials_rotation-alternating.html)
- [HashiCorp Vault: database secrets engine](https://developer.hashicorp.com/vault/docs/secrets/databases)
- [HashiCorp Vault: leases, renewals and revocation](https://developer.hashicorp.com/vault/docs/concepts/lease)
- [Kubernetes: Secret concepts](https://kubernetes.io/docs/concepts/configuration/secret/)
- [Kubernetes: Secret security best practices](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)

*Engineering note: provider-specific claims should be validated against your deployed versions and configuration before adopting this workflow.*
