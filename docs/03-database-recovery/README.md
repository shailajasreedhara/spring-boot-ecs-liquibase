# 03 · Database rollback and recovery

[Application rollback](../02-application-rollback/README.md) · [Recovery implementation](../04-independent-recovery-pipeline/README.md)

**Production default.** Preserve a compatible schema. Restoring blue after a failed health check does not authorize database changes.

## Automatic path

Start an assessment on every failed release, including a failure between migration and service deployment. Permit automatic reversal only in an explicitly enabled non-production environment with a tested, allowlisted inverse and a known reason to undo the change. Default to disabled everywhere.

Every condition below must hold before unattended execution.

- The exact target, release digest and unique pre-deployment tag match the registry.
- The ordered suffix of applied changesets matches the release manifest, including ID, author, logical path and checksum. No later or unrelated changes exist.
- The existing schema and data match the known post-migration state. Partial DDL, runAlways, runOnChange or ambiguous history require review.
- Rollback SQL matches the reviewed preview. No data, concurrent writers or downstream dependencies are at risk. All active clients tolerate every intermediate state.
- The release owns the schema lock and no rollout or recovery is in flight.

Any uncertainty stops automation. A failed or interrupted rollback requires inspection before another attempt.

## Manual path

Show the application outcome, release tag, actual changesets, preview SQL, data-loss assessment and recovery options in Spinnaker. Record who approved which action against which snapshot. Recheck the snapshot immediately before mutation.

| Choice | Use when | Required evidence |
| --- | --- | --- |
| Retain | The application works with the expanded schema. | Both schema and business tests pass. |
| Liquibase rollback | The inverse is tested and applies only to this release. | Approved SQL, current tag, safe writer state and verified target schema. |
| Forward repair | Data has accumulated or reverting would break a client. | A reviewed corrective changeset in a separate release. |
| Data repair | The schema is valid but bad rows were written. | Bounded reconciliation, backup and validated record counts. |
| DBA recovery | History is ambiguous, DDL partially committed or data was lost. | An incident plan with writer isolation, recovery point, reconciliation and cutover approval. |

Aurora point-in-time restore creates a new cluster. Validate it separately and reconcile later writes before any endpoint change. Recreating a dropped column does not restore its values.

## Spring Boot execution contract

Use the digest that **applied** the migration even if green was never installed. Run the non-web rollback profile through a standalone ECS task. The running service keeps app_role and never receives the administrator secret.

The standard Actuator Liquibase endpoint reports changesets when available. It cannot execute rollback. Do not add a privileged HTTP endpoint to the service. Record NOT_SUPPORTED if the release has no tested rollback runner. Skip database mutation and allow application-only recovery only when compatible.

1. Resolve the approved tag from immutable release metadata. Inspect history and generate a rollback-sql preview with the same changelog, schema, contexts and labels.
2. Run the custom rollback runner with automatic forward updates disabled. Revalidate the approved scope, acquire Liquibase locking through its supported API and roll back to the tag. A tag rollback can reverse every subsequent changeset.
3. Compare the resulting history to the recorded baseline, verify actual columns, indexes and constraints, and run application-level tests. Record SUCCESS only after all required checks pass.

Report database status separately as NOT_APPLICABLE, RETAINED, NOT_SUPPORTED, PENDING_APPROVAL, SUCCESS, FAILED, PARTIAL or UNKNOWN. A missing task result is UNKNOWN. A partially changed schema is PARTIAL even if the task reported failure.

[Liquibase rollback](https://docs.liquibase.com/community/reference-guide-5-0/init-update-and-rollback-commands/rollback) · [SQL preview](https://docs.liquibase.com/community/reference-guide-5-0/init-update-and-rollback-commands/rollback-sql) · [Actuator](https://docs.spring.io/spring-boot/api/rest/actuator/liquibase.html) · [Aurora restore](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-pitr.html)
