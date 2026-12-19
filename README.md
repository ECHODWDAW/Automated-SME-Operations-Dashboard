# FlowDesk – Automated SME Operations Dashboard

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Azure SQL](https://img.shields.io/badge/Azure_SQL-0078D4?style=flat-square)
![Gmail API](https://img.shields.io/badge/Gmail_API-EA4335?style=flat-square&logo=gmail&logoColor=white)
![Gemini](https://img.shields.io/badge/Google_Gemini-4285F4?style=flat-square)
![Status](https://img.shields.io/badge/Status-Academic_Project-green?style=flat-square)

A full-stack, human-in-the-loop business automation system designed to streamline quotation generation, purchase order validation, email communication and invoice management for small and medium-sized enterprises (SMEs).

Developed as an individual Final Term Semestral Project (FTSP) at Nanyang Polytechnic, under the Diploma in AI & Data Engineering.

## Overview

FlowDesk addresses the challenges of managing business transactions through disconnected spreadsheets, manual document processing and email communication.

The system centralises the entire commercial workflow into a single web-based dashboard, automating repetitive administrative tasks while allowing users to retain control over critical business decisions.

Rather than fully replacing human decision-making, FlowDesk adopts a human-in-the-loop approach to improve operational efficiency, consistency and accountability.

## Key Features

### Operations Dashboard

- Centralised overview of business operations.
- Monitoring of quotations, purchase orders, sales orders and invoices.
- Tracking of revenue, outstanding payments and transaction statuses.
- Identification of purchase order discrepancies.

### Automated Email Processing

- Gmail API integration using OAuth 2.0.
- Automatic polling of incoming emails at 30-second intervals.
- Detection of Requests for Quotation (RFQs) and Purchase Orders (POs).
- Extraction of relevant information from incoming emails.
- Automated preparation of email drafts.

### Quotation Management

- Automatic RFQ registration.
- Product quantity extraction.
- Tier-based pricing calculations.
- Human approval before quotation generation.
- Automated generation of formatted Excel quotations using Python.
- Preparation of customer-ready Gmail drafts.

### Purchase Order Validation

- Matching purchase orders against existing quotations.
- Validation of quotation references, quantities and order amounts.
- Verification of customer email addresses.
- Detection and flagging of discrepancies.
- Automated preparation of discrepancy notification drafts.
- Manual review and resolution of mismatched orders.

### Sales Order and Invoice Management

- Conversion of approved purchase orders into sales orders.
- Invoice creation and tracking.
- Monitoring of payment statuses.
- Centralised financial and transaction records.

### AI Business Mentor

- Integration with Google Gemini API.
- Natural language queries based on operational data.
- AI-assisted business insights.
- Contextual responses using FlowDesk records.

## System Workflow

```mermaid
flowchart TD
    A[Incoming Customer Email] --> B[Gmail API]
    B --> C[RFQ Detection and Extraction]
    C --> D{Human Approval}
    D -->|Rejected| E[Rejection Notification]
    D -->|Approved| F[Pricing Calculation]
    F --> G[Excel Quotation Generation]
    G --> H[Gmail Draft]
    H --> I[Human Review and Sending]
    I --> J[Customer Purchase Order]
    J --> K[PO Validation]
    K --> L{Documents Match?}
    L -->|No| M[Flag Discrepancies]
    M --> N[Manual Review and Resolution]
    N --> K
    L -->|Yes| O[Sales Order]
    O --> P[Invoice Management]
    P --> Q[Financial Records]
```

## System Architecture

```mermaid
flowchart LR
    A[User] --> B[React Frontend]
    B <-->|REST API| C[Express Backend]
    C <--> D[(Azure SQL)]
    C <--> E[Gmail API]
    C --> F[Python Document Generator]
    F --> G[Excel Quotation]
    C <--> H[Gemini API]
    E <--> I[Customer Emails]
```

## Technology Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend dashboard and user interface |
| Node.js | Backend runtime environment |
| Express.js | REST API development |
| JavaScript | Application and business logic |
| Azure SQL | Relational database management |
| Python | Automated document generation |
| OpenPyXL | Excel quotation formatting |
| Gmail API | Email processing and draft generation |
| OAuth 2.0 | Gmail authentication |
| Google Gemini API | AI-powered business assistant |
| n8n | Initial automation prototype |

## Application Modules

| Module | Description |
|---|---|
| Dashboard | Overall operational and financial overview |
| RFQ & Quotes | Incoming enquiries and quotation generation |
| Completed RFQs & Quotes | Historical RFQ and quotation records |
| Purchase Orders | Purchase order matching and validation |
| Sales Orders | Internal order management |
| Invoicing | Invoice and payment tracking |
| Documents | Centralised document records |
| Finance | Financial ledger and transaction monitoring |
| Customers | Customer information management |
| AI Mentor | AI-assisted business queries |
| n8n Hub | Interface retained from the initial automation approach |

## Repository Structure

```text
FlowDesk/
├── App.jsx          # React frontend application
├── server.js        # Express backend and API logic
└── README.md        # Project documentation
```

The currently provided source files contain the main frontend and backend application logic. Additional configuration files, stylesheets, database schemas and document-generation scripts are required to reproduce the complete application.

## API Endpoints

Selected REST API endpoints implemented in the backend:

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/rfqs` | Retrieve RFQs |
| POST | `/api/rfqs` | Create an RFQ |
| PATCH | `/api/rfqs/:id` | Update an RFQ |
| GET | `/api/quotes` | Retrieve quotations |
| POST | `/api/quotes/:id/generate` | Generate a quotation |
| GET | `/api/pos` | Retrieve purchase orders |
| POST | `/api/pos/:id/mismatch-draft` | Generate discrepancy email draft |
| GET | `/api/sos` | Retrieve sales orders |
| GET | `/api/invoices` | Retrieve invoices |
| GET | `/api/customers` | Retrieve customer records |
| GET | `/api/pricing` | Retrieve pricing information |
| GET | `/api/ledger` | Retrieve financial records |
| POST | `/api/mentor` | Submit an AI business query |

## Installation and Configuration

### Prerequisites

- Node.js and npm
- Python 3
- Azure SQL Database
- Google Cloud project with Gmail API enabled
- Gmail OAuth 2.0 credentials
- Google Gemini API key

### Backend Dependencies

```bash
npm install express cors mssql dotenv googleapis
```

### Python Dependencies

```bash
pip install openpyxl
```

### Environment Variables

Create a `.env` file in the backend directory:

```env
PORT=3001

# Azure SQL Database
DB_SERVER=your_database_server
DB_DATABASE=your_database_name
DB_USER=your_database_username
DB_PASSWORD=your_database_password

# Gmail API
GMAIL_CLIENT_ID=your_client_id
GMAIL_CLIENT_SECRET=your_client_secret
GMAIL_REFRESH_TOKEN=your_refresh_token
GMAIL_USER=your_email_address

# Gemini API
GEMINI_API_KEY=your_api_key

# Company Information
COMPANY_NAME=your_company_name
COMPANY_EMAIL=your_company_email
COMPANY_ADDR1=your_company_address
COMPANY_ADDR2=your_unit_number
COMPANY_ADDR3=your_postal_address
COMPANY_UEN=your_company_uen
COMPANY_PHONE=your_company_phone
```

Never commit the `.env` file or actual API credentials to GitHub.

### Running the Backend

Once the required database schema and supporting files have been configured:

```bash
node server.js
```

The backend runs at:

```text
http://localhost:3001
```

The React frontend communicates with the backend through REST API requests. A complete React project scaffold and the associated stylesheet are required to run the frontend.

## Engineering Challenges and Solutions

| Challenge | Solution |
|---|---|
| n8n production webhook limitations | Migrated to direct Gmail API integration |
| Duplicate quotation references | Implemented quotation reference consistency checks |
| Missing quotation database records | Automated quotation creation during RFQ intake |
| Malformed email JSON | Corrected email payload formatting |
| Windows and Linux file path differences | Used platform-compatible temporary file handling |
| OAuth redirect URI mismatch | Reconfigured OAuth web application credentials |
| Purchase order discrepancies | Implemented document matching and exception handling |
| Missing RFQ API endpoint | Consolidated RFQ retrieval into the backend API |

## Human-in-the-Loop Design

A core design principle of FlowDesk is maintaining human oversight throughout the automation process.

The system automates data extraction, document generation and validation while allowing users to:

- Approve or reject incoming RFQs.
- Review generated quotations.
- Review email drafts before sending.
- Investigate flagged purchase order discrepancies.
- Resolve transaction inconsistencies.

This approach balances automation with accountability, reducing the risk of incorrect business decisions being executed automatically.

## Future Improvements

- Support multiple product lines within individual quotations.
- Improve email and document extraction accuracy.
- Integrate Azure SQL directly with Excel.
- Improve OAuth token management.
- Enhance deployment stability.
- Expand automated testing and validation coverage.
- Introduce role-based access control.
- Improve application scalability and security.

## Learning Outcomes

Through the development of FlowDesk, I gained practical experience in:

- Full-stack web application development.
- REST API design and integration.
- Cloud-based relational database management.
- OAuth 2.0 authentication.
- Business process automation.
- AI integration within operational systems.
- Human-in-the-loop system design.
- Software debugging and troubleshooting.
- Translating business requirements into functional software solutions.

## Developer

**Loo Yan Yi**

Diploma in AI & Data Engineering  
Nanyang Polytechnic

**Project:** Final Term Semestral Project (FTSP)  
**Year:** 2026  
**Supervisor:** Low Jia Xin

---

FlowDesk was developed as an academic engineering project to demonstrate the practical application of software development, artificial intelligence and automation in SME business operations.
