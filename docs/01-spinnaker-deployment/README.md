# 01 · Spinnaker deployment with optional Liquibase execution

[Architecture](../../README.md) · [Recovery implementation](../04-independent-recovery-pipeline/README.md)

Blue serves v1. Green will run v2. The pipeline decides whether to migrate **before** starting green. Blue must remain able to read and write through every intermediate schema state because AWS can restore it without waiting for Spinnaker.

## One image, two ECS task definitions

Build one Spring Boot JAR. Pin both task definition revisions to the same ECR digest for v2. Retain the v1 service revision and both images through the recovery window.

| Execution | Task definition | Profile | SPRING_LIQUIBASE_ENABLED | Task role |
| --- | --- | --- | --- | --- |
| HTTP service | service:25 | app | false | app_role |
| Apply pending changes | migration:12 | migration | true | dba_role |
| Inspect history and preview SQL | migration:12 | inspect | false | dba_role |
| Run an approved inverse | migration:12 | rollback | false | dba_role |

The profile names and runners are proposed application code. Set the safe default in application configuration and explicitly override it only for the forward job.

```yaml
spring:
  liquibase:
    enabled: false
---
spring:
  config:
    activate:
      on-profile: migration
  main:
    web-application-type: none
  liquibase:
    enabled: true
    change-log: classpath:db/changelog/master.yaml
```

Set SPRING_MAIN_WEB_APPLICATION_TYPE=none for all standalone tasks. Select a minimal configuration before starting Spring. Exclude HTTP controllers, schedulers, consumers, ORM schema generation and business startup listeners. Reject mixed profiles. The inspect runner uses a read-only connection. The rollback runner calls Liquibase explicitly with automatic update disabled. Fail startup if the selected runner is absent.

## Deployment stages

| Stage | Action | Gate |
| --- | --- | --- |
| Register | Record service, database, schema, release ID, controller, previous revision, planned task revisions and digests. | Reject a conflicting release or unresolved recovery. |
| Choose | Manual Judgment offers Run, Skip or Cancel. | Skip still requires schema validation. |
| Prepare | Acquire the shared schema lock. Capture ordered history and a unique, verified pre-release tag before any update. Store the baseline in versioned S3. | If the database cannot be tagged, require a reviewed bootstrap plan. Never invent a baseline. |
| Update | Launch one standalone migration task. Record its ARN and wait for completion. | A failure, missing exit status or ambiguous launch blocks green. |
| Compare | Store the actual changesets and resulting schema checks. Release the schema lock after a known result. | Verify both v1 and v2 against the resulting schema, including the skip path. Hold on partial changes. |
| Deploy | Start green and persist the AWS deployment identifier immediately. | Test the new target before production traffic. |
| Shift and observe | Confirm listener weights, health, business checks and alarms during the bake period. | Record the winning version or dispatch recovery. |

A protected deployment job should tag the database before Spring creates its automatic Liquibase bean. An ApplicationRunner in that same forward context would run too late. The release record must exist even if no ECS service deployment is ever created.

## Example

Version 2 adds a nullable merchant reference. Version 1 ignores it. If green fails to bind its HTTP port, leave blue in service and preserve the column. Removing it could discard values written by a new worker. Delay destructive cleanup until the rollback window closes and all old consumers are retired.

[Spring Boot properties](https://docs.spring.io/spring-boot/appendix/application-properties/index.html) · [ECS RunTask](https://docs.aws.amazon.com/AmazonECS/latest/APIReference/API_RunTask.html) · [Spinnaker stages](https://spinnaker.io/docs/reference/pipeline/stages/)
