# Business Requirements – Sensitive Azure Storage Monitoring

## 1. Business Background

FinRetail Global stores sensitive customer information in Azure Storage.

Following a previous storage exposure, the organisation requires improved visibility into administrative changes that could affect the configuration and security of its customer-data storage account.

The Security Operations Centre (SOC) needs to identify successful management-plane changes and investigate whether those changes were authorised.

## 2. Business Problem

Without appropriate monitoring, successful administrative changes to sensitive storage accounts may go unnoticed.

The organisation requires a detection mechanism that can:

- Identify successful storage-account-level write operations.
- Monitor only the designated customer-data storage account.
- Exclude unrelated storage accounts and child-resource changes.
- Support investigation against approved change records.
- Provide relevant evidence for SOC incident triage.

## 3. Business Objective

Implement a Microsoft Sentinel detection that identifies successful management-plane write operations against the designated sensitive Azure Storage account.

The detection should generate security alerts and associated incidents so that SOC analysts can review the activity, assess its context and determine whether it is authorised or requires further investigation.

The solution should provide targeted monitoring without treating every successful administrative change as malicious activity.

## 4. Monitoring Scope

The following Azure resources form the scope of Project 04.

| Resource | Name | Purpose |
|---|---|---|
| Resource Group | `rg-fr-soc-p04` | Project resources |
| Log Analytics Workspace | `law-fr-soc-p04` | Centralised activity log collection |
| Monitored Storage Account | `stfrcustp04pooja01` | Primary detection target |
| Comparison Storage Account | `stfrcontrolp04pooja01` | Negative scope validation |
| Blob Container | `lab-validation` | Controlled storage testing |

The detection is restricted to the designated monitored storage account. The comparison storage account is used to validate that unrelated storage-account activity is excluded.

## 5. Functional Requirements

| ID | Requirement |
|---|---|
| BR-01 | Collect relevant Azure management activity through Azure Activity Logs. |
| BR-02 | Detect successful storage-account-level write operations. |
| BR-03 | Restrict detection to the exact monitored storage account resource scope. |
| BR-04 | Exclude failed and started operations, as well as child-resource write operations, from the targeted successful storage-account write detection. |
| BR-05 | Exclude the comparison storage account from the targeted detection. |
| BR-06 | Generate Microsoft Sentinel alerts and associated security incidents for matching activity. |
| BR-07 | Provide relevant event details to support SOC investigation and incident triage. |
| BR-08 | Support comparison of observed administrative activity with approved change records. |

## 6. Expected Business Outcome

The proposed solution should provide the SOC with:

- Visibility into successful administrative changes to the monitored storage account.
- Accurate monitoring through precise resource-level scoping.
- Reduced unrelated alerts through targeted detection logic.
- Evidence to support authorised-change assessment.
- A repeatable process for security investigation and incident triage.
- Improved visibility into changes that could affect the security configuration of sensitive storage resources.

## 7. Project Scope and Limitations

This project focuses on management-plane changes to Azure Storage accounts, specifically successful storage-account-level write operations.

The detection does not directly monitor blob-level data access or prove whether customer information was accessed, modified or exposed.

A successful storage-account write does not automatically indicate data exposure or compromise. Storage access must be assessed separately using appropriate storage diagnostic logs, data-plane activity and configuration evidence.

The project distinguishes between:

- **Live Azure observations:** Actual management-plane or storage data-plane activity recorded in the Azure environment.
- **Synthetic records:** Controlled sample records used to test and validate detection query behaviour.

Synthetic records support query testing but must not be presented as actual live Azure activity.

## 8. Case Information

| Field | Details |
|---|---|
| Project | Project 04 – Sensitive Azure Storage Monitoring |
| Case Reference | `FR-SENT-04` |
| Platform | Microsoft Azure |
| SIEM | Microsoft Sentinel |
| Log Source | Azure Activity Logs |
| Primary Detection Target | `stfrcustp04pooja01` |
| Comparison Resource | `stfrcontrolp04pooja01` |

## 9. Success Criteria

The project will be considered successful when the following requirements are demonstrated:

1. Relevant Azure Activity records are available in the Log Analytics workspace.
2. Successful storage-account-level write operations against the monitored account are detected.
3. Unrelated comparison-account activity is excluded.
4. Failed, started and child-resource operations are excluded from the targeted detection.
5. Microsoft Sentinel generates an alert and associated incident for matching activity.
6. SOC investigation can distinguish authorised testing from activity requiring further investigation.
7. Supporting evidence demonstrates the detection and validation results.

---
