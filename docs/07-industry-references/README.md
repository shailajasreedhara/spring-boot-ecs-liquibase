# 07 · Industry references

[Architecture overview](../../README.md) · [Decision records](../08-architecture-decisions/README.md) · [Compatibility checks](../09-rollback-compatibility/README.md)

**What should happen when the database migration succeeds and the application fails?** Start with GitLab's rollback runbook for an operational example and the AWS blue/green guidance for the contract between old and new code.

Each source below addresses part of the problem. The combination of Spinnaker, Spring Boot, ECS and Liquibase in this repository is an independent design proposal. The references do not establish that any of these teams deploy that exact stack.

## Company practices and engineering publications

| Reference | What the authors describe | How it informs this design |
| --- | --- | --- |
| [GitLab · Rollback a deployment](https://gitlab-org.gitlab.io/release/docs/runbooks/rollback-a-deployment/) | A release runbook checks the candidate package against the last post-deployment migration and provides a manual pipeline path when ChatOps is unavailable. | Check the actual target revision before moving traffic. Keep recovery accessible after the deployment job exits. |
| [GitLab · Migration style guide](https://docs.gitlab.com/development/migration_style_guide/) | GitLab tests migration reversibility in CI and favors corrective forward migrations in production. | A successful rollback rehearsal is useful evidence. It does not authorize reversing live data. |
| [Amazon Builders’ Library · Ensuring rollback safety during deployments](https://aws.amazon.com/builders-library/ensuring-rollback-safety-during-deployments/) | Prepare readers for a new format before activating writers that produce it. Preserve the ability to read existing data. | Test old and new readers against records produced during the mixed-version period. |
| [AWS · Blue/green schema changes](https://docs.aws.amazon.com/whitepapers/latest/blue-green-deployments/best-practices-for-managing-data-synchronization-and-schema-changes.html) | A shared database can change before or after a traffic shift. Each order has its own compatibility requirement. | Before a schema-first change, prove that blue can continue to operate. Before a code-first change, test green against the old schema. |
| [Stripe · Online migrations at scale](https://stripe.com/blog/online-migrations) | A phased migration uses dual writes, backfill and a gradual transition between data stores. | Check for drift between old and new representations before retiring a column. |

## Code and operating examples

- [AWS ECS deployment action](https://github.com/aws-actions/amazon-ecs-deploy-task-definition). The ad hoc task example shows how a workflow can run a migration and wait for the task to stop. Our proposed job also checks the container exit code and the resulting schema.
- [Spinnaker · Automated rollbacks](https://spinnaker.io/docs/guides/user/kubernetes/automated-rollbacks/). The Kubernetes provider illustrates manual and conditional undo stages. For ECS, follow the [owning deployment controller](../02-application-rollback/README.md) instead of copying a Kubernetes stage.

## Worked example · Run one migration before green starts

Assume blue serves v1 and the v2 image contains a Liquibase changeset that adds a nullable column. The pipeline records the v2 image digest and a pre-release tag before submitting the migration. The service and the migration task use separate IAM roles.

| Step | What the pipeline does | When to stop |
| --- | --- | --- |
| Prepare | Verify that blue can still read and write with the new column. Save the release ID and intended task definition revision. | Compatibility is unknown or another release owns the schema lock. |
| Migrate | Call ECS RunTask once with the migration profile and dba_role. Persist the task ARN. | Launch fails or the result is uncertain. Reconcile the original attempt before retrying. |
| Validate | Wait for the migration container to exit successfully and compare actual changesets with the release manifest. | The exit code is missing, the schema differs or a changeset only partially applied. |
| Deploy | Start green with the same image digest, app_role and automatic Liquibase updates disabled. | Health or business checks fail. Verify where traffic is going before taking further action. |

If a port conflict prevents green from starting, confirm blue can still process transactions. Keep the compatible column and fix the port configuration. The [independent recovery pipeline](../04-independent-recovery-pipeline/README.md) describes the task request, duplicate handling and approval checks.

## Database recovery checks

| Official documentation | Rehearsal on a disposable database |
| --- | --- |
| [Liquibase rollback SQL preview](https://docs.liquibase.com/community/reference-guide-5-0/init-update-and-rollback-commands/rollback-sql) | Review the generated SQL, then exercise the inverse against realistic constraints and sample data. Compare the actual rows and schema with the baseline. |
| [Liquibase rollback by tag](https://docs.liquibase.com/community/reference-guide-5-0/init-update-and-rollback-commands/rollback) | Apply another service's changes after the target tag. Verify the recovery job blocks a reversal that would undo someone else's release. |

See the [recovery drills](../06-failure-scenarios/README.md) for expected outcomes and evidence to capture.
