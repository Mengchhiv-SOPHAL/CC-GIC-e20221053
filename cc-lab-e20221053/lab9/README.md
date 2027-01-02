# Cloud Lab 9 Submission — Amazon ECS

- **Student name:** SOPHAL Mengchhiv
- **Student ID:** e20221053
- **Learner Lab user name:** user5763290=SOPHAL_MENGCHHIV
- **Build environment used:** EC2 instance
- **Date completed:** 2 January 2027

---

## 1. Image in ECR

![ECR repository with the latest image](images/01-ecr-image.png)

## 2. Target group health

![Two healthy targets](images/02-target-health.png)

## 3. ECS service

![ecs-demo-service with 2 running tasks](images/03-ecs-service.png)

## 4. Load balancer

![ecs-demo-alb details](images/04-load-balancer.png)

## 5–6. Application in two Availability Zones

![Zone us-east-1a](images/05-app-zone-a.png)

![Zone us-east-1b](images/06-app-zone-b.png)

## Application files

- [app/app.py](app/app.py)
- [app/Dockerfile](app/Dockerfile)

---

## Questions

**1. Put these in the order they happen and say what each does: `docker push`, `docker build`, `docker login`, `docker tag`.**

1. `docker login`: authenticates Docker to my private ECR registry, using a temporary password from `aws ecr get-login-password`.
2. `docker build`: reads the `Dockerfile` and creates the image locally, with Python, Flask, requests and `app.py` inside.
3. `docker tag`: gives the local image a second name, `<ECR_URI>:latest`, which tells Docker which registry and repository it belongs to. It does not copy the image.
4. `docker push`: uploads the image layers to the ECR repository, so ECS can pull them.

Login only has to happen before the push, but this is the order used in the lab.

**2. What is the difference between the ECR repository, the ECS task definition, a task and the ECS service?**

- **ECR repository** (`ecs-container-repo`): stores the Docker image. It runs nothing.
- **Task definition** (`ecs-demo-task`): the blueprint. It says which image to use, the CPU and memory, the port and the IAM roles. It also runs nothing.
- **Task**: one running copy of the task definition, with its own container and its own IP address.
- **Service** (`ecs-demo-service`): the manager. It keeps the desired number of tasks (2) running, replaces failed ones and registers them with the load balancer.

**3. `ecs-task-sg` allows port 5000 only from `alb-sg`. What would happen if you opened `http://<task-public-IP>:5000` directly in your browser? Why is this rule safer than allowing port 5000 from anywhere?**

The page would not load and the browser would time out. The task has a public IP, but my request comes from my own address and not from a resource in `alb-sg`, so the security group silently drops it.

The rule is safer because the load balancer is the only way in. Internet users and port scanners cannot reach the containers directly, where Flask's development server is listening, and they cannot bypass any control placed on the load balancer, such as HTTPS, AWS WAF or access logs. Using `alb-sg` as the source also keeps working when the load balancer's IP addresses change.

**4. Why must the target group use the target type IP addresses for Fargate tasks?**

Fargate tasks use the `awsvpc` network mode, so each task gets its own network interface and private IP address. AWS manages the servers underneath, so there is no EC2 instance in my account with an instance ID to register. The load balancer therefore sends traffic directly to each task's IP address on port 5000, and ECS registers and removes these addresses automatically.

**5. Stop one of the two tasks in the console (optional). What does the service do, and why?**

The service sees that only 1 task is running while the desired count is 2, so it starts a new task from the same task definition. The new task gets a new IP address, is registered in `ecs-target-group`, and receives traffic once it passes its health checks. The stopped task is removed from the target group, and the other task keeps serving users in the meantime. This happens because the service's job is to keep the running count equal to the desired count (self-healing).

## Problems and how I solved them (optional)

- **Cloud9 was not available.** The console said I was not authorized to perform `cloud9:DescribeEnvironmentMemberships`. I used the EC2 option from the instructions instead: an Amazon Linux 2023 instance in `us-east-1a` with `LabInstanceProfile`, and Docker installed on it.
- **I put security group rules under outbound instead of inbound.** `alb-sg` had HTTP 80 as an outbound rule. I moved the rule to inbound and set outbound back to all traffic, so that the load balancer can accept HTTP from the internet and reach the containers on port 5000. Both targets then became healthy.

## AI note (optional)

I used Claude to guide me through the lab and to draft the answers in this report. One suggestion it gave me was that my port 5000 rule was under outbound rules and had to be an inbound rule from `alb-sg`. I checked it by looking at the target group, where both targets were *Healthy* on port 5000, and by opening the load balancer address, which showed the app from both zones.

## Clean up

- [ ] ECS service and cluster deleted.
- [ ] Load balancer and target group deleted.
- [ ] Cloud9 environment (or EC2 build instance) deleted.
- [ ] ECR repository deleted.
- [ ] Security groups `ecs-task-sg` and `alb-sg` deleted.
