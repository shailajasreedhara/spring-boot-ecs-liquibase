# Spring Boot and Liquibase on Amazon ECS

**Architecture proposal · Open for discussion**

How can a release change the database schema without giving the running service administrator access? Consider a blue/green deployment that starts six new tasks while the old version is still serving requests. Only one migration job should run for the release. Restarts, scaling events and traffic shifts should never trigger schema changes.

This repository documents three designs. It contains no application code, infrastructure or credentials.

## Deployment and recovery guides

Start with the **[independent recovery pipeline specification](docs/04-independent-recovery-pipeline/README.md)** for the stage contract, AWS calls and restart behavior. The guides below expand option 1. They describe a proposed implementation.

1. [Spinnaker deployment and migration selection](docs/01-spinnaker-deployment/README.md)
2. [Automatic and manual application rollback](docs/02-application-rollback/README.md)
3. [Database rollback, forward repair and data recovery](docs/03-database-recovery/README.md)
4. [Independent recovery pipeline implementation specification](docs/04-independent-recovery-pipeline/README.md)
5. [IAM roles and database permissions](docs/05-iam-security/README.md)
6. [Recovery scenarios and acceptance tests](docs/06-failure-scenarios/README.md)
7. [Industry references and an ECS migration example](docs/07-industry-references/README.md)
8. [Architecture decision records](docs/08-architecture-decisions/README.md)
9. [Rollback compatibility across releases](docs/09-rollback-compatibility/README.md)

## Options

| Design | Where Liquibase runs | Main advantage | Main trade-off |
| --- | --- | --- | --- |
| **1. Shared image, separate ECS tasks** | A standalone Fargate task runs the same image as the service with a migration entry point. | One versioned artifact keeps the changelog and service aligned. | The migration task runs code from the application image with elevated access. Keep its startup path small and review it separately. |
| **2. Dedicated migration image** | A standalone Fargate task runs a Liquibase image containing only the changelog and required drivers. | The database team can independently approve the migration image and limit what runs with admin access. | Two image digests must be paired and tested for every release. |
| **3. Dedicated CodeBuild stage** | A restricted CodeBuild project runs Liquibase inside the database VPC before ECS deployment. | The migration can follow an existing database approval process outside ECS. | The build environment needs database connectivity and privileged access. Restrict who can change its buildspec, source and overrides. |

**Recommendation.** Start with option 1 when one team owns both the Spring Boot service and its schema. Prefer option 2 if the DBA team requires independent artifact approval. Option 3 fits an organization that already operates a controlled database deployment project.

## Option 1 · Release sequence

Use one immutable image digest, one Spring Boot JAR and two ECS task definitions. The migration entry point starts a non-web context with just the components needed by Liquibase. The application entry point starts the HTTP service with `spring.liquibase.enabled=false`.

```mermaid
flowchart TD
    P[Release pipeline] --> M[Run standalone migration task]
    M --> D[Use dba_role to read admin secret]
    D --> L[Apply pending changesets and exit]
    L --> G{Task succeeded?}
    G -->|No or unknown| H[Hold deployment and investigate]
    G -->|Yes| S[Deploy green ECS service]
    S --> R[Use app_role to read runtime secret]
    R --> T{Readiness and smoke tests pass?}
    T -->|Yes| C[Shift traffic to green]
    T -->|No| B[Keep traffic on blue]
```

1. Serialize releases for the target database and schema. Record the release ID, image digest and task definition revisions.
2. Call ECS `RunTask` with count 1 and a stable client token for retries of the same submission. Check launch failures and retain the returned task ARN.
3. Wait for the task to stop. Require a successful launch, normal completion and exit code 0 from the migration container. A timeout, missing exit code or failed migration blocks the rollout. Reconcile the original task before retrying.
4. Start the green service only after the migration succeeds. Check readiness and exercise a read/write operation with synthetic data before shifting traffic.
5. Retain deployment metadata and sanitized logs. Never log secret values or connection strings containing passwords.

**What runs once?** The pipeline requests one job per release per target. Delivery retries can occur. Liquibase uses `DATABASECHANGELOG` to track applied changesets and `DATABASECHANGELOGLOCK` to coordinate concurrent updates. Avoid `runAlways` and `runOnChange` for changes intended to run once.

## Credential boundary

