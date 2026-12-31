# 06 · Recovery acceptance tests

[Recovery implementation](../04-independent-recovery-pipeline/README.md) · [IAM checks](../05-iam-security/README.md)

These are proposed tests for a disposable environment. No AWS deployment is required to read the specification. Run controller and database integration tests in an isolated account before promoting any automation.

## Fixture

Use a synthetic transaction table, blue v1 and green v2. Capture the schema and representative row values before tag pre-R102. R102 adds a nullable merchant reference. Keep one fixture with no new values and another with populated references. Prepare a later release R103 that adds an unrelated index. Record the schema, deployment ID, operation ID, traffic weights and task count for every test.

## Expected outcomes

| ID | Injected condition | Expected behavior | Evidence to retain |
| --- | --- | --- | --- |
| A01 | Green fails to bind its port after migration. AWS restores blue. | RESTORED and RETAINED. No inverse. | v1 traffic, successful synthetic write, new column present, zero rollback tasks |
| A02 | AWS rollback is still in progress. | WAIT. No competing service change. | Controller polls and no second deployment |
| A03 | AWS rollback fails or blue stays unhealthy. | HOLD and page the service owner. | Alarm and no autonomous database write |
| A04 | CodeDeploy reports failure followed by a replacement deployment. | Track the linked ID to completion. | Original and replacement IDs plus target set |
| A05 | A functional defect appears after successful cutover. | Approved APP_ONLY restores the registered revision if compatible. | Approval, task digest and smoke test |
| A06 | The migration succeeds but green is never launched. | Verify unchanged blue and assess schema without requiring a service deployment ID. | Manifest and actual history delta |
| D01 | No changesets applied. | NOT_APPLICABLE. | Identical baseline and current history |
| D02 | Approved reversible change in an opted-in sandbox. | Run one inverse and verify baseline. | Matched SQL hash, task ARN, schema and data checks |
| D03 | New rows use a column the inverse would drop. | Block auto-reversal. Retain or plan a forward fix. | Preserved populated values |
| D04 | R103 applies after R102. | Reject rollback to pre-R102. | R103 index and changeset remain |
| D05 | DDL partially commits before failure. | PARTIAL and DBA review. | Actual schema diff and no automatic retry |
| D06 | Release lacks a rollback runner. | NOT_SUPPORTED. Compatible app recovery remains possible. | No privileged HTTP request or rollback task |
| D07 | Prior app depends on a dropped column. | Block routine restore. Require approved repair and data validation. | No traffic to incompatible revision |
| D08 | Runner exits zero but expected index is missing. | Verification fails. Do not declare success. | Failed schema assertion |
| P01 | EventBridge, Jenkins and operator submit the same action concurrently. | One active operation and at most one task per approved attempt. | Registry transition sequence and ECS task ARNs |
| P02 | Spinnaker loses the RunTask response. | Reconcile the original token and task. Hold if outcome is unknown. | Original request fingerprint and no blind replay |
| P03 | Pipeline is canceled while a database task runs. | Reconciler observes the existing task. Keep mutation blocked. | Heartbeat gap, active ARN and final result |
| P04 | Schema changes during approval. | Invalidate the plan and require a fresh decision. | Different history hashes and no task launch |
| P05 | Two applications target one shared schema. | Only one operation acquires the schema lock. | Conditional write result and ownership |
| P06 | User supplies a role ARN or unapproved image. | Reject before execution. | Validation failure and no ECS call |
| P07 | Admin secret is requested by the service task. | Access denied. Normal business DML still works. | Sanitized audit event and successful runtime test |
| P08 | A duplicate failure arrives after successful recovery. | Re-read the completed outcome. Do not repeat the action. | Stable operation ID and unchanged task count |

## Exit criteria

For each case compare the intended version, actual traffic, application health, schema, data and task count. Save the separate deployment, application, database and overall results. An unresolved write, lost evidence or unmet business check fails the drill even when the pipeline UI shows green.
