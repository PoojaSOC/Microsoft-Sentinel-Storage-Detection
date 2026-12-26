# Detection Rule Specification

## 1. Rule Overview

| Setting | Configuration |
|---|---|
| Rule name | `FR-P04 \| Sensitive Storage Account Write` |
| Data source | `AzureActivity` |
| Monitored storage account | `stfrcustp04pooja01` |
| Operation | `MICROSOFT.STORAGE/STORAGEACCOUNTS/WRITE` |
| Activity status | `Success` |
| Severity | Medium |
| Rule status | Enabled |

## 2. Detection Objective

The purpose of this rule is to identify successful management-plane write operations against the designated FinRetail customer-data storage account.

A successful write operation may indicate that a storage account configuration has been changed. The activity should be reviewed to determine whether it was expected and authorised.

A successful write event is an investigation signal. It does not, by itself, prove that the account has been compromised.

## 3. Detection Logic

The KQL query is stored in:

`storage-write-detection.kql`

The query uses the `AzureActivity` table to identify storage account write operations.

The detection logic applies these conditions:

1. **Operation filter:** Looks for the storage account write operation `MICROSOFT.STORAGE/STORAGEACCOUNTS/WRITE`.
2. **Success filter:** Includes only activities with the status `Success`.
3. **Authorisation scope:** Reads the `Authorization.scope` value to identify the storage account targeted by the operation.
4. **Resource filter:** Matches the scope to the monitored account, `stfrcustp04pooja01`.

This keeps the detection focused on successful write activity affecting the designated storage account.

**KQL analytics query validation**

![Analytics rule query validation](../Screenshots-Sanitized/05-analytics-rule-query-validation.png)

## 4. Analytics Rule Configuration

The following settings were applied when creating the Microsoft Sentinel scheduled analytics rule.

| Configuration | Value |
|---|---|
| Rule name | `FR-P04 \| Sensitive Storage Account Write` |
| Severity | Medium |
| Run query every | 5 minutes |
| Lookup data from the last | 5 minutes |
| Alert threshold | Greater than 0 results |
| Event grouping | Create an alert for each event |
| Incident creation | Enabled |
| Alert suppression | Disabled |
| Automated response | Not configured |

**Microsoft Sentinel analytics rule created successfully**

![Analytics rule created successfully](../Screenshots-Sanitized/06-analytics-rule-created-successfully.png)

## 5. Alert and Incident Handling

When the query returns one or more matching records, Microsoft Sentinel generates alerts according to the configured event grouping.

Incident creation is enabled so that generated alerts can be investigated in the Sentinel incidents experience.

During practical validation, two successful account-level write tests were performed against the monitored storage account. Microsoft Sentinel generated two incidents from these tests.

Both incidents were reviewed and classified as **Benign Positive**, with the determination recorded as **Security testing**.

**Microsoft Sentinel incident created from detection activity**

![Sentinel incident created](../Screenshots-Sanitized/10-sentinel-incident-created.png)

Detailed incident investigation, classification and supporting evidence are documented in `incident-triage.md`.

## 6. Investigation Considerations

When reviewing a matching event, the analyst should examine:

- Time of the activity.
- Identity recorded in the `Caller` field.
- Operation name and activity status.
- Resource scope associated with the write operation.
- Correlation ID for related activity.
- Whether the change was expected and supported by an approved change or testing record.

A successful write operation should be checked against the organisation's authorised change activity before deciding whether further investigation is required.

## 7. Detection Limitations

This rule is designed to detect successful account-level storage write operations for the specified monitored account.

It does not establish whether a change was malicious, whether data was accessed, or whether the account was exposed to unauthorised access.

The rule also does not represent a complete review of all storage security settings or data-plane activity.

Analysts should consider ingestion delays, event timing and possible duplicate alerts when reviewing results.

## 8. Outcome

The scheduled analytics rule was created and enabled in Microsoft Sentinel.

The two successful write tests against the monitored storage account generated incidents, demonstrating that the detection logic matched the tested activity.

The incidents were reviewed and classified as benign security testing activity.
