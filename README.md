# SysAdmin Dashboard

A live infrastructure monitoring dashboard built on AWS. Displays real-time CPU, memory, disk, and swap metrics from EC2 instances via a serverless backend.

**Live demo:** http://sysadmin-dashboard-chasealy.s3-website-us-east-1.amazonaws.com

---

## Architecture

```
EC2 (Ubuntu) → CloudWatch Agent → CloudWatch Metrics
                                        ↓
                                  Lambda Function
                                        ↓
                                  API Gateway (REST)
                                        ↓
                                  S3 Static Site (Frontend)
```

**AWS services used:** EC2, CloudWatch, Lambda, API Gateway, S3, IAM

---

## Features

- Live memory, disk, and swap usage metrics
- Color-coded status indicators (normal / warning / critical)
- Auto-refreshes every 60 seconds
- Event log showing fetch history
- Serverless backend — no servers to manage

---

## How It Works

1. **CloudWatch Agent** runs on the EC2 instance and ships metrics to CloudWatch every 60 seconds
2. **Lambda** queries the CloudWatch API and returns formatted JSON
3. **API Gateway** exposes the Lambda as a public REST endpoint
4. **S3** hosts the static HTML/JS frontend which fetches from the API

---

## Project Structure

```
├── index.html           # Frontend dashboard (hosted on S3)
├── lambda_function.py   # Lambda function (CloudWatch → JSON)
└── README.md
```

---

## Setup

### 1. EC2 + CloudWatch Agent

Launch an Ubuntu EC2 instance with an IAM role attached (`CloudWatchAgentServerPolicy`).

Install and configure the CloudWatch Agent:

```bash
wget https://s3.amazonaws.com/amazoncloudwatch-agent/ubuntu/amd64/latest/amazon-cloudwatch-agent.deb
sudo dpkg -i amazon-cloudwatch-agent.deb
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-config-wizard
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
  -a fetch-config -m ec2 \
  -c file:/opt/aws/amazon-cloudwatch-agent/bin/config.json -s
```

### 2. Lambda

- Runtime: Python 3.12
- IAM role: attach `CloudWatchReadOnlyAccess`
- Deploy `lambda_function.py` and update `INSTANCE_ID` and `IMAGE_ID`

### 3. API Gateway

- Create a REST API with a `/metrics` GET method
- Integrate with Lambda (proxy integration)
- Deploy to a `prod` stage

### 4. S3 Static Hosting

- Create an S3 bucket with public access enabled
- Enable static website hosting with `index.html` as the index document
- Add a bucket policy for public read
- Upload `index.html`

---

## IAM Permissions

| Resource | Policy |
|---|---|
| EC2 instance role | `CloudWatchAgentServerPolicy` |
| Lambda execution role | `CloudWatchReadOnlyAccess` + basic Lambda execution |

---

## Author

Chase Aly — Linux Infrastructure Engineer  
RHCSA Certified | Yellowtail Tech Bootcamp  
[LinkedIn](https://linkedin.com/in/chasealy)
