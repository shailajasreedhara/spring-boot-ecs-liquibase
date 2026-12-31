# 04 · Independent recovery pipeline

**Implementation specification** · Proposed Spinnaker pipeline `recover-ecs-release` · Contract v1

[Architecture](../../README.md) · [Deployment](../01-spinnaker-deployment/README.md) · [Application](../02-application-rollback/README.md) · [Database](../03-database-recovery/README.md) · [IAM](../05-iam-security/README.md) · [Acceptance tests](../06-failure-scenarios/README.md)

## What this pipeline owns

The deployment pipeline can terminate immediately after the migration, before green starts or while AWS is rolling back. Recovery must work in all three cases without reading the failed pipeline's in-memory variables. It reconstructs the actual state, proposes the smallest safe action, obtains approval when required and verifies the outcome.

**Example.** Release R102 adds a nullable column, then green fails to bind a port. AWS restores blue. The recovery pipeline verifies blue and the column, records application RESTORED and database RETAINED, and launches zero rollback tasks. The original deployment remains failed.

## 1. Components and boundaries

```mermaid
flowchart TD
  A[AWS deployment events] --> B[EventBridge and Lambda]
  B --> C[Authenticated Spinnaker trigger]
  D[Operator or failed pipeline] --> C
  C --> E[Recovery pipeline]
  E --> F[Restricted Jenkins jobs]
  F --> G[(DynamoDB registry)]
  F --> H[(Versioned S3 evidence)]
  F --> I[Service controller]
  F --> J[Standalone ECS task]
  J --> K[(Target schema)]
```

| Component | Implementation responsibility |
| --- | --- |
| Deployment pipeline | Write the release manifest and history snapshots before each side effect. Follow the same service and schema locks as recovery. |
| Event adapter | Validate source account, region, resource and event type. Map the provider deployment ID to a registered release. Submit an assessment only. Send unresolved events to a dead-letter queue with an alarm. |
| Spinnaker | Own stage order, conditional branches, Manual Judgment, execution links and notifications. Keep a separate pipeline definition with independent permissions. |
| Jenkins jobs | Implement AWS calls through a versioned SDK adapter. Use fixed jobs and protected source. Return a small result as build properties and persist the authoritative result in DynamoDB. Use equivalent approved jobs if Jenkins is unavailable. |
| ECS migration image | Provide inspect, migration and rollback profiles. Only the isolated task resolves the database administrator secret. |
| Reconciler | A scheduled Lambda checks unfinished records, missed events and expired heartbeats every five minutes. Queue assessment or alert. Never repeat an unknown database write. |

This design assumes an authenticated path to Spinnaker Gate and configured Jenkins stages. All job names, policy values and output fields below are proposed contracts. There is no provisioned AWS environment or importable pipeline in this repository.

## 2. Entry points and request validation

- **AWS automatic recovery.** Match ECS service deployment state changes or CodeDeploy deployment state changes in EventBridge. Restrict rules to managed resources. Resolve the release through its exact provider ID. Treat a failure as a wake-up signal. Confirm the outcome through AWS APIs.
- **Deployment failure.** The deployment job writes its last known state and requests assessment. The scheduled reconciler covers a canceled execution or a lost callback, including a release without a service deployment ID.
- **Manual recovery.** An authorized operator starts the same pipeline with a release ID, scope, reason and incident reference. The operator may request a plan without executing it.

Example normalized request after authentication

```json
{
  "contractVersion": 1,
  "application": "transaction-service",
  "environment": "prod",
  "releaseId": "R102",
  "requestId": "incident-462-app-1",
  "mode": "APP_ONLY",
  "reason": "Incorrect totals after cutover",
  "changeRef": "INC-462"
}
```

| Mode | Permitted action |
| --- | --- |
| PLAN | Read evidence and return a plan. No service or database mutations. |
| ASSESS | Observe AWS recovery, validate and classify. Allow only policy-approved non-production automation. |
| APP_ONLY | Restore the registered previous revision after approval and compatibility checks. No database mutation. |
| DB_ONLY | Require stable application state, validated compatibility and a database decision. No service change. |
| COORDINATED | Require an approved ordered plan covering writers, traffic, database and service. |

Derive actor, source, environment authorization and AWS target from authenticated context and the registry. Automated triggers may request only ASSESS. Reject unknown fields and inputs containing raw SQL, arbitrary tags, role ARNs, image overrides, commands or credentials. A request cannot grant approval.

