# Submission — Kubernetes and Amazon EKS


- **Student name:Rom Tola**
- **Student ID:e20220305**
- **Learner Lab user name:voclabs/user5671980=ROM_TOLA**
- **Date completed:25/12/2026**

---

# Part 1 — Kubernetes on my computer

## 1. Local cluster

![Docker Desktop with tickets-web, 3/3 pods](images/01-local-cluster.png)

## 2. Version 1 in the browser

![Campus Tickets v1 with my student ID](images/02-local-v1.png)

## 3. Self-healing

![The deleted pod and its replacement](images/03-self-healing.png)

## 4. Version 2 in the browser

![Campus Tickets v2 with my student ID](images/04-local-v2.png)

# Part 2 — Amazon EKS

## 5. EKS cluster

![tickets-eks, Active](images/05-eks-cluster.png)

## 6. Image in ECR

![ECR repository tickets-web with the image v2](images/06-ecr-image.png)

## 7. Nodes

![Two nodes, Ready](images/07-eks-nodes.png)

## 8. Application on AWS

- **Web address:** `http://adadcc1ece5d142c6a510924fb533e6a-985659560.us-east-1.elb.amazonaws.com:8080`
- **Tested by:** Team 3 (Peng Seyha and Rom Tola), Room 20.

![The load balancer with the DNS name of my web address](images/08-load-balancer.png)

## 9. High availability

![The pods before and after the node was drained](images/09-node-drain.png)

## Files

- [app/default.conf.template](app/default.conf.template)
- [app/Dockerfile](app/Dockerfile)
- [k8s/deployment.yaml](k8s/deployment.yaml)
- [k8s/service.yaml](k8s/service.yaml)

---

## Questions

1. You deleted a pod and a new one appeared. Which Kubernetes object made that happen, and how did it know that a pod was missing?

   The Deployment's ReplicaSet tracks pods that match its selector. Deleting a pod reduced the active count to two, so the controller created a replacement to restore the desired count of three.

2. You scaled to five pods, but after you applied version 2 there were three. Why? What should you change to keep five?

   The scale command changed the live Deployment. Applying the v2 manifest restored its declared `spec.replicas: 3`. Setting that field to five preserves the new count on later applies.

3. The site kept answering during the update to version 2. Explain the part of the `readinessProbe` in this.

   The probe checks `/whoami` on each new pod. Once the probe succeeds, the Service can send the pod traffic. During a rolling update, ready pods from the earlier version can serve requests while their replacements start.

4. `service.yaml` is the same file in both parts. What did it create on your computer, and what did it create on AWS?

   Docker Desktop exposed the Service at `localhost:8080`. On EKS, the same Service provisioned an internet-facing Classic Load Balancer. Both forwarded traffic to port 80 in the pods.

5. Compare EKS with the ECS service on Fargate from Lab 9. Name one thing you had to manage in this lab that Fargate managed for you, and one advantage of using Kubernetes.

   On EKS, we chose the EC2 worker size and count and drained a worker for maintenance. Fargate manages the underlying worker machines. Kubernetes let us reuse the same Deployment and Service locally and on AWS by changing the container image address.

## Clean up

- [ ] Application deleted with `kubectl delete -f k8s/`, and the load balancer is gone.
- [ ] Node group `tickets-nodes` deleted, then cluster `tickets-eks` deleted.
- [ ] ECR repository `tickets-web` deleted.
- [ ] No EC2 instance is running.
- [ ] Local application deleted and the Docker Desktop cluster stopped.
