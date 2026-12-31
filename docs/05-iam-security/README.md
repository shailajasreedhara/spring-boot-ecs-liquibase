# 05 · IAM and database access

[Architecture](../../README.md) · [Pipeline specification](../04-independent-recovery-pipeline/README.md)

The running service must be unable to obtain a database admin credential even if someone changes its Spring profile. Enforce that boundary with separate ECS tasks, IAM policies and database grants.

## Permission matrix

| Principal | Allowed | Explicit exclusions |
| --- | --- | --- |
| app_role | Retrieve only the runtime secret and decrypt it with its permitted key. Use required business DML. | No admin secret, assumption of dba_role, schema ownership, metadata writes, privileged job invocation or role passing. |
| dba_role | Retrieve only the migration secret directly. Manage the target schema and Liquibase tables. Read the specific approved operation and evidence. | No database master account, unrestricted role passing, deployment edits or approval writes. |
| Task execution role | Pull the approved image and send logs. | No database secret retrieval in this runtime SDK design. |
| Trigger adapter | Resolve release mappings and submit authenticated ASSESS requests. | No ECS mutation, SQL, approval or database credentials. |
| Protected recovery job | Read deployment state, write scoped registry records and invoke approved task revisions. Pass only designated task and execution roles to ecs-tasks.amazonaws.com. | No direct database passwords. No role or arbitrary command input from callers. |
| Approver | Review evidence and authorize a specific plan through an authenticated workflow. | No self-approval of production mutations or modification of the approved artifact. |

## One-way assumption

The trust policy for app_role allows its ECS workload and the specified dba_role principal. The identity policy on dba_role allows sts:AssumeRole on that exact app_role. The reverse direction is denied. Restrict ECS trust by source account and supported source ARN conditions.

Liquibase connects with the migration identity. For an optional post-migration runtime check, obtain an app_role STS session, create a separate Secrets Manager client with those credentials, retrieve the runtime secret and open a new connection. Do not reuse the admin connection pool. Close both pools on exit. Assuming app_role does not erase the original task credentials. Prefer a separate app_role verification task when stronger isolation is needed.

## Privileged execution controls

- Use different secret ARNs and scoped KMS grants. Review identity, resource and key policies together. Never place passwords in a task override, pipeline parameter, artifact or log.
- Use separate database users. Restrict DML to business tables and required sequence access. Inspect inherited grants, default privileges, public schema permissions and ownership.
- Never place a privileged init container or sidecar in the application task. Containers in a task share its workload role.
- Treat permission to launch the migration task as privileged. Restrict task registration, ECS Exec, job edits, build inputs and image publication. A controlled launcher constructs the request from an allowlist. IAM role passing alone cannot validate arbitrary container overrides.
- Keep the recovery runner in private subnets. Limit database ingress to approved security groups. Keep SQL previews encrypted and access logged.
- The inspect profile uses a read-only database transaction. With two workload roles it still runs under dba_role and is privileged. If independent database-enforced read-only inspection is required, design a separate inspection credential.

## Verification

Run denied-access tests under the actual task credentials against disposable resources. Confirm application DML succeeds, admin retrieval and role escalation fail, migration DDL succeeds only in the target schema and a forged operation cannot launch a task. Retain sanitized CloudTrail event IDs and database audit evidence.

[AWS task IAM roles](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-iam-roles.html) · [PassRole](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html) · [Secrets Manager policies](https://docs.aws.amazon.com/secretsmanager/latest/userguide/auth-and-access_iam-policies.html)
