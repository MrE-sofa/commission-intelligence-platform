# Product Requirements Document (PRD): Commission Intelligence Platform

**Version:** 3.0
**Status:** Ready for Development
**Author:** Manus AI

---

## 1. Overview

### 1.1. Purpose

This document outlines the product requirements for the **Commission Intelligence Platform**, a Software-as-a-Service (SaaS) application designed to automate and streamline the ingestion, validation, and reconciliation of insurance commission statements. The platform will serve as an intelligent gateway, transforming semi-structured PDF statements from various carriers, partners, and Insurance Marketing Organizations (IMOs) into clean, verified, and actionable financial data.

### 1.2. Core Value Proposition

The platform's primary value is rooted in providing a single source of truth for commission revenue, driven by three core principles:

| Principle | Description |
| :--- | :--- |
| **Accuracy** | By automating the verification of complex financial calculations—including commission splits, multi-level overrides, and negative-balance clawbacks—the system eliminates costly manual errors and ensures every dollar is accounted for. |
| **Flexibility** | The platform will leverage advanced AI-driven key-value pair extraction instead of rigid, template-based OCR. This allows the system to adapt dynamically to changes in statement layouts, fonts, or column ordering from vendors, ensuring business continuity. |
| **Auditability** | A transparent "Trust Score" (Green/Yellow/Red) will be assigned to every transaction, providing an immediate, at-a-glance confidence level before the data is pushed to downstream payment systems. This creates a robust, compliant, and defensible audit trail. |

---

## 2. System Architecture & Tech Stack

To ensure scalability, security, and rapid development, the following technology stack is recommended. This stack supports a modular, service-oriented architecture.

| Component | Technology | Rationale |
| :--- | :--- | :--- |
| **Frontend** | React (with Vite), TypeScript, Tailwind CSS | A modern, component-based framework for building a responsive and interactive user interface. TypeScript adds static typing for improved code quality and maintainability. |
| **Backend** | Node.js (with Express or NestJS), TypeScript | A performant, scalable, and JavaScript-centric environment that allows for code-sharing between the frontend and backend. |
| **Database** | PostgreSQL or MySQL | Robust, open-source relational databases with strong support for transactional integrity, complex queries, and data security features like row-level security. |
| **AI/ML** | Python, Google Document AI / Amazon Textract | Python is the industry standard for AI/ML. Leveraging a managed service like Document AI or Textract for the core OCR and key-value extraction will accelerate development and provide best-in-class accuracy. |
| **Authentication** | Manus-Oauth (or Auth0/Okta) | A dedicated identity management solution to handle secure login, multi-factor authentication (MFA), and Single Sign-On (SSO) integrations. |
| **Deployment** | Docker, Kubernetes, AWS/GCP/Azure | Containerization with Docker and orchestration with Kubernetes will provide a scalable, resilient, and cloud-agnostic deployment infrastructure. |

---

## 3. User Tiers & Permissions

The system will support four distinct user roles with a clear hierarchy of permissions to ensure proper access control and separation of duties.

| Role | Permissions & Capabilities |
| :--- | :--- |
| **Super Admin** | - Full, unrestricted access to all system features and data.<br>- Manages system-level configurations (e.g., vendor parsers, AI model settings).<br>- Can create, edit, and delete all other user accounts.<br>- Has exclusive access to immutable audit logs and system health dashboards. |
| **Admin** | - Can perform all actions of a Manager and User.<br>- Manages user accounts (create, edit, suspend) for Manager and User tiers.<br>- Configures vendor-specific rules and exception handling logic.<br>- Can manually override any data field with changes being logged. |
| **Manager** | - Can view all dashboards and reports.<br>- Can review and approve/reject exceptions flagged by the system (e.g., reconciliation variances, low-confidence OCR).<br>- Can manage the uploads and processed statements of Users within their assigned team. |
| **User** | - Can upload new commission statements.<br>- Can input the initial "Total Check Amount" for reconciliation.<br>- Can monitor the status of their own uploads.<br>- If a statement is processed with no errors (all "Green"), they can approve it to be pushed to the final output. |

---

## 4. Authentication & Security

Security is paramount. The platform will be built with a multi-layered security approach to protect sensitive financial and personal data.

### 4.1. Login & Access