Configure a Spinnaker webhook source named `ecs-recovery`. The adapter posts a normalized request through the organization's authenticated gateway to Gate's configured webhook route. In the webhook path read the payload from the trigger. In the manual path read pipeline parameters. Normalize both in the first job. Do not expose an unauthenticated trigger that can run a privileged job.

## 3. Durable state and artifacts

Use one DynamoDB table with string partition and sort keys. Include account, region, environment and service in the service scope. Use the canonical database identity across regions, including the logical cluster, database and schema, for the schema scope.

| Partition key | Sort key | Required data |
| --- | --- | --- |
| SERVICE#scope | RELEASE#R102 | Controller, previous and candidate revisions and digests, deployment IDs, schema key, manifest version, migration status and recovery capability |
| PROVIDER#account#region#controller | DEPLOYMENT#id | Exact service and release mapping, including a linked CodeDeploy rollback ID |
| RECOVERY#scope#R102 | REQUEST#requestId | Canonical request hash and associated operation ID |
| RECOVERY#scope#R102 | OP#operationId | Attempt, phase, version, owner, heartbeat, decisions, task ARN, action token and separate app/DB results |
| RECOVERY#scope#R102 | EVENT#sequence | Append-only transition, time, actor, evidence URI, previous and next state |
| LOCK#serviceScope or LOCK#schemaScope | OWNER | Owner operation, generation, lease deadline and in-flight action reference |

Store encrypted, versioned artifacts under `<scope>/<releaseId>/<operationId>/`. Persist object version IDs and checksums. Keep release baselines independent of recovery attempts. Only the controlled release writer can change release metadata. Exclude passwords and customer rows from evidence.

| Artifact | Producer and required contents |
| --- | --- |
| release.json | Deployment job before migration. Include pinned image digest, full task definition revisions, prior task set or AppSpec, schema ID, unique tag, changelog version and tested runner capability. |
| baseline.json and applied.json | Migration job before and after update. Preserve ordered changeset identifiers, checksums, schema assertions, row-count checks and actual delta. |
| plan.json and rollback-preview.sql | Assessment job. Include observed service revision, writer state, chosen actions in order, expected postconditions, risk, expiry and hashes of all inputs. Restrict SQL access. |
| result.json | Verification job. Include provider IDs, task ARN, exit status, observed revision, schema checks, remaining risk and approval reference. |

A missing manifest, ambiguous deployment mapping or incomplete migration history blocks automated mutation. Never select the most recent release by timestamp alone.

## 4. Spinnaker stage specification

Each numbered row maps to a stage or a conditional stage group. Jenkins jobs receive only the operation ID and expected registry version after initialization. Return `operationId`, `phase`, `route`, `version` and `evidenceUri` as properties. Fetch the authoritative record before acting. A missing result routes to HOLD.

| ID | Stage and type | Required behavior and output |
| --- | --- | --- |
| 01 | recovery-init · Jenkins | Validate request, resolve release and conditionally register the operation. Return NEW, EXISTING or REJECTED. Existing operations return their status link. |
| 02 | observe-controller · Jenkins | Poll the exact AWS deployment. Wait during active rollback. Record RESTORED, UNCHANGED, NEEDS_RESTORE, FAILED or UNKNOWN. Never race AWS. |
| 03 | inspect-release · Jenkins | Check target membership, image digests, health and traffic. Fetch baseline and actual history through a registered inspect task if needed. Return compatibility and a verified changeset delta. |
| 04 | build-plan · Jenkins | Apply the ordered decision rules below. Store the plan hash and expected postconditions. PLAN ends here with PLANNED. |
| 05 | approve · Manual Judgment | Present affected service, database, revisions, SQL preview, potential data loss and proposed order. Offer approve, retain compatible schema, request DBA review or cancel. A changed action needs a new plan. |
| 06 | claim-and-recheck · Jenkins | Verify the recorded decision and approver authorization. Acquire locks atomically and recompute live state. Invalidate approval on drift. |
| 07 | restore-app · conditional Jenkins | Run only for an approved service action with compatible schema. Submit through the owning controller and wait for verified traffic. Skip if already restored. |
| 08 | recover-db · conditional Jenkins | Only for an authorized, verified inverse. Recheck writers, history and task definition. Submit exactly one recorded task attempt. Wait and collect evidence. |
| 09 | resume-app · conditional Jenkins | For a reviewed DB-first maintenance plan, restore the target revision only after schema validation. Re-enable drained workers in approved order. |
| 10 | verify-recovery · Jenkins | Verify version, routing, checksums, schema assertions, synthetic business operation and alarms. Emit independent app and DB results. |
| 11 | finalize · Jenkins and notification | Persist outcome and evidence before releasing owned locks. Publish the incident update. On cancellation or failed finalization, the reconciler inspects unfinished work. |

