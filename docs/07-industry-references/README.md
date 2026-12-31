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
- [Muya’s ECS task action](https://github.com/muya/amazon-ecs-run-task) and [author’s write-up](https://blog.muya.co.ke/announcing-amazon-ecs-run-task/). A practitioner describes using a one-off ECS task for migrations. The older post reflects the AWS action's capabilities at publication. See the current AWS repository above for its own task support.
- [adulbrich/eecs-capstone deployment guide](https://github.com/adulbrich/eecs-capstone/blob/main/DEPLOYMENT.md). An example of running migrations before traffic and invoking a migration independently. It uses a different application stack.
- [Spinnaker · Automated rollbacks](https://spinnaker.io/docs/guides/user/kubernetes/automated-rollbacks/). The Kubernetes provider illustrates manual and conditional undo stages. For ECS, follow the [owning deployment controller](../02-application-rollback/README.md) instead of copying a Kubernetes stage.

## Failure reports worth turning into tests

| Discussion | Test to add to a disposable environment |
| --- | --- |
| [Liquibase forum · Testing rollback safety](https://forum.liquibase.org/t/how-can-i-ensure-liquibase-rollbacks-are-truly-safe-and-testable-in-real-world-deployments/10533) | Introduce a constraint that prevents the inverse operation. Check that a partially reverted database enters review, then compare real data and schema with the baseline. |
| [Liquibase issue 1605 · Multiple changelogs](https://github.com/liquibase/liquibase/issues/1605) | Apply a second service's changes after the first service's tag. Check that the recovery job rejects a reversal spanning both releases. This closed issue is historical evidence, not a claim about current versions. |

See the [recovery drills](../06-failure-scenarios/README.md) for expected outcomes and evidence to capture.