- **Primary Authentication:** Secure login via username (email) and password.
- **Multi-Factor Authentication (MFA):** Users will be required to set up MFA using a Time-based One-Time Password (TOTP) application, such as **Google Authenticator** or **Authy**.
- **Single Sign-On (SSO):** Integration with major identity providers like **Microsoft 365** and **Google Workspace** will be supported to allow for seamless and secure corporate access.
- **Password Recovery:** A secure password reset workflow will be implemented, using a combination of email verification and user-configured **security questions** as a final recovery method.

### 4.2. Data Protection

- **Encryption at Rest:** All sensitive data, particularly Personally Identifiable Information (PII) and Protected Health Information (PHI) such as client names and policy numbers, must be encrypted at rest using AES-256 or a stronger algorithm.
- **Encryption in Transit:** All data transmitted between the user's browser, the backend services, and the database will be encrypted using TLS 1.2 or higher.

---

## 5. Module 1: Data Ingestion & Processing

This module forms the entry point for all commission data and is responsible for the initial extraction and classification.

- **Gatekeeper Step:** The workflow begins when a user manually inputs the **"Total Check Amount"** received from a carrier. This amount serves as the source of truth for the final reconciliation.
- **File Upload:** Users can drag-and-drop one or more PDF statements into the web interface. The system will associate these files with the pre-entered check amount.
- **AI-Powered Extraction:** The system will use a flexible AI model (e.g., Google Document AI) to perform layout analysis. It will identify and extract key-value pairs and tabular data, making it resilient to vendor layout changes.
- **Pre-Processing:** Includes automatic de-skewing for scanned documents, noise reduction, and multi-page stitching to treat statements up to 500+ pages as a single transaction.
- **Data Classification:** The AI will classify each extracted line item by `Transaction_Type` (e.g., New Business, Renewal, Chargeback) and `Compensation_Type` (e.g., Carrier Override, Bonus).

---

## 6. Module 2: Validation & Reconciliation

This is the analytical core of the platform, responsible for all financial validation and logic checks.

### 6.1. Canonical Data Schema

Every extracted row must be normalized into the following "Golden Record" structure:

| Field Name | Data Type | Notes |
| :--- | :--- | :--- |
| `Statement_ID` | UUID | Unique internal ID for the batch transaction. |
| `Vendor_Name` | String | e.g., "Aetna", "Integrity Marketing". |
| `Policy_Number` | String | The primary key for policy matching. |
| `Client_Name` | String | The name of the policyholder. |
| `Transaction_Type` | Enum | New Business, Renewal, Chargeback (Clawback). |
| `Compensation_Type` | Enum | Carrier Override, Partner Override, Bonus. |
| `Advisor_Name` | String | Name of the agent attached to the policy. |
| `Premium_Basis` | Currency | Can be negative in the case of a clawback. |
| `Comm_Rate` | Decimal | e.g., 0.0550 (5.5%). |
| `Split_Percent` | Decimal | e.g., 1.0 (100%) or 0.5 (50%). |
| `Gross_Amount` | Currency | The calculated commission amount. |
| `Period_Date` | Date | YYYY-MM-DD format. |

### 6.2. Math Validation Logic

- **Chargeback/Clawback Logic:** If `Transaction_Type` is "Chargeback" or `Premium_Basis` is negative, the system must validate that the resulting `Gross_Amount` is also negative. An error is flagged if a chargeback results in a positive commission.
- **Statement Reconciliation Logic:** The system will compare the sum of all processed line items against the user-entered "Bank Check Amount." The formula is: `(∑ Positive Commissions - ∑ |Clawbacks| + ∑ Bonuses) - ∑ Withholding/Fees`. A perfect match is required for a "Green" status.
- **Hierarchy Split Logic:** For any given `Policy_Number` within a single statement, the sum of `Split_Percent` across all associated payees must equal 100% (1.0). If the sum is less than 100%, a "Missing Payee" alert is triggered.

---

## 7. Module 3: Dashboards & UI/UX

This module defines the user interface and experience, focusing on clarity, efficiency, and actionable insights.

### 7.1. Main Dashboard

- **Status Indicators:** A clear, color-coded system will show the status of each statement:
    - 🟢 **Matched:** Extracted data reconciles perfectly with the check amount.
    - 🔴 **Variance:** A mismatch exists between the extracted data and the check amount.
    - 🟡 **Review:** The AI has low confidence in one or more extracted fields, requiring human verification.
