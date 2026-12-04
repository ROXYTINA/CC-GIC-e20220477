# Midterm Practical Exam — Variant 8 (One Load Balancer, Two Services: Path-Based Routing)

- **Student name:** Sreng Sopheakanha
- **Student ID:** e20220477
- **Learner Lab user name:** SRENG_SOPHEAKANHA
- **Date completed:** 04/12/2026

## 1. Custom VPC & Routing
![route-vpc subnets and public route table](images/01-route-vpc-subnets.png)

## 2. Security Group Chaining
![svc-sg allows HTTP from edge-sg only](images/02-svc-sg-inbound.png)

## 3. Target Groups & Health Checks
![site-tg targets and api-tg health check](images/03-site-api-targets.png)

## 4. Listener Rules
![route-alb listener rules](images/04-listener-rules.png)

## 5. Routing Tests
![Site page through the ALB](images/05-browser-site-root.png)
![API JSON through the ALB](images/06-browser-api-json.png)
![Fixed 403 response for /admin](images/07-browser-admin-403.png)

## 6. No Direct Access
![Direct public IP times out](images/08-direct-ip-blocked.png)

## 7. README Question
**Why `/api/health` and not `/` for api-tg (1–3 sentences):**

####  Answer: The API service doesn't have anything to show at / — it only serves things like /api/status.json and /api/health, so checking / would just fail even when the server is actually working fine. /api/health is a dedicated endpoint built just to say "I'm alive and working," which gives the load balancer a clean, reliable way to check if the api server is healthy without depending on real data existing at that path.
## Clean-Up Confirmation
- [X] `route-alb`, `site-tg`, `api-tg`, `site-a`, `site-b`, `api-1`, `svc-sg`, `edge-sg`, `route-igw`, and `route-vpc` deleted.