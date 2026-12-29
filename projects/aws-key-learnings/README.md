<p><a href="https://github.com/BhatnagarKashish">← Back to profile</a></p>

# AWS Key Learnings

**Learnings** · Cloud concepts for product managers

> **In one line:** Cloud choices shape a product's cost, speed and reliability, so it helps when the PM can follow the conversation.

---

## Overview

This page covers the AWS building blocks a product manager is most likely to hear about, explained without assuming an engineering background.

## The building blocks

| Need | AWS service | In plain words |
|---|---|---|
| Run an application | **EC2** | A virtual server you rent and manage |
| Run code on demand | **Lambda** | Runs only when something triggers it, with no server to manage |
| Store files | **S3** | Storage for images, documents and backups |
| Store structured data | **RDS** | A managed relational database |
| Store data at large scale | **DynamoDB** | A managed NoSQL database built for fast lookups |
| Deliver content quickly | **CloudFront** | Serves content from a location near the user |
| Control access | **IAM** | Decides who can do what |
| Use AI models | **Bedrock** | Access to foundation models through an API |

## Ideas worth knowing

- **Regions and Availability Zones:** running in more than one zone keeps a product available if one fails.
- **Scaling:** capacity can grow and shrink with demand, so plan for the peak without always paying for it.
- **Shared responsibility:** AWS secures the cloud itself, and you secure what you put in it.
- **Pay for what you use:** a design choice is also a cost choice.

## Questions a PM can ask

1. What happens to users if this service goes down?
2. How does the cost change if usage grows ten times?
3. Where is customer data stored, and who can access it?

<!-- Kashish: add your AWS learnings, notes and documents below this line -->