Use two workload IAM roles and two database users. Each workload reads its own secret at runtime with the AWS SDK using the task credentials. IAM controls secret retrieval. Database grants control SQL access.

| Workload | IAM role | Allowed secret | Database permissions |
| --- | --- | --- | --- |
| Migration job | `dba_role` | Migration administrator only | Schema changes, required data migrations and Liquibase metadata maintenance within the target schema |
| Running service | `app_role` | Application read/write user only | Required SELECT, INSERT, UPDATE and DELETE on business tables, plus required sequence access |

- **One-way trust.** Allow `dba_role` to call `sts:AssumeRole` on the exact `app_role` ARN. The trust policy for `app_role` accepts that principal and the ECS tasks service. The trust policy for `dba_role` excludes `app_role`. In option 3 the privileged workload principal is the dedicated CodeBuild service instead of ECS.
- **When to assume the role.** Liquibase runs under `dba_role`. If a post-migration check needs runtime access, use a separate STS session for `app_role` and a new database connection. The ECS service receives `app_role` directly. Switching roles does not revoke a password already fetched or downgrade an open admin connection.
- **Secret isolation.** Scope `secretsmanager:GetSecretValue` to exact secret ARNs. Explicitly deny the application access to the admin secret and assumption of `dba_role`. Scope customer-managed KMS key permissions accordingly. Keep admin values out of service task definitions, shared volumes, images and environment files.
- **Database isolation.** The application user must not own the schema or tables, inherit the migration role, create objects, change grants or modify Liquibase metadata. Give the migration user only the administrative privileges required for the target schema. Avoid the database master account.
- **Deployment permissions.** Reserve privileged task launches and `iam:PassRole` for the approved deployment path. Prevent the service from launching privileged tasks, changing task definitions, overriding migration commands or modifying privileged build jobs. Pin approved images and restrict access to ECS Exec.
- **Task role versus execution role.** The two roles above are workload roles. ECS may also need an execution role for image pulls and log delivery. Keep database secret access off that role in this SDK-based design. Never place the migration container alongside the service in the same ECS task because the task role is shared.

## Failure and recovery

| Scenario | Response |
| --- | --- |
| Migration fails midway | Leave blue serving. Inspect database state, changeset history and locks. Some DDL can commit partially. Review a repair before retrying. |
| Pipeline loses contact with ECS | Look up the recorded task ARN. Do not start a second migration while the first may still be running. |
| Migration succeeds but green fails | Keep blue active. Preserve compatible schema additions and fix the application. An ECS rollback does not undo database changes. |
| A lock appears stale | Confirm no migration is active and inspect the database before an authorized operator releases the lock. |

**Example change.** To rename a column, first add the new nullable column. Deploy code that writes both columns and reads the new value with a fallback. Backfill and reconcile after all old writers are gone. Remove the old column in a later release once the rollback window closes.

## Verification plan

- [ ] From a service task, verify that reading the runtime secret and performing approved business writes succeed.
- [ ] Verify that the same task cannot read the admin secret, assume `dba_role`, launch a privileged task or alter a table.
- [ ] Verify the migration task can apply a new changeset and its optional assumed-role session cannot retrieve the admin secret.
- [ ] Run the same release twice and confirm that an ordinary changeset is recorded once. Scale the service and confirm no migration runs.
- [ ] Exercise a failed changeset, a pipeline timeout and a failed green readiness check. Confirm the previous service remains available.

## Questions for design review

1. Does the DBA team require independent approval of the migration artifact?
2. Is the optional assumed-role smoke test needed, or can green service checks cover it and let us remove cross-role trust?
3. How long must each schema change remain compatible with blue for rollback?

## References

- [ECS task roles](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-iam-roles.html) and [execution roles](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_execution_IAM_role.html)
- [ECS RunTask](https://docs.aws.amazon.com/AmazonECS/latest/APIReference/API_RunTask.html) and [CodeBuild service roles](https://docs.aws.amazon.com/codebuild/latest/userguide/setting-up-service-role.html)
- [IAM role assumption](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-api.html), [PassRole](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html) and [Secrets Manager access policies](https://docs.aws.amazon.com/secretsmanager/latest/userguide/auth-and-access_iam-policies.html)
- [Spring Boot database initialization](https://docs.spring.io/spring-boot/how-to/data-initialization.html) and [Liquibase changeset history](https://docs.liquibase.com/community/user-guide-5-0/what-is-the-databasechangelog-table)
