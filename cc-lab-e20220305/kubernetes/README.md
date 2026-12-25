# Campus Tickets — Kubernetes and Amazon EKS

| Student | Student ID | Learner Lab user name | Date completed |
| --- | --- | --- | --- |
| Rom Tola | E20220305 | ROM_TOLA | 25 December 2026 |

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

### 5. EKS cluster

The `tickets-eks` control plane became Active in `us-east-1` on Kubernetes 1.37 with standard support.

![AWS console showing tickets-eks Active](images/05-eks-cluster.png)

### 6. Image in ECR

CloudShell cloned this repository, built the application from `app/`, and pushed the `v2` tag to the private `tickets-web` repository. ECR displayed an image size of 8.23 MB.

![ECR repository tickets-web showing the v2 image](images/06-ecr-image.png)

### 7. Nodes

The managed node group `tickets-nodes` used two on-demand `t3.medium` workers, with the minimum, desired and maximum sizes all set to two. Both nodes reported Ready.

![Two Ready nodes in the EKS Compute view](images/07-eks-nodes.png)

### 8. Application on AWS

The AWS Deployment used the ECR image URI. Applying the same Service manifest created an internet-facing Classic Load Balancer. Its DNS name matched the hostname that Kubernetes reported for the Service. The root page returned Campus Tickets v2, and ten requests to `/whoami` returned student ID `E20220305` with all three pod names represented.

- **Web address during the test** — `http://a7eacc28085aa4e29b02754ed630df4f-1779299841.us-east-1.elb.amazonaws.com:8080`
- **Tested by** — Individual lab run in the ROM_TOLA session. The endpoint was retired during cleanup.

![EC2 Classic Load Balancer details with the tested DNS name](images/08-load-balancer.png)

### 9. High availability

The first worker initially hosted all three replicas. After both workers were Ready, a rolling restart placed two pods on `ip-172-31-89-73.ec2.internal` and one on `ip-172-31-22-139.ec2.internal`. Draining the first of those nodes evicted its two pods. Their replacements became Ready alongside the surviving pod on the second node. All 45 requests sampled around the drain returned v2 and the student ID. The drained node was then uncordoned.

![CloudShell showing pod placement before and after the drain](images/09-node-drain.png)

## Files

- [NGINX template](app/default.conf.template) and [Dockerfile](app/Dockerfile)
- [Deployment](k8s/deployment.yaml) and [Service](k8s/service.yaml)

## Questions

1. **What replaced the deleted pod?** The Deployment's ReplicaSet controller watched the pods matching its selector. When the number of active pods fell below its desired count of three, it created a replacement with a new name.
2. **Why did scaling to five last only until the update?** The scale command changed the live Deployment. Applying the manifest restored its declared `spec.replicas` value of three. To keep five through subsequent updates, set `spec.replicas: 5` in the manifest.
3. **How did the readiness probe help during rollout?** Kubernetes checked each new pod's `/whoami` endpoint on port 80. The Service could route requests to that pod after the check succeeded. Ready pods from the previous version continued serving as the Deployment brought up the replacements.
4. **How does the same Service expose the app in each environment?** Docker Desktop exposed port 8080 on localhost and forwarded requests to pod port 80. On EKS, the same Service created a Classic Load Balancer. Requests to its public DNS name on port 8080 returned responses from the pods.
5. **What changes compared with ECS on Fargate?** In this EKS lab the operator chooses the worker instance type and node count and drains nodes for maintenance. Fargate manages the underlying compute for ECS tasks. Kubernetes lets the same Deployment and Service definitions run locally and on EKS, with the image reference updated for ECR.

## Clean up

- [x] AWS application deleted and load balancer removal verified.
- [x] Node group and EKS cluster deleted.
- [x] ECR repository deleted and EC2 node termination verified.
- [x] Local Deployment, Service, pods and both image tags removed. Docker Desktop reported that Kubernetes was stopped.
