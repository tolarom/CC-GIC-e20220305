# Campus Tickets — Kubernetes and Amazon EKS

| Student | Student ID | Learner Lab user name | Local run |
| --- | --- | --- | --- |
| Rom Tola | E20220305 | ROM_TOLA (from the previous lab) | 25 December 2026 |

## Part 1 — Kubernetes on my computer

### 1. Local cluster

Docker Desktop's existing single-node kind cluster ran Kubernetes v1.36.1. All three replicas of `tickets-web` became ready on `desktop-control-plane`.

![Docker Desktop showing the deployment with 3/3 pods](images/01-local-cluster.png)

### 2. Version 1 in the browser

The Service exposed NGINX on port 8080. Requests to `/whoami` returned the version, student ID, pod, node and team code. Different pod names appeared across requests.

![Campus Tickets v1 at localhost:8080](images/02-local-v1.png)

### 3. Self-healing and scaling

After I deleted `tickets-web-8d4846887-2tvj8`, the replacement pod `tickets-web-8d4846887-ckbx5` became ready alongside the two surviving pods. Scaling the Deployment to five produced five ready pods.

![Git Bash showing the pod names before and after deletion](images/03-self-healing.png)

### 4. Version 2 in the browser

Applying the v2 manifest returned the Deployment to three replicas. All 30 HTTP requests sampled around the rolling update succeeded. The responses included both versions during the transition. After rollback, the endpoint returned v1. Reapplying the manifest restored v2, which I verified at the same endpoint.

![Campus Tickets v2 at localhost:8080](images/04-local-v2.png)

## Part 2 — Amazon EKS

| Task | Evidence required | Status |
| --- | --- | --- |
| 5. EKS cluster | Active `tickets-eks` cluster | Pending |
| 6. ECR image | `tickets-web:v2` in ECR | Pending |
| 7. Nodes | Two Ready nodes in `tickets-nodes` | Pending |
| 8. Application on AWS | Load balancer DNS, tested URL and tester | Pending |
| 9. High availability | Pod placement before and after draining a node | Pending |

## Files

- [NGINX template](app/default.conf.template) and [Dockerfile](app/Dockerfile)
- [Deployment](k8s/deployment.yaml) and [Service](k8s/service.yaml)

## Questions

1. **What replaced the deleted pod?** The Deployment's ReplicaSet controller watched the pods matching its selector. When the number of active pods fell below its desired count of three, it created a replacement with a new name.
2. **Why did scaling to five last only until the update?** The scale command changed the live Deployment. Applying the manifest restored its declared `spec.replicas` value of three. To keep five through subsequent updates, set `spec.replicas: 5` in the manifest.
3. **How did the readiness probe help during rollout?** Kubernetes checked each new pod's `/whoami` endpoint on port 80. The Service could route requests to that pod after the check succeeded. Ready pods from the previous version continued serving as the Deployment brought up the replacements.
4. **How does the same Service expose the app in each environment?** Docker Desktop exposed port 8080 on localhost and forwarded requests to pod port 80. On EKS, the expected result is an AWS load balancer with a DNS name serving the same port. The AWS endpoint still needs live verification.
5. **What changes compared with ECS on Fargate?** In this EKS lab the operator chooses the worker instance type and node count and drains nodes for maintenance. Fargate manages the underlying compute for ECS tasks. Kubernetes lets the same Deployment and Service definitions run locally and on EKS, with the image reference updated for ECR.

## Clean up

- [ ] AWS application deleted and load balancer removal verified.
- [ ] Node group and EKS cluster deleted.
- [ ] ECR repository deleted and EC2 node termination verified.
- [x] Local Deployment, Service, pods and both image tags removed. Docker Desktop reported that Kubernetes was stopped.