- **Search & Filtering:** The dashboard will feature robust search and filtering capabilities, including:
    - Search by: `Policy_Number`, `Advisor_Name`, `Client_Name`, `Vendor_Name`.
    - Filter by: `Status` (Matched, Variance, Review), `Date Range`, `Premium Amount` range.
    - Sort by: `Check Amount`, `Statement Date`, `Variance Amount`.

### 7.2. Exception Handling Interface

- **Manual Override:** Users with Admin/Super Admin rights can click directly into any cell in the data grid to correct a value (e.g., OCR read "I00" as "100"). All such edits are immutably logged.
- **One-Click Actions:** For flagged exceptions, a Manager (or higher) can use two primary actions:
    - **"Accept Variance" Button:** Acknowledges and accepts the carrier's calculation for this specific instance, clearing the error flag and allowing the statement to proceed.
    - **"Create Rule" Button:** Prompts the user to create a new, ongoing rule for the vendor (e.g., "Always ignore Column F for this carrier"), which is then applied to all future ingestions from that source.

---

## 8. Module 4: Notifications & Communications

This module ensures users are kept informed of relevant events and system status.

- **Email Notifications:** Automated emails will be sent for key events:
    - Statement successfully processed (Matched).
    - Variance detected, requires Manager review.
    - Manual review required (Low Confidence).
- **SMS Alerts:** For critical system-level issues or large reconciliation variances exceeding a configurable threshold, SMS alerts can be sent to Admins.
- **In-App Messaging:** A simple, internal messaging feature will allow users to collaborate on specific statements (e.g., a User can tag a Manager with a question about a specific line item).
- **Policy & Terms:** The platform will include pages for the **Privacy Policy** and **Terms of Service**. A version history for these documents will be maintained, with timestamps and a summary of changes for each update.

---

## 9. Module 5: Outputs & Integration

This module defines how the clean, validated data exits the platform.

- **CSV Export:** The system will generate a standardized `.csv` file matching the canonical schema. The filename will follow the convention: `[YYYY-MM-DD]_[VendorName]_[CheckAmount]_Reconciled.csv`.
- **API Access:** A RESTful API will be available for programmatic integration with downstream systems (e.g., commission payment platforms, accounting software).
    - **Endpoint:** `POST /api/v1/commission-batches`
    - **Payload:** A JSON object containing header information (Check Amount, Vendor) and an array of line items conforming to the canonical schema.
    - **Authentication:** Access will be secured via a Bearer Token (API Key).

---

## 10. Module 6: Audit & Version Control

This module is critical for compliance, security, and maintaining data integrity.

- **Immutable Audit Logs:** Every action taken within the system will be logged. For data changes (manual overrides), the log will capture the original value, the new value, the user who made the change, and a timestamp. These logs will be immutable and accessible only to Super Admins, ensuring SOC 2 compliance.
- **GitHub Integration:**
    - This PRD and all related documentation will be maintained in a dedicated GitHub repository.
    - A `CHANGELOG.md` file will be created and updated with every material change to the PRD, linking back to the specific version of the document.

---

## 11. Non-Goals

To maintain a clear focus, the following functionality is explicitly out of scope for the initial version of the platform:

- **Agent Payouts:** The system will **not** initiate ACH transfers, print checks, or handle the direct payment of commissions to agents. Its role is to create the verified data file for the system that does.
- **Policy Management (CRM):** This is not a CRM. It will not track policy status updates (e.g., "Lapsed," "In Force") beyond what is explicitly stated on the commission statement being processed.

---

## 12. Assumptions & Dependencies

- **Input Format:** The system is being designed to handle semi-structured PDF files. It is assumed that it will not need to process other formats like `.xlsx`, `.csv`, or paper mail in its initial version.
- **External AI Service:** The accuracy and latency of the platform are dependent on the performance of the chosen third-party AI service (e.g., Google Document AI).

---

## 13. Future Enhancements

- **Direct Database Integrations:** Allow pushing validated data directly into a client's data warehouse (e.g., Snowflake, BigQuery).
- **Predictive Analytics:** Analyze historical commission data to forecast future revenue and identify trends or anomalies.
- **Agent-Facing Portal:** A limited-access portal for individual agents to view their own processed commission statements.

---

## 14. References

- *[Placeholder for any external articles, documentation, or sources cited]*
