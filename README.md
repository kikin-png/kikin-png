## Hi there 👋

# Cloud Resume Challenge ☁️

A cloud-hosted personal resume with a live serverless visitor counter — 
built entirely on AWS.

🔗 Live Site: https://d3ljsvs46bj8wg.cloudfront.net

---

## What I Built

A fully serverless resume website hosted on AWS, featuring a real-time 
visitor counter that increments on every visit. Built and deployed while 
working 12-hour shipbuilding shifts in South Korea — developed during 
5–8AM windows before work.

---

## Architecture

Frontend → CloudFront CDN → S3 (Static Hosting)
Visitor Counter → API Gateway → Lambda (Python) → DynamoDB

---

## AWS Services Used

- **S3** — Static website hosting
- **CloudFront** — CDN distribution and HTTPS
- **API Gateway** — REST API endpoint for visitor counter
- **Lambda (Python)** — Serverless function to read/write visitor count
- **DynamoDB** — NoSQL database storing visitor count
- **GitHub Actions** — CI/CD pipeline for automatic deployment

---

## Challenges & What I Learned

- Ran into a naming conflict using `count` as a variable in DynamoDB — 
  learned it's a reserved keyword and had to use ExpressionAttributeNames 
  to work around it. Small bug, deep lesson.
- Solidified understanding of how API Gateway, Lambda, and DynamoDB 
  communicate as a chain — not just individually.
- CI/CD pipeline automated the entire deployment process, making updates 
  seamless.

---

## Certifications
- AWS Certified Cloud Practitioner (2025)
- AWS Certified Solutions Architect — Associate (In Progress)

---

*First cloud project. Not the last.*
