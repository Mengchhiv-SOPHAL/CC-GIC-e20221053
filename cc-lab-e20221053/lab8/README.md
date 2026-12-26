# Cloud Lab 8 Submission — Cost Estimation

- **Student name:** SOPHAL Mengchhiv
- **Student ID:** e20221053
- **Date completed:** 26 December 2026
- **Public estimate link:** <https://calculator.aws/#/estimate?id=48ea0f60603baa7ce5ba58988f73d310efa358a9>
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
| Amazon EC2 | 32.19 | 386.31 |
| Amazon RDS for MySQL | 244.92 | 2,939.04 |
| **Total** | **328.58** | **3,942.96** |

The values come from `estimate.csv`. The 12-month rows add up to 3,942.99 USD, 0.03 USD more than the total, because AWS Pricing Calculator rounds the values.

## 5. CSV export

![CSV export](images/05-csv-export.png)

## 6. Shared link

![Share dialog](images/06-share-link.png)

---

## Questions

1. **Which service costs the most in your estimate? Give one reason from its configuration.**

   Amazon RDS for MySQL costs the most: 244.92 USD of the 328.58 USD monthly total, about 75%. One reason is the Multi-AZ deployment, which keeps a standby copy of the database in a second Availability Zone, so we pay for two sets of compute and storage.

2. **Change the RDS deployment from Multi-AZ to Single-AZ. How does the RDS cost change, and what do you lose by choosing Single-AZ?**

   The RDS cost goes from 244.92 USD to 122.46 USD per month, which is about half. With Single-AZ we lose the standby copy and automatic failover. If the instance or its Availability Zone fails, the database is unavailable until it is recovered.

3. **The EC2 workload uses Daily spike traffic (1 instance, 2 at peak). Why is this cheaper than running 2 instances all the time?**

   On-Demand instances are charged for the time they run. With Daily spike traffic, the second instance runs only for 8 hours 30 minutes a day, Monday to Friday, instead of 24 hours every day. We do not pay for it at night and on weekends, when the traffic is low.

4. **Why is it useful to estimate the cost of an architecture before deploying it?**

   It shows whether the design fits the budget before any money is spent. It also shows which service costs the most, so we can compare options, such as Multi-AZ and Single-AZ, and avoid an unexpected bill.

## AI note (optional)

I used Claude (AI) to guide me through the steps.The lab instructions ask for 50 GB inbound and 200 GB outbound, and `estimate.csv` shows the same values.
