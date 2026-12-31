# 09 · Rollback compatibility

[Decision records](../08-architecture-decisions/README.md) · [Application rollback](../02-application-rollback/README.md) · [Recovery pipeline](../04-independent-recovery-pipeline/README.md)

A Liquibase tag identifies a point in migration history. It cannot tell you whether a particular application can safely read and write today's data. Evaluate two questions independently.

1. **Application eligibility.** Can the selected image and all its workers operate on the live schema and existing data?
2. **Database eligibility.** Can the proposed inverse preserve the data and keep every active client working through the transition?

## Worked example · Renaming a merchant reference

A transaction service is moving from merchant_ref to merchant_reference. Both fields are initially nullable. The scenario assumes an inventory of writers, including jobs and queue consumers. Revision labels stand for pinned image digests.

| Release | Behavior after the step | Fallback assessment |
| --- | --- | --- |
| R100 | V1 reads and writes only merchant_ref. | Baseline. |
| R101 · Expand | Add merchant_reference. V2 writes both columns and still reads the old one. | V1 can use the old column. After restoring V1, recheck and backfill rows before attempting the switch again. |
| R102 · Switch reads | Retire old-only writers, backfill and reconcile. V3 reads the new field and writes both. | V2 is eligible while the old field remains current. V1 writes would leave the new field stale. Exclude V1 from routine fallback. |
| R103 · Stop old writes | V4 reads and writes only the new field. Keep the old column for now. | V3 can read new records and still write both fields. V2 reads stale data, even though its SQL still runs. |
| R104 · Establish a safe fallback | Deploy V5 with no old-field dependency. Confirm V4 and V5 both tolerate the column being absent. | V4 is the verified fallback. Check old jobs, reports, views and consumers before cleanup. |
| R105 · Contract | After the rollback window and retention checks, remove merchant_ref in a separate release. | V4 and V5 remain eligible if their tests pass. V3 still writes merchant_ref and must be blocked. |

**The subtle failure happens at R103.** V2 may pass its health check and still return yesterday's merchant reference. Test the value returned by an older reader after a newer writer commits a change.

## Compatibility checks in Spinnaker

```mermaid
flowchart TD
  A[Resolve target image and live schema] --> B{Evidence current?}
  B -->|No| H[Hold for review]
  B -->|Yes| C{Read and write tests pass?}
  C -->|No| H
  C -->|Yes| D[Allow application restore]
  D --> E{Database action requested?}
  E -->|No| F[Retain schema and verify]
  E -->|Yes| G[Evaluate inverse separately]
```

**Before deployment**, rehearse the candidate migration against a representative disposable database. Run the current blue image and new green image with the same database grants they will use at runtime. Check each intermediate state. Block rollout if the configured AWS fallback cannot operate safely. Never rely on a later recovery pipeline to prevent an automatic rollback.

**Before manual restore**, compare the actual image digest, database identity, ordered history, active writers and policy version with the approved evidence. Missing or stale evidence means HOLD. If another release changed the schema, assess again before authorizing a new plan.

**Before database reversal**, require the exact release-owned changeset suffix, an approved SQL preview, data-preservation tests and a compatible writer state. Reject unrelated later changes. If the inverse is unsafe, plan a forward repair or involve the DBA. See [Liquibase rollback semantics](https://docs.liquibase.com/community/reference-guide-5-0/init-update-and-rollback-commands/rollback).

## Proposed evidence artifact

Store a versioned compatibility.json beside the release manifest. The values below are illustrative. Production records use complete image digests, a canonical database identity and a versioned test report.

```json
{
  "releaseId": "R103",
  "schema": "payments/transactions",
  "historyVersion": "history-R103-01",
  "writerInventoryVersion": "writers-12",
  "testedFallbacks": [
    {"revision": "V3", "result": "ALLOW", "reason": "Reads the current field and both columns exist"},
    {"revision": "V2", "result": "BLOCK", "reason": "Reads a stale value after a V4 write"}
  ],
  "databaseDefault": "RETAIN",
  "evidence": "R103/cross-version-checks.json"
}
```

Use an explicit set of tested revisions. Version ordering alone cannot account for hotfix branches, different configurations or independent consumers.

## Rehearsal cases

| Test | Expected result |
| --- | --- |
| V1 writes a row while V2 is live. | Backfill detects the missing new value. Read switch waits for reconciliation. |
| V4 updates a row and V2 reads it. | The business assertion fails even if HTTP health is green. Block V2. |
| V3 inserts after the old column is removed. | The SQL fails. Block cleanup while V3 remains a possible fallback. |
| A later release adds an unrelated index after the target tag. | Refuse tag-based reversal across the later release. |
| A port collision prevents green startup after a nullable column is added. | Verify healthy blue and retain the compatible column. |

Further reading · [GitLab, Amazon, AWS and Stripe](../07-industry-references/README.md) · [Recovery drills](../06-failure-scenarios/README.md)
