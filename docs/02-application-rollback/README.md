# 02 · Application rollback

[Deployment](../01-spinnaker-deployment/README.md) · [Database choices](../03-database-recovery/README.md) · [Recovery implementation](../04-independent-recovery-pipeline/README.md)

Record the deployment controller before rollout. Exactly one controller owns service changes and traffic routing. Restoring the service and reversing a migration are separate decisions.

## Automatic path

A container fails its health checks during rollout. AWS may already be restoring the previous revision when Spinnaker receives the failure. Do not submit another rollback.

```mermaid
flowchart TD
  A[Deployment failure] --> B{Controller state}
  B -->|Restoring| C[Wait and recheck]
  C --> B
  B -->|Restored| D[Verify revision and traffic]
  B -->|Failed or unknown| E[Hold and page operator]
  D --> F{Smoke tests pass?}
  F -->|Yes| G[Assess database]
  F -->|No| E
```

| Controller | Check | Completion evidence |
| --- | --- | --- |
| ECS native | Resolve the exact deployment ARN with ListServiceDeployments and read DescribeServiceDeployments. Wait on ROLLBACK_REQUESTED or ROLLBACK_IN_PROGRESS. | ROLLBACK_SUCCESSFUL plus actual service revision, target health and routing. ROLLBACK_FAILED requires intervention. |
| CodeDeploy blue/green | Call GetDeployment on the original ID. Follow rollbackInfo.rollbackDeploymentId and poll that deployment. | Replacement deployment Succeeded and the expected task set actually receives traffic. The failed original ID alone proves nothing about recovery. |
| Spinnaker-managed blue/green | Inspect the owning pipeline, both services and listener rules. | The intended blue targets are healthy and serving traffic. Never start a competing ECS deployment while routing is changing. |

If green never started, record UNCHANGED after checking blue. If AWS restored an unexpected older version, pause and assess its schema compatibility. A timeout means UNKNOWN.

## Manual path

Use this path when a release passes infrastructure checks but produces wrong business results.

1. Submit the deployed release ID, incident reference and requested prior revision. Resolve the revision from approved release history. Reject stale requests and concurrent deployments.
2. Check backward compatibility with the live schema and message formats. If uncertain, pause for a coordinated recovery plan covering all writers.
3. Show the current and proposed image digests, schema state, alarm status and effect on traffic. Obtain approval for the service action.
4. Use the owning controller. For native ECS, deploy the previous pinned task definition through the approved service deployment job. For CodeDeploy, redeploy the prior AppSpec revision. For Spinnaker-managed traffic, verify blue capacity, restore routing and drain green. Never point traffic at a scaled-down service.
5. Verify the target revision, listener weights, healthy count, synthetic read/write and consumer lag. Record the observed version and action ID. Reassess the database independently.

If the old version needs a schema repair first, drain affected writers and require a DBA-approved maintenance plan. After repair, recheck compatibility before restoring traffic. Do not use a failed database step as authorization to continue.

[ECS deployment states](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-deployment.html) · [CodeDeploy rollback](https://docs.aws.amazon.com/codedeploy/latest/userguide/deployments-rollback-and-redeploy.html)