A stage that cannot prove its preconditions must stop its mutation branch. Do not depend on an unconditional final stage running after cancellation. Persist intent before each external call and its outcome before returning to Spinnaker.

## 5. Decisions and ordering

Evaluate in this order. A higher row takes priority.

| Observation | Result |
| --- | --- |
| Another release superseded the target, a write is unresolved or scope is ambiguous | HOLD. Reconcile the existing action or escalate. |
| AWS rollback is still running | WAIT. Re-observe. Never launch a parallel application restore. |
| Controller rollback failed, traffic is split unexpectedly or application health is unknown | HOLD. Page the application owner and DBA. Do not infer a database problem. |
| Migration partially committed or state differs from the manifest | DBA_REVIEW. Preserve evidence and block automatic reversal. |
| No changes applied | DB NOT_APPLICABLE. Perform only a requested, compatible application action. |
| Healthy blue and compatible expanded schema | RETAIN. Close after verification unless a distinct authorized database action is requested. |
| APP_ONLY and target compatible | APP_FIRST. Restore once, validate and retain schema. |
| Runner absent or inverse unsafe | NOT_SUPPORTED or DBA_REVIEW. Continue only with independently compatible service recovery. Never report a rollback success. |
| Both actions approved and blue tolerates the expanded schema | APP_FIRST. Restore blue, drain green writers, then execute the approved inverse if required. |
| Blue cannot run on current schema | HOLD for an approved maintenance window. Quiesce affected clients, repair the schema, verify it, then restore blue. |
| No matching rule | HOLD. |

Production database reversal always requires approval. Non-production auto-reversal requires every [database eligibility check](../03-database-recovery/README.md), an explicit policy opt-in and a verified need. A healthy compatible service defaults to retention. Forward fixes and point-in-time recovery use separate reviewed procedures.

## 6. Concurrency and resume protocol

1. Deduplicate exact request IDs with a conditional write. Reject reuse with a different payload. Coalesce concurrent triggers for the same release using one active-operation pointer. A later authorized DB_ONLY request after an APP_ONLY recovery gets a new operation and fresh evidence.
2. Use optimistic version checks on every transition. Record the new phase and audit event in the same DynamoDB transaction. Ignore stale callbacks.
3. Wait for approvals without holding mutation locks. Bind approval to operation, actor, environment, ordered actions, image, tag, history hash, SQL hash and expiry. Require a separate authorized approver for production writes.
4. Use TransactWriteItems to claim the service and shared schema locks together, check release version and mark the operation executing. Use a single coordinating region for a global database. All deployment and recovery writers must honor these locks.
5. Example settings are a 120-second lease and a 30-second heartbeat. Check owner and generation before every side effect and on release. Expiry triggers reconciliation, never automatic takeover. Block successors while an earlier task could still be active. Do not use DynamoDB TTL as a lock.
6. After a restart, reload the last durable phase and reconcile AWS and database state. A completed action is verified rather than repeated. A failed mutation needs a new reviewed attempt. Only the current owner may release locks after proving no task remains active.

## 7. Concrete AWS calls and task contract

**Application.** For native ECS, use ListServiceDeployments and DescribeServiceDeployments with the recorded ARN. Compare DescribeServices, running task definitions and ELB target health with the planned revision. For CodeDeploy use GetDeployment and follow rollbackInfo.rollbackDeploymentId. For a manual restore use the [controller-specific procedure](../02-application-rollback/README.md).

**Database.** The approved job resolves a protected task definition revision pinned to the migration image digest. Verify the container, task role, execution role, subnets, security groups and image against the allowlist. The example below is an SDK request template. Resolve placeholders from trusted configuration. Never accept them from the webhook.

