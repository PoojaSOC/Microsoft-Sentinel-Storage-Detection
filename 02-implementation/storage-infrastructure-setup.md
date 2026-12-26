#  Storage Infrastructure Setup

## 1. Overview

I deployed two Azure Storage Accounts for the FinRetail Global storage monitoring project. The purpose was to establish a monitored account and a separate comparison account so I could validate the scope and accuracy of the Microsoft Sentinel detection.

The environment uses synthetic test data only. No real customer records were uploaded.

## 2. Resource Group

I created a dedicated resource group to keep the resources for Project 04 organised.

| Setting | Value |
|---|---|
| Resource Group | `rg-fr-soc-p04` |
| Azure Region | Australia East |
| Purpose | Project 04 storage monitoring infrastructure |

## 3. Storage Account Deployment

Two storage accounts were deployed for the practical implementation.

| Storage Account | Purpose |
|---|---|
| `stfrcustp04pooja01` | Main monitored storage account representing sensitive customer storage |
| `stfrcontrolp04pooja01` | Comparison account used to help validate detection scope |

The monitored account was selected as the target for the account-level write detection. The comparison account provided a separate resource against which I could check that the detection remained limited to the intended account.

## 4. Storage Security Configuration

I reviewed the storage account configuration as part of the deployment. The comparison storage account had **Public network access disabled**.

I have not included other security settings as confirmed controls here because they should only be documented when their actual configuration has been checked.

| Security Setting | Recorded Configuration |
|---|---|
| Comparison account public network access | Disabled |
| Anonymous blob access | Not recorded in this document |
| Secure transfer required | Not recorded in this document |
| Performance tier | Not recorded in this document |
| Redundancy | Not recorded in this document |

## 5. Blob Container and Test File

I used a private blob container to carry out a controlled storage access test.

| Item | Value |
|---|---|
| Container | `lab-validation` |
| Test file | `soc-validation.txt` |
| Data type | Synthetic test content |

I uploaded the test file and then performed a download to check that the storage access operation worked. The download returned **HTTP 200**, indicating that the request completed successfully.

This test helped me review storage data-plane activity. It is separate from the management-plane account-level write activity targeted by the Sentinel detection rule.

## 6. Management-Plane and Data-Plane Activity

It was important to distinguish between two types of storage activity during the project:

| Activity Type | Example | Monitoring Purpose |
|---|---|---|
| Management plane | Changes to storage account configuration | Main focus of the Sentinel detection |
| Data plane | Uploading or downloading a blob | Used for separate storage access validation |

The detection scope focuses on successful storage account-level write operations for `stfrcustp04pooja01`. Blob upload and download activity is not treated as the same type of event.

## 7. Resource Inventory

The following resources were used in the storage infrastructure setup.

| Resource | Name | Purpose |
|---|---|---|
| Resource Group | `rg-fr-soc-p04` | Organises project resources |
| Monitored Storage Account | `stfrcustp04pooja01` | Target for account-level write monitoring |
| Comparison Storage Account | `stfrcontrolp04pooja01` | Separate account for scope validation |
| Blob Container | `lab-validation` | Holds synthetic validation content |
| Test File | `soc-validation.txt` | Used for controlled upload and download testing |

## 8. Outcome

The two storage accounts and the validation container were available for the Sentinel monitoring work.

The controlled blob download completed successfully with HTTP 200. I also kept the monitored and comparison accounts separate so that the detection could focus on the intended storage resource.

This completed the storage infrastructure preparation needed for the next stage: configuring Microsoft Sentinel and connecting Azure Activity logs.
