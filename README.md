# KYC Agent Demo

### Building Governed Multi-Agent KYC Workflows with Microsoft Copilot Studio

A multi-agent Know Your Customer (KYC) demonstration built using **Microsoft Copilot Studio, Computer-Using Agents (CUA), Power Automate, Dataverse, and SharePoint**.

This project explores how AI agents can coordinate document intake, identity verification, beneficiary processing, and external sanctions screening while operating within clearly defined governance boundaries.

> **How do we give AI agents the ability to act across systems without giving them unrestricted authority?**

This demonstration explores both the capabilities of agentic automation and the controls required to govern it.

---

## 1. Solution Overview

The solution follows a fictional KYC onboarding journey.

A user initiates a KYC case through a conversational interface. The orchestrator coordinates specialist agents and workflows to:

1. Initialise the KYC case.
2. Create a structured SharePoint document workspace.
3. Request identity and beneficiary documentation.
4. Extract structured information from submitted documents.
5. Reconcile identity evidence with beneficiary declarations.
6. Perform EU sanctions screening using Computer Use.
7. Identify discrepancies and incomplete evidence.
8. Record verification outcomes and execution activity.
9. Route exceptions for human review.

**The agents gather and assess evidence. They do not independently make final KYC approval decisions.**

---

## 2. Architecture

The solution uses a multi-agent architecture with distinct responsibilities.

| Component | Responsibility |
|---|---|
| **KYC Orchestrator** | Coordinates the end-to-end onboarding journey |
| **KYC Identity Agent** | Extracts and assesses passport or driving-licence evidence |
| **KYC Beneficiary Agent** | Processes beneficiary declarations and identifies discrepancies |
| **KYC Sanctions CUA** | Uses browser interaction to search the EU Sanctions Tracker |
| **Power Automate** | Executes structured processing and Dataverse operations |
| **Microsoft Dataverse** | Stores case state, beneficiary information, evidence, and audit activity |
| **SharePoint Online** | Stores KYC documents and approved policies/SOPs |

### Technology Stack

- Microsoft Copilot Studio
- Computer Use
- Power Automate
- Microsoft Dataverse
- SharePoint Online
- Microsoft-hosted browser runtime
- Microsoft Power Platform

---

## 3. End-to-End KYC Workflow

### Stage 1: Case Initialisation

The user starts a KYC onboarding request through the KYC Orchestrator.

**Example:**

> I need to onboard Jeremy Taylor as a new individual customer. Can you start his KYC process?

The orchestrator invokes `KYC - Initialise Case`.

The workflow creates:

- A KYC Case record.
- A linked Beneficiary record.
- A unique case reference.
- An initial Agent Activity record.
- A SharePoint document folder structure.

**Example folder structure:**

```text
KYC Documents/
└── KYC-001008 - Sample Applicant/
    ├── Identity/
    ├── Beneficiary/
    └── Screening/
```

The orchestrator then pauses and requests the required documents.

### Stage 2: Document Intake

Users upload:

- Passport or driving licence into `Identity`.
- Beneficiary KYC declaration into `Beneficiary`.

The solution retrieves the case's SharePoint folder path and discovers uploaded files.

Document discovery is associated with the existing KYC case, avoiding the need for users to provide technical file paths or Dataverse identifiers.

### Stage 3: Identity Extraction

The KYC Identity Agent invokes `KYC - Extract Identity Document`.

The workflow:

1. Retrieves the identity document from SharePoint.
2. Extracts structured identity attributes.
3. Creates an Identity Document record in Dataverse.
4. Returns extracted evidence and document references.

**Extracted fields include:**

- Full legal name
