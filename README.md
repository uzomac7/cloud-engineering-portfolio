# cloud-engineering-portfoli

Welcome to my Cloud Engineering portfolio.

This repository documents my hands-on journey building, deploying, securing, monitoring, and scaling cloud-based applications.

My projects focus on:

AWS Cloud Architecture
VPC and Network Security
EC2
Application Load Balancing
Auto Scaling
Amazon EFS
IAM and Security Groups
DNS and SSL/TLS
Datadog Monitoring
Slack Alerting
Docker
Linux
Nginx
CI/CD and DevOps
Infrastructure troubleshooting
Featured Project
LedgerMark Bank — Highly Secure & Scalable AWS Architecture

A production-style banking web application deployed on AWS using a highly available and scalable architecture.

The architecture includes:

Amazon VPC
4 subnets
2 public subnets
2 private subnets
Application Load Balancer
EC2 Auto Scaling Group
Launch Template
Amazon EFS
Security Groups
Internet Gateway
NAT Gateway
Jump/Bastion Server
Nginx
Datadog
Slack monitoring alerts
AWS DNS
SSL/TLS certificate

The Auto Scaling Group was configured with a minimum of 3 instances and a maximum of 30 instances, allowing the application to automatically respond to changes in traffic.

Monitoring

Datadog was integrated to monitor:

CPU utilization
Memory
Network activity
Server health
Processes
System metrics
Security events

Datadog was also connected to Slack so that important infrastructure alerts could be delivered directly to my monitoring channel.

DNS & SSL

The domain was transferred from Namecheap to AWS and DNS was configured through AWS. I also configured SSL/TLS so the application could be accessed securely over HTTPS.

What I Learned

This project was not just about deploying a website. I spent significant time troubleshooting networking, SSH authentication, EFS mounting, load-balancer health checks, Auto Scaling, Datadog host identification, monitoring, and server configuration.

The biggest lesson was that cloud engineering is not simply about creating resources — it is about understanding how those resources communicate, securing them correctly, monitoring them, and troubleshooting them when something doesn't work.

Technologies: AWS • Linux • Nginx • EC2 • EFS • ALB • Auto Scaling • VPC • Datadog • Slack • DNS • SSL/TLS

Project 2 — AWS Architecture Animation

Document the React/Vite project you created to visualize the AWS architecture and data flow.

Project 3 — Remote Workforce SaaS

Document your SaaS project, Docker setup, Prisma, PostgreSQL/MongoDB if applicable, testing, and containerization.

Project 4 — Datadog Monitoring

Document how you installed the Agent, configured hostnames such as WebServer-1, WebServer-2, WebServer-3, monitored the instances, and connected alerts to Slack.

https://github.com/user-attachments/assets/e60d859a-9fc7-4a36-82f8-c4a96d3ed275

cloud-engineering-portfolio/
│
├── README.md
│
├── AWS/
│   ├── highly-secure-scalable-architecture/
│   │   ├── README.md
│   │   ├── architecture-diagram.png
│   │   └── screenshots/
│   │
│   └── ledgermark-bank/
│       ├── README.md
│       └── screenshots/
│
├── Monitoring/
│   └── datadog-monitoring/
│       ├── README.md
│       └── screenshots/
│
├── DevOps/
│   └── docker-project/
│       └── README.md
│
├── React/
│   └── aws-architecture-animation/
│       ├── README.md
│       └── screenshots/
│
└── Projects/
    └── remote-workforce-saas/
        └── README.md<img width="956" height="484" alt="Screenshot 2026-08-12 154751" src="https://github.com/user-attachments/assets/d96d8778-eec6-4e9d-b840-56ededb30cc3" />
<img width="952" height="401" alt="Screenshot 2026-08-12 154730" src="https://github.com/user-attachments/assets/583cd0f0-fdab-46f7-bea4-1c19c8c023d0" />
<img width="957" height="425" alt="Screenshot 2026-08-12 154715" src="https://github.com/user-attachments/assets/ac691634-7237-4788-af4f-0d809e155864" />
<img width="956" height="440" alt="Screenshot 2026-08-12 125719" src="https://github.com/user-attachments/assets/bb6d6b9d-366a-4d90-91de-69b3ab00b546" />
<img width="867" height="428" alt="Screenshot 2026-08-11 202737" src="https://github.com/user-attachments/assets/2837cfe4-20c1-4bbf-a6dd-c270389560a4" />
<img width="950" height="434" alt="Screenshot 2026-08-11 194941" src="https://github.com/user-attachments/assets/bf06e76f-cca1-4981-bf79-864c4beece24" />
<img width="951" height="440" alt="Screenshot 2026-08-11 194920" src="https://github.com/user-attachments/assets/e50b02d2-cbd5-4ecf-a17e-7b801365305c" />
<img width="938" height="427" alt="Screenshot 2026-08-11 194842" src="https://github.com/user-attachments/assets/b45bb92c-d1ed-45fe-ad26-fa3a40779b69" />
<img width="959" height="426" alt="Screenshot 2026-08-05 223959" src="https://github.com/user-attachments/assets/d508fd45-af7c-4d9f-ac4f-d4cc793530d9" />
<img width="957" height="451" alt="Screenshot 2026-08-05 210030" src="https://github.com/user-attachments/assets/bb098e45-90d6-4560-af99-d1d67e62efd6" />
<img width="955" height="456" alt="Screenshot 2026-08-05 201757" src="https://github.com/user-attachments/assets/84b82ebc-c102-4c0f-8e2e-163a13333077" />
<img width="957" height="451" alt="Screenshot 2026-08-05 201742" src="https://github.com/user-attachments/assets/089eb596-4760-4660-8270-6cbab7f6d212" />
<img width="946" height="416" alt="Screenshot 2026-08-05 201516" src="https://github.com/user-attachments/assets/f3211f8e-5c4d-4a3c-b531-dc252b12facf" />
<img width="937" height="353" alt="Screenshot 2026-08-05 201450" src="https://github.com/user-attachments/assets/a53fc209-0d81-4253-bb13-c199283a0f6f" />
<img width="953" height="422" alt="Screenshot 2026-08-05 200821" src="https://github.com/user-attachments/assets/ff54ed29-2783-4664-a432-2c8d6249a8a2" />
<img width="959" height="449" alt="Screenshot 2026-08-05 200519" src="https://github.com/user-attachments/assets/dc536799-9642-4409-91ee-89ba821476ec" />
<img width="959" height="487" alt="Screenshot 2026-08-05 195646" src="https://github.com/user-attachments/assets/bb4743c9-9522-434b-8db3-a47990645ad9" />
<img width="947" height="352" alt="Screenshot 2026-08-03 181736" src="https://github.com/user-attachments/assets/68a4e393-5d9d-4c00-9861-eff9891060f8" />
