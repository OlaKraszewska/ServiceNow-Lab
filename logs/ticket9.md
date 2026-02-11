# Ticket 9: Network Drive & File Share Access

## 📬 Request

![T-09.1](..\images/t-09/T-09.1.png)

- **Issue:** User reported a loss of access to the Marketing department's shared network folder.  
&nbsp;

## 🥨 Triage **& Guided Self-Service**

![T-09.2](..\images/t-09/T-09.2.png)

- **Ticket Lifecycle:** Acknowledged request and assigned to myself. Categorised as Network > File Share, updated status to “In Progress” and Priority to “Medium”.  

![T-09.3](..\images/t-09/T-09.3.png)

- **Initial Hypothesis:** Suspected a revocation of permissions in Active Directory, a server-side connectivity issue, or a localised mapping failure.
- **Target:** Determine the drive’s status and establish if the fault is widespread or isolated to the user’s workstation.
- **Action:** Performed a ping test to the file server LON-FS-01 and verified user's permissions to the file share as a member of the `G-LON-MARK` security group via Active Directory.
- **Revised Hypothesis:** Potential local drive disconnection or a corrupted mapping, since the server was reachable and permissions remained intact.
- **Guided Troubleshooting:** Provided simple steps to refresh the connection and attempt direct access via UNC path. This aimed to deliver an immediate fix while gathering intel on system behaviour.  
&nbsp;

## 🪠 **Diagnosis &** Fix

![T-09.4](..\images/t-09/T-09.4.png)

- **Fault Isolation:** The user successfully accessed the folder using the direct path. This confirmed that the network connection and permissions were functional, but the persistent drive mapping (M:) had been severed.

![T-09.5](..\images/t-09/T-09.5.png)

- **Diagnosis:** The local M: drive mapping was likely accidentally disconnected by the user.
- **Target:** Re-establish the persistent drive mapping.
- **Action:** Guided the user through refreshing the File Explorer view to force the re-population of the shortcut.  
- **User Education:** Advised the user regarding the "Disconnect" option in the side menu to prevent future accidental removals.  
&nbsp;

## ⛱ Confirmation & Closure

![T-09.6](..\images/t-09/T-09.6.png)

- **Validation:** User confirmed the M: drive shortcut successfully re-appeared in File Explorer and files were accessible as normal. Concluding the incident resolved through guided self-service, successfully avoiding the requirement for a remote session.

![T-09.7](..\images/t-09/T-09.7.png)

- **Ticket Lifecycle:** Updated status to “Resolved” and then moved to Closed .
- **Documentation:** Work notes record all actions and findings gathered throughout the process. A summary of the drive mapping issue and its restoration via UNC path is logged in the resolution notes.  
  