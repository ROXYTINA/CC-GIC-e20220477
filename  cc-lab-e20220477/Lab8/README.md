# Cloud Lab 8 Submission — Cost Estimation

- **Student name:** Sreng Sopheakanha
- **Student ID:** e20220477
- **Date completed:** 22/12/2026
- **Public estimate link:** https://calculator.aws/#/estimate?id=0c075a5d044a8cccdcaaf252806cd03c80ffe4c9
- **CSV export:** [estimate.csv](estimate.csv)

---

## 1. Services added

![My Estimate with three services](images/01-services-added.png)

## 2. Load balancer configuration

![Elastic Load Balancing configuration](images/02-load-balancer.png)

## 3. EC2 configuration

![EC2 configuration](images/03-ec2.png)

## 4. Cost summary

![Estimate summary](images/04-summary.png)

| Service | Monthly cost (USD) | 12-month cost (USD) |
|---|---:|---:|
| Elastic Load Balancing | 51.47 | 617.64 |
| Amazon EC2 | 32.19 | 386.28 |
| Amazon RDS for MySQL | 285.07 | 3,420.84 |
| **Total** | **368.73** | **4,424.76** |


## 5. CSV export

![CSV export](images/05-csv-export.png)

## 6. Shared link

![Share dialog](images/06-share-link.png)

---

## Questions

1. Which service costs the most in your estimate? Give one reason from its configuration.

Amazon RDS for MySQL costs the most: 285.07 USD per month, about 77% of the 368.73 USD total. One reason is the Multi-AZ deployment, which runs a standby database in a second Availability Zone, so we pay for two copies of the instance and storage.

2. Change the RDS deployment from **Multi-AZ** to **Single-AZ** (do not save it in your shared estimate). How does the RDS cost change, and what do you lose by choosing Single-AZ?

The RDS cost drops from 285.07 USD to ______ USD per month, roughly half. With Single-AZ we lose the standby database and automatic failover. If the instance or its Availability Zone fails, the database is unavailable until it is recovered, so availability is lower.

3. The EC2 workload uses **Daily spike traffic** (1 instance, 2 at peak). Why is this cheaper than running 2 instances all the time?

The second instance is only paid for during the peak period on Monday to Friday. The rest of the time only 1 instance runs. With On-Demand pricing we pay for the time instances run, so fewer instance hours means a lower cost.

4. Why is it useful to estimate the cost of an architecture **before** deploying it?

It shows the expected monthly and yearly cost before any money is spent. We can compare options, such as Single-AZ and Multi-AZ or different instance types, find the most expensive parts, plan a budget and avoid unexpected bills.
