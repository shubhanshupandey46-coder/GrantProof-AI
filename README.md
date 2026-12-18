# GrantProof AI

**An AI-powered grant research and eligibility assessment agent.**
[Live Demo](https://www.mongodb-build-lab.com/ae/apps/f947bc0b-2661-4c21-9c31-266787223467/grantproof-ai/)
· [GitHub Repository](https://github.com/shubhanshupandey46-coder/GrantProof-AI)
 
![Project Status](https://img.shields.io/badge/Status-Built-success)
![MongoDB](https://img.shields.io/badge/Database-MongoDB_Atlas-green)
![AI](https://img.shields.io/badge/AI-Agentic_Application-blue)

## Overview

GrantProof AI is an AI-powered research application designed to help student innovators, researchers, and early-stage founders understand funding opportunities and assess their project readiness.

It investigates a funding opportunity against a project profile and available supporting documents, helping users identify eligibility requirements, missing evidence, compliance gaps, and areas that need improvement.

## Problem Statement

Finding suitable grants and understanding their application requirements can be difficult and time-consuming.

Applicants often need to review lengthy guidelines, verify eligibility conditions, identify mandatory documents, and assess whether their project is sufficiently prepared.

GrantProof AI aims to simplify this research and assessment process.

## Key Features

- **Funding Opportunity Research:** Investigates a selected grant or funding programme.
- **Eligibility Assessment:** Examines project information against available requirements.
- **Document Analysis:** Uses uploaded project and programme documents as research inputs.
- **Compliance Gap Identification:** Highlights missing documents and requirements needing verification.
- **Evidence-Based Reporting:** Organizes findings with supporting sources and identifies research limitations.
- **Proposal Readiness:** Highlights weaknesses and potential improvements before application.

## Technology Stack

- MongoDB Atlas
- MongoDB Atlas Agent Engine
- Build Lab application-building environment
- AI-powered research and document analysis workflow

## How It Works

1. Create or select a project profile.
2. Add relevant project information and supporting documents.
3. Define one funding opportunity to investigate.
4. Run the research investigation.
5. Review eligibility gaps, missing documents, compliance concerns, and evidence.
6. Save and revisit the generated report.

## Demonstration

**Test scenario:** AgriVigil AI versus BIRAC E-YUVA.

The application completed a research investigation and generated a report using four sources.

The test identified important limitations: the specific call requirements, deadline, and certain eligibility conditions could not be independently verified from the available evidence.

This demonstrates why the application distinguishes verified information, uncertainty, and missing evidence rather than treating every research result as confirmed.

## Development Achievement

- Built and tested a working application through MongoDB Build Lab.
- Completed an end-to-end research investigation.
- Received a displayed Build Lab score of **83/100**.
- Achieved 10/10 implementation points and 5/5 build recovery points on the dashboard.

- ## Screenshots

### Research Report Output
<img width="947" height="389" alt="Screenshot 2026-12-18 114336" src="https://github.com/user-attachments/assets/5a2f29d9-9a78-497d-8048-782c89b35426" />

<img width="944" height="392" alt="Screenshot 2026-12-18 114414" src="https://github.com/user-attachments/assets/05a7729a-8b13-4171-b773-56a571efb61a" />

## My Contribution

- Developed the project concept and problem definition.
- Designed the research workflow and assessment objectives.
- Defined the application's requirements and user experience.
- Guided implementation and tested the application using a funding-opportunity scenario.
- Reviewed research outputs, evidence quality, and limitations.

## Current Limitations

- Research accuracy depends on the availability and quality of source documents.
- A completed investigation does not guarantee funding eligibility.
- Call-specific requirements and deadlines must be verified against official programme documents.
- The application is a research and readiness-support tool, not a funding approval system.

## Future Improvements

- More reliable retrieval of official funding guidelines.
- Structured grant-readiness scoring.
- Better document extraction and evidence traceability.
- Historical funding-opportunity tracking.
- Exportable assessment reports.

## Disclaimer

GrantProof AI is an independent project developed using the MongoDB Build Lab environment. It is not an official MongoDB or BIRAC product and does not represent an endorsement by either organization.

Research findings should be checked against the original funding authority's guidelines before making application decisions.

---

**Built as a MongoDB Build Lab 2026 project.**
