# Azure Storage Activity Monitoring

## 1. Overview

After configuring Microsoft Sentinel and connecting the Azure Activity data source, I began investigating administrative activity affecting the Azure storage accounts.

The main objective was to identify successful storage account-level configuration changes affecting the monitored account:

`stfrcustp04pooja01`

The comparison account, `stfrcontrolp04pooja01`, was kept outside the targeted detection scope.

## 2. Reviewing Storage-Related Activity

I used the `AzureActivity` table in Log Analytics to review administrative operations recorded in the Azure environment.

I focused on the following information:

| Field | Investigation Purpose |
|---|---|
| `TimeGenerated` | Identify when the activity occurred |
| `OperationNameValue` | Identify the operation performed |
| `ActivityStatusValue` | Determine whether the operation succeeded or failed |
| `Caller` | Identify the account or identity performing the operation |
| `ResourceId` | Identify the affected Azure resource |
| `CorrelationId` | Help trace related activity records |

Reviewing these fields helped me understand how Azure records administrative changes and which information would be needed during an investigation.

## 3. Identifying Storage Account Write Operations

The project required a targeted detection for successful management-plane changes to the monitored storage account.

I focused on the following Azure operation:

`MICROSOFT.STORAGE/STORAGEACCOUNTS/WRITE`

This operation represents a storage account-level write operation.

The detection needed to distinguish successful operations from failed or unrelated activity and identify the exact storage account affected.

## 4. Targeted Resource Monitoring

I used the monitored storage account's resource scope to keep the detection focused on the intended resource.

| Storage Account | Resource Name | Detection Scope |
|---|---|---|
| Monitored account | `stfrcustp04pooja01` | Included |
| Comparison account | `stfrcontrolp04pooja01` | Excluded |

The resource scope was important because the project was designed to detect changes affecting a specific storage account, rather than alerting on every storage-related operation across the environment.

I also reviewed the `Authorization.scope` information when identifying the target resource in the activity records.

**Monitored and comparison storage account validation**

![Monitored versus comparison storage account validation](../Screenshots-Sanitized/08-monitored-vs-comparison-account-validation.png)

**Exact monitored storage account detection**

![Exact monitored account detection](../Screenshots-Sanitized/09-exact-monitored-account-detection.png)

## 5. Controlled Write Testing

I performed two authorised storage account-level write tests against the monitored storage account.

The purpose was to generate real Azure Activity records and check whether the detection logic could identify the expected operation.

The tests were performed against dedicated laboratory resources. No real customer data was used.

**Successful live storage account write detection**

![Annotated successful live storage account write detection](../Screenshots-Sanitized/04-positive-live-storage-write-detection-annotated.png)

## 6. Activity Investigation

I reviewed the resulting Azure Activity records to check the operation and its outcome.

The investigation focused on confirming:

- The operation was `MICROSOFT.STORAGE/STORAGEACCOUNTS/WRITE`.
- The activity status was `Success`.
- The affected resource matched the monitored storage account.
- The event contained useful investigation information, including the caller and timestamp.

These checks helped establish whether the activity matched the intended detection conditions.

**Sentinel alert details and query evidence**

![Sentinel alert details and query evidence](../Screenshots-Sanitized/12-sentinel-alert-details-and-query-evidence.png)

**Azure Activity event details that triggered the alert**

![Azure Activity event details](../Screenshots-Sanitized/13-alert-triggering-event-details.png)

## 7. Management-Plane and Data-Plane Activity

During the project, I also performed a controlled blob upload and download using the `lab-validation` container and the test file `soc-validation.txt`.

The download completed successfully with HTTP 200.

This activity belongs to the storage data plane. It is different from the management-plane storage account write operations targeted by the Sentinel detection.

Keeping these activity types separate helped me understand the difference between monitoring changes to a storage account's configuration and monitoring access to the data stored inside it.

**Successful Blob data access validation**

![Successful Blob data access validation](../Screenshots-Sanitized/14-blob-data-access-validation-success.png)

**Validation file successfully downloaded**

![Validation file downloaded successfully](../Screenshots-Sanitized/15-blob-validation-file-downloaded.png)

## 8. Outcome

The storage activity investigation provided the information needed to develop the targeted KQL detection.

The two controlled write tests against the monitored account were subsequently detected by Microsoft Sentinel and generated two incidents.

The comparison account remained outside the intended detection scope.

This completed the storage activity investigation and provided the foundation for the next stage: detection engineering and scheduled analytics rule configuration.
