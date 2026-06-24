# AskDUA

A production RAG chatbot built for the Massachusetts Department of Unemployment Assistance, enabling 500+ staff to retrieve policy and procedural guidance through natural language queries with source citations.

Built as part of the inaugural [AI for the Commonwealth (AI4CW)](https://ds.cs.umass.edu/programs/ai-for-the-commonwealth) cohort — a partnership between UMass Amherst and the Executive Office of Technology Services and Security (EOTSS).

**Authors:** [Dhriti Madireddy](https://linkedin.com/in/mdhritireddy) and Tanush Savadi

---

## What It Does

DUA staff regularly need to navigate complex policy documents, procedural guides, and training materials to handle cases, answer claimant questions, and ensure compliance. Before AskDUA, this meant manually searching through SharePoint folders or waiting for a supervisor — slow, inconsistent, and especially hard for staff hired during rapid COVID-era expansion with limited training.

AskDUA lets staff ask questions in plain English and get answers with direct citations to source documents. No more folder hunting. No more waiting.

---

## Architecture

```
                        ┌─────────────────────┐
                        │   React + TypeScript │  (CloudFront)
                        │      Frontend        │
                        └────────┬────────────┘
                                 │ HTTPS
                        ┌────────▼────────────┐
                        │    API Gateway       │
                        │    + WAF             │
                        └────────┬────────────┘
                                 │
                        ┌────────▼────────────┐
                        │   Lambda (Node.js)   │
                        │   Backend            │
                        └──┬──────────┬───────┘
                           │          │
              ┌────────────▼──┐  ┌────▼──────────────┐
              │  DynamoDB     │  │  Amazon Bedrock    │
              │  (chat history│  │  (Claude Sonnet)   │
              │   + sessions) │  │  + Knowledge Base  │
              └───────────────┘  │  (OpenSearch)      │
                                 └────────────────────┘
                                          │
                              ┌───────────▼──────────┐
                              │  S3 (documents)       │
                              │  + weekly sync from   │
                              │  SharePoint & mass.gov│
                              └──────────────────────┘

Auth: AWS Cognito (role-based: DUA_Admin, DUA_Manager, DUA_Staff)
Monitoring: CloudWatch dashboards + alerting
```

Data is pulled from two sources on a weekly automated sync: DUA's internal SharePoint site (policy memos, handbooks, procedural guides) and public mass.gov webpages. Both feed into a centralized Bedrock knowledge base with vector search.

---

## Key Design Decisions

**Serverless over containerized.** Lambda + App Runner keeps the operational overhead low for a team without dedicated DevOps. DUA doesn't need to manage servers — the stack scales automatically and costs roughly $17/user/month at 25 MAU.

**Role-based access control from the start.** State government has real access requirements. Cognito user pools with three roles (Admin, Manager, Staff) were built in at the beginning rather than bolted on later.

**Two data sources, not one.** Early testing showed that pulling only from SharePoint missed important regulatory context that lives on mass.gov. Combining both sources significantly improved response accuracy.

**Guardrails adjusted based on real user feedback.** The initial system was too conservative — staff would ask legitimate policy questions and get deflected. We loosened the guardrails based on feedback from the pilot, which was one of the biggest drivers of the satisfaction score improving to 80%.

**Citations are non-negotiable.** Every response surfaces the source document with a direct link. For a state agency handling claims and compliance decisions, staff need to be able to verify what the chatbot says. This also helped build trust during the pilot.

---

## Results

Piloted across four DUA departments: UI Performs, UI Policy and Performance, Program Integrity, and Hearings.

| Metric               | Result                          |
| -------------------- | ------------------------------- |
| Staff served         | 500+                            |
| Pilot sessions       | 191 across 13 users             |
| User satisfaction    | 80% thumbs-up (4.3 / 5 average) |
| Qualitative feedback | 42 detailed comments            |
| Estimated cost       | ~$17 / user / month at 25 MAU   |

The 80% satisfaction threshold was our target benchmark going in. Hitting it during the pilot validated the core premise — staff found the system genuinely useful for daily work.

---

## Tech Stack

| Layer         | Service                                               |
| ------------- | ----------------------------------------------------- |
| Frontend      | React, TypeScript, CloudFront                         |
| API           | API Gateway, WAF                                      |
| Backend       | Lambda (Node.js, ARM64)                               |
| AI            | Amazon Bedrock (Claude Sonnet), OpenSearch Serverless |
| Data          | S3, SharePoint sync, mass.gov web crawler             |
| Auth          | Amazon Cognito (OIDC + MassGov-Login)                 |
| Storage       | DynamoDB (chat history, sessions)                     |
| Monitoring    | CloudWatch (dashboards, alerting, KPI tracking)       |
| Infra-as-code | AWS CDK (CloudFormation)                              |

---

## What We'd Do Differently

A few things we learned that would have saved time:

- **Map the org earlier.** We spent time on user needs without fully understanding DUA's technical decision-making hierarchy. That caused delays getting approvals and system access. Knowing who handles technical sign-off from day one matters.
- **Build frontend and backend in parallel.** We front-loaded backend development and treated the UI as a later problem. That created integration friction. They should have moved together.
- **Engage IT earlier.** Earlier conversations with DUA's IT department would have surfaced security requirements and integration constraints before they became blockers.

---

## Related

- [AI for the Commonwealth Program](https://ds.cs.umass.edu/programs/ai-for-the-commonwealth)
- [EOTSS AI Center of Excellence](https://www.mass.gov/artificial-intelligence-at-the-commonwealth)
- [DUA Chatbot Implementation Playbook](./docs/implementation-playbook.pdf)

---