```json
{
  "cluster": "<approved-cluster-arn>",
  "taskDefinition": "<migration-task-definition-arn-with-revision>",
  "launchType": "FARGATE",
  "count": 1,
  "clientToken": "r102-op7-db-attempt1",
  "startedBy": "r102-op7-db-attempt1",
  "networkConfiguration": {
    "awsvpcConfiguration": {
      "subnets": ["<private-subnet>"],
      "securityGroups": ["<migration-security-group>"],
      "assignPublicIp": "DISABLED"
    }
  },
  "overrides": {
    "containerOverrides": [{
      "name": "migration",
      "environment": [
        {"name": "SPRING_PROFILES_ACTIVE", "value": "rollback"},
        {"name": "SPRING_LIQUIBASE_ENABLED", "value": "false"},
        {"name": "SPRING_MAIN_WEB_APPLICATION_TYPE", "value": "none"},
        {"name": "RECOVERY_OPERATION_ID", "value": "op7"},
        {"name": "ROLLBACK_TARGET_TAG", "value": "pre-R102"}
      ]
    }]
  }
}
```

- Persist SUBMITTING, stable token and request fingerprint before RunTask. Inspect failures even on HTTP 200. Require one returned task and persist its ARN. The container independently verifies its approved operation and tag before mutation.
- On a lost response, reconcile recorded task events and ListTasks by startedBy, then DescribeTasks. A replay is allowed only for an identical request within the documented ECS idempotency window. An empty active-task list cannot prove a task never ran. Beyond that window or with conflicting evidence, hold and inspect history.
- Poll DescribeTasks with bounded backoff. Require STOPPED, the expected container, exit code zero, matching signed-off scope and verified postconditions. A zero exit code alone is insufficient. Never retry DDL automatically on timeout.
- Suggested runner exit codes are 0 for completed, 10 for unsupported, 20 for invalid scope, 30 for execution failure and 40 for failed verification. Resolve ambiguous or partial writes from live evidence. The runner must not start web endpoints or consumers.

## 8. Operational limits and reporting

Suggested starting values for a test environment

| Wait | Limit | On expiry |
| --- | --- | --- |
| Controller convergence | Poll every 15 seconds for 20 minutes | UNKNOWN and alert. Continue observation only. |
| ECS database task | Poll every 10 seconds for 15 minutes | Reconcile the ARN and history. Keep the mutation blocked. |
| Approval | 30 minutes | Expire the plan and require fresh evidence. |
| AWS read throttling | Five attempts with exponential backoff and jitter | Preserve the checkpoint and retry observation later. |
| Post-recovery health | Five consecutive healthy one-minute samples | Hold if alarms, unhealthy targets or business checks fail. |

Emit structured events keyed by operation, release and provider ID. Track recovery duration, unresolved writes, duplicate triggers, stale locks and pending approvals. Alert on UNKNOWN, PARTIAL, failed health checks and missed reconciliation. Include sanitized CloudWatch or Splunk links in the result.

```json
{
  "releaseId": "R102",
  "operationId": "op7",
  "deployment": "FAILED",
  "application": "RESTORED",
  "servingVersion": "v1",
  "database": "RETAINED",
  "rollbackTasksStarted": 0,
  "verification": "PASSED",
  "overall": "RECOVERED",
  "reason": "Blue passed business checks with the expanded schema"
}
```

Use RECOVERED only after all requested actions and checks pass. If a requested DB action is unsupported or failed, report NEEDS_REVIEW even when the application is healthy. Use PLANNED, WAITING_APPROVAL, CANCELED and HOLD for non-success paths. Preserve the failed deployment result separately.

## 9. Delivery order

1. Provision registry, versioned evidence storage, alarms and protected identities. Add release capture and test read-only PLAN against synthetic failures.
2. Enable automatic event intake and scheduled reconciliation in shadow mode. Compare decisions with operator actions.
3. Enable approved application recovery in a sandbox. Test all supported controller branches and stale deployment events.
4. Add inspect and rollback runners. Rehearse an actual upgrade, inverse and history comparison on a disposable database.
5. Run the [failure drills](../06-failure-scenarios/README.md). Enable production assessment first. Require a separate review before enabling any production write path.

## Provider references

[Spinnaker webhook triggers](https://spinnaker.io/docs/guides/user/pipeline/triggers/webhooks/) · [Pipeline stages](https://spinnaker.io/docs/reference/pipeline/stages/) · [ECS events](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs_service_deployment_events.html) · [DescribeServiceDeployments](https://docs.aws.amazon.com/AmazonECS/latest/APIReference/API_DescribeServiceDeployments.html) · [CodeDeploy rollback ID](https://docs.aws.amazon.com/codedeploy/latest/APIReference/API_RollbackInfo.html) · [RunTask](https://docs.aws.amazon.com/AmazonECS/latest/APIReference/API_RunTask.html) · [DynamoDB transactions](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_TransactWriteItems.html)
