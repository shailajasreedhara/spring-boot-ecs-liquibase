# 08 · Architecture decision records

[Architecture overview](../../README.md) · [Sources](../07-industry-references/README.md) · [Implementation specification](../04-independent-recovery-pipeline/README.md)

**Status for all six records — Proposed.** These decisions describe the shared-image option. Each record identifies a reason to revisit the choice.

## ADR 01 · Run migrations in their own ECS task

**Context.** Scaling green to six tasks should not start six migration attempts. A restart should never require administrator access.

**Decision.** Pin one image digest in separate service and migration task definitions. Run the migration once per release and target through a protected deployment job. Disable automatic Liquibase updates on the service. Require a known task outcome and schema validation before green starts.

**Trade-off.** Reusing the image keeps changelogs aligned with code, but privileged execution still includes the application artifact. Choose a separate migration image if DBAs require independent approval or a smaller trusted codebase. A sidecar in the service task would share the task role.

## ADR 02 · Keep the administrator secret outside the service

**Context.** A Spring profile can select behavior. It cannot enforce database permissions.

**Decision.** Give app_role the runtime secret and business DML. Give dba_role the migration secret and required schema permissions. Allow only the DBA-to-app assumption direction for an optional runtime check. Use a new STS session and connection. Keep role passing and privileged task launches outside the application.

**Trade-off.** This adds IAM policies and negative-access tests. Remove cross-role trust if a separate runtime verification task covers the check. See the [access matrix](../05-iam-security/README.md).

## ADR 03 · Make recovery independently invocable

**Context.** The deploy pipeline can stop after DDL succeeds but before AWS creates an application deployment.

**Decision.** Register the release before the first write. Use a separate Spinnaker pipeline for event-driven assessment, manual recovery and reconciliation. Read the live controller and database state before acting. Only one controller may change traffic.

**Trade-off.** This adds state, trigger authentication and operational ownership. An inline failure stage can request assessment, but cannot be the only recovery entry point. Revisit if the deployment platform provides equivalent durable resume and independent invocation.

## ADR 04 · Keep a compatible schema by default

**Context.** A container startup failure can be unrelated to the database. Reversing an additive migration may destroy data written after cutover.

**Decision.** Verify blue and retain a compatible schema. Require a reviewed production decision for any inverse or repair. Permit unattended reversal only for explicitly approved and tested non-production cases. Use a short-lived non-web runner with the digest that applied the changes. Do not expose a privileged rollback endpoint.

**Trade-off.** Unused schema may remain until a later cleanup release. Reopen the decision when retaining the change causes a correctness or availability issue. See the [database recovery choices](../03-database-recovery/README.md).

## ADR 05 · Evaluate rollback eligibility before deployment

**Context.** AWS may restore blue before Spinnaker is notified. A check performed only after a failed rollout is too late to protect an incompatible version.

**Decision.** Test the actual automatic fallback against the proposed schema, data and message formats. Reject a release that breaks that fallback. Retire old readers in a separate release before dropping fields. Recheck the live state on manual recovery.

**Trade-off.** Removing an obsolete column can require an additional deployment. Reassess when a shared schema gains another consumer. The [worked example](../09-rollback-compatibility/README.md) shows how the set of eligible revisions changes.

## ADR 06 · Reconcile uncertain writes before retrying

**Context.** AWS events, the original pipeline and an operator may all request recovery. The response from a successful RunTask call may be lost.

**Decision.** Store intent and attempt token in DynamoDB before submission. Record the task ARN and versioned S3 evidence. Serialize writers by service and canonical schema. On timeout, observe the original attempt. A stale heartbeat alone never authorizes another write.

**Trade-off.** Uncertain outcomes can delay recovery. Keep the hold until an operator or reconciler can prove the earlier task is no longer changing the database. Revisit the coordination model before adding multiple writable regions.

## Review checklist

- [ ] Service owner verifies the supported fallback revisions and business smoke tests.
- [ ] Database owner verifies writer inventory, inverse SQL and data-preservation checks.
- [ ] Platform owner verifies task permissions, controller ownership and recovery after cancellation.
- [ ] Record accepted or superseded decisions with a date and a link to the review evidence.
