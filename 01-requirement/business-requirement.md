

#  Business Requirements – Sensitive Azure Storage Monitoring

## 1. Business Background

FinRetail Global stores sensitive customer information in Azure Storage.

Following a previous storage exposure, the organisation requires better visibility into administrative changes that could affect its customer-data storage account.

The Security Operations Centre (SOC) needs to identify successful management-plane changes and investigate whether they were authorised.

## 2. Business Problem

Without appropriate monitoring, successful administrative changes to sensitive storage accounts may go unnoticed.

The organisation needs a detection mechanism that can:

- Identify successful storage-account-level write operations.
- Monitor only the designated customer-data storage account.
- Exclude unrelated storage accounts and child-resource changes.
- Support investigation against approved change records.
- Provide evidence for SOC incident triage.

## 3. Business Objective

Implement a Microsoft Sentinel detection that identifies successful management-plane write operations against the designated sensitive Azure Storage Account.

The detection should generate security incidents so that SOC analysts can review the activity and determine whether it is authorised or requires further investigation.

## 4. Monitoring Scope

| Resource | Name | Purpose |
|---|---|---|
| Resource Group | `rg-fr-soc-p04` | Project resources |
| Log Analytics Workspace | `law-fr-soc-p04` | Centralised activity logs |
| Monitored Storage | `stfrcustp04pooja01` | Primary detection target |
| Comparison Storage | `stfrcontrolp04pooja01` | Negative scope validation |
| Blob Container | `lab-validation` | Controlled storage testing |

## 5. Functional Requirements

| ID | Requirement |
|---|---|
| BR-01 | Collect relevant Azure management activity through Azure Activity logs. |
| BR-02 | Detect successful storage-account-level write operations. |
| BR-03 | Restrict detection to the exact monitored storage account. |
| BR-04 | Exclude failed, started and child-resource write operations. |
| BR-05 | Exclude the comparison storage account. |
| BR-06 | Generate Microsoft Sentinel security incidents for matching activity. |
| BR-07 | Provide relevant event details for SOC investigation. |
| BR-08 | Support comparison of observed activity with approved changes. |

## 6. Expected Business Outcome

The solution should provide the SOC with:

- Visibility into successful administrative changes.
- Accurate monitoring of the designated storage account.
- Reduced unrelated alerts through precise resource scoping.
- Evidence to support authorised-change assessment.
- A repeatable process for security investigation.

## 7. Project Scope and Limitations

This project focuses on management-plane changes to Azure Storage Accounts.

A successful storage-account write does not automatically indicate data exposure or compromise. Storage access must be validated separately using appropriate storage diagnostic logs and configuration evidence.

The project distinguishes between live Azure observations and synthetic records used for query testing.

---

**Case Reference:** `FR-SENT-04`

**Platform:** Microsoft Azure

**SIEM:** Microsoft Sentinel



