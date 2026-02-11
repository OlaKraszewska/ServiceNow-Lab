# Ticket 5: Low Disk Space & System Performance

## 📬 Request

![T-05.1](..\images/t-05/T-05.1.png)

- **Issue:** User reported significant system latency and frequent crashes on a Bristol-based workstation. Persistent "Not enough disk space" OS warnings and degraded performance.  
&nbsp;

## 🥨 Triage & Investigation

![T-05.2](..\images/t-05/T-05.2.png)

- **Ticket Lifecycle:** Assigned incident to myself and updated status to “In Progress”. Categorised as Hardware > Storage Disk.  
- **Initial Hypothesis:** Suspected storage exhaustion caused by local profile bloat or temporary file accumulation.
- **Action:** Acknowledged the request and requested the device name to initiate a remote diagnostic session.  
&nbsp;

## 🪠 Diagnosis & Fix

![T-05.3](..\images/t-05/T-05.3.png)

![T-05.4](..\images/t-05/T-05.4.png)

- **Remote Access:** Established a secure session to the workstation and performed a storage audit.
- **Fault Isolation:** Confirmed the primary partition was nearly at capacity, with a large volume of storage consumed by multiple inactive user profiles, ensuring data integrity for active users.  
- **Target:** Reclaim significant disk space to restore the Windows page file functionality and improve overall system responsiveness.
- **Action:** Utilised Advanced System Settings to safely remove 10 stale user profiles.
- **Verification:** Confirmed that the "Low Disk Space" warning was cleared and monitored system performance metrics to ensure stability.  
&nbsp;

## ⛱ Confirmation & Closure

![T-05.5](..\images/t-05/T-05.5.png)

- **Validation:** User confirmed that performance problems ceased.

![T-05.6](..\images/t-05/T-05.6.png)

- **Ticket Lifecycle:** Updated status to “Resolved”, then Closed following user feedback.
- **Documentation:** Work notes record all actions and findings gathered throughout the process. A summary of the disk space exhaustion on CL-BRIS-01 and its resolution via the removal of stale user profiles is logged in the resolution notes.  
