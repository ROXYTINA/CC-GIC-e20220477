# Cloud Lab 9 Submission — Amazon ECS

- **Student name:** Sreng Sopheakanha
- **Student ID:** e20220477
- **Learner Lab user name:** SRENG_SOPHEAKANHA
- **Build environment used:** EC2 instance
- **Date completed:** 23/12/2026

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

**1. Put these in order and say what each does.**

1. `docker login`: signs Docker in to the private ECR registry, using a temporary password from AWS, so it is allowed to push.
2. `docker build`: creates an image from the Dockerfile and the application files.
3. `docker tag`: gives the local image a second name that contains the ECR repository URI and the tag `latest`.
4. `docker push`: uploads the tagged image to the ECR repository.

**2. What is the difference between these?**

- **ECR repository:** stores the Docker images.
- **ECS task definition:** the blueprint of a task. It lists the image, CPU, memory, ports and IAM roles.
- **Task:** a running copy of a task definition, with its container(s).
- **ECS service:** keeps the desired number of tasks running (2 in this lab), replaces failed tasks and registers them with the load balancer.

**3. What happens if you open `http://<task-public-IP>:5000` directly?**

The page does not load and the browser times out, because `ecs-task-sg` only accepts port 5000 from resources in `alb-sg`. This is safer than allowing anywhere, because users cannot bypass the load balancer and reach the containers directly, so there is less exposure to attacks.

**4. Why must the target group use IP addresses for Fargate tasks?**

With Fargate we do not manage any EC2 instances. Each task gets its own network interface and private IP address, so the load balancer has no instance to register and sends traffic to the task's IP.

**5. What does the service do if you stop one task, and why?**

The service starts a new task to replace it, because the desired count is 2 and only 1 is running. When the new task starts, it is registered in the target group and receives traffic after passing health checks. The other task keeps serving requests in the meantime.


## Clean up

- [X] ECS service and cluster deleted.
- [X] Load balancer and target group deleted.
- [X] Cloud9 environment (or EC2 build instance) deleted.
- [X] ECR repository deleted.
- [X] Security groups `ecs-task-sg` and `alb-sg` deleted.
