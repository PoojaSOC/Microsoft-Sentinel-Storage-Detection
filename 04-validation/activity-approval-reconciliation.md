# Activity and Approval Reconciliation

## 1. Investigation Overview

This investigation compares Azure Activity records against the supplied approved change register to determine whether successful storage-account configuration changes were authorised.

| Field | Details |
|---|---|
| Project | Project 04 – Activity and Approval Reconciliation |
| Case ID | FR-SENT-04 |
| Investigation Window | 22 October 2026, 01:00–01:20 UTC |
| Data Source | Azure Activity Logs |
| Monitored Account | `stfrcustp04` |
| Investigation Type | Change validation and approval reconciliation |

## 2. Approved Storage Account Change

A successful storage-account write was recorded at 01:03 UTC.

| Field | Details |
|---|---|
| Time | 01:03 UTC |
| User | `alex.tan@finretail.example` |
| Resource | `stfrcustp04` |
| Operation | Storage account write |
| Result | Success |
| Change Reference | CHG-4820 |

The activity matched approved change CHG-4820, which authorised an update to the classification tag while storage remained private.

**Approved change reconciliation evidence**

![Approved change reconciliation](../Screenshots-Sanitized/04-approved-change-reconciliation.png)

**Assessment:** The activity was consistent with the supplied change approval.

## 3. Successful Write Without Matching Approval

A second successful storage-account write was recorded at 01:12 UTC.

| Field | Details |
|---|---|
| Time | 01:12 UTC |
| User | `pat.ellis@finretail.example` |
| Resource | `stfrcustp04` |
| Operation | Storage account write |
| Result | Success |
| Approval Reference | No matching approval found |

No matching approval was identified in the supplied change register.

**Assessment:** This activity requires further investigation and verification with the change owner. The absence of a matching approval does not independently establish malicious activity.

## 4. Excluded and Separately Reviewed Events

The following events were assessed separately from the targeted storage-account write detection.

| Event | Assessment |
|---|---|
| Comparison-account write | Excluded from targeted detection |
| Child-resource write | Excluded from targeted detection |
| Failed operation | Excluded from successful-write detection |
| Started operations | Excluded from successful-write detection |
| 01:14 UTC tag operation | Requires separate review |
| 01:24 UTC event | Outside the assigned investigation window |

The 01:14 UTC tag operation requires separate review because it does not match the targeted storage-account write operation or the supplied approval windows.

The 01:24 UTC event was not included in the investigation because it occurred outside the assigned investigation window.

## 5. Storage Security Validation

Storage security checks were recorded at three observation points.

| Time (UTC) | Validation Finding |
|---|---|
| 00:56 | Public blob access disabled |
| 01:17 | Private validation container |
| 01:29 | Anonymous access denied |

These observations support the conclusion that the storage environment had the recorded security settings at the respective observation times.

**Storage security validation results**

![Storage security checks results](../Screenshots-Sanitized/04-storage-security-checks-results.png)

However, they do not prove that the configuration remained unchanged throughout the entire investigation window. They also do not establish whether customer data was accessed.

## 6. SOC Investigation Outcome

The investigation produced the following outcomes:

1. Retain the detection for successful writes to the monitored storage account.
2. Investigate the 01:12 UTC successful write performed by `pat.ellis@finretail.example`.
3. Verify the 01:12 UTC activity with the relevant change owner and obtain supporting approval evidence if available.
4. Review the 01:14 UTC tag operation separately.
5. Do not classify an event as malicious solely because it generated an alert.

**Sentinel incident activity history**

![Sentinel incident activity history](../Screenshots-Sanitized/07-incident-activity-history.png)

## 7. Conclusion

The approval reconciliation identified one successful storage-account write aligned with an approved change and another successful write without a matching approval in the supplied register.

The second activity requires further investigation. The separate tag operation also requires clarification.

The targeted detection should remain in place to identify successful configuration changes to the monitored storage account.

The investigation demonstrates the importance of correlating cloud activity logs with approved change records rather than relying on alerts alone.

## 8. Related Documentation

- [Validation Results](validation.csv)
- [Incident Triage](incident-triage.md)

## 9. Supporting Evidence

The screenshots embedded in this document provide evidence of the approved change reconciliation, storage security checks and Sentinel incident activity history.

Additional supporting evidence is maintained in the project's `Screenshots-Sanitized` directory.
