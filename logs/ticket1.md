# Ticket 1: Outlook Reappearing Emails

## 📬 Request  

![T-01.1](..\images/t-01/T-01.1.png)

- **Issue:** User reported a recurring incident where deleted emails would reappear in their inbox after a short period.  
&nbsp;

## 🥨 Triage & Guided Self-Service  

![T-01.2](..\images/t-01/T-01.2.png)

- **Ticket Lifecycle:** Assigned incident to myself and updated status to "In Progress". Categorised as Software > Microsoft 365 / Outlook and adjusted Priority to Level 4 (Low), re-evaluating the user's initial selection to better reflect the functional impact on the mailbox.  
- **Initial Hypothesis:** Suspected synchronisation error between the local Outlook client and the Exchange server.  
- **Target:** Attempt to clear potential server side sync conflicts without the need for a remote session (FCR attempt).  
- **Action:** Acknowledged the incident and shared guided troubleshooting steps with the user to "Purge Selected Items" from the server.  
&nbsp;

## 🩺 Troubleshooting  

![T-01.3](..\images/t-01/T-01.3.png)

- **Feedback:** User confirmed the initial purge failed to resolve the issue as emails reappeared within the hour.

![T-01.4](..\images/t-01/T-01.4.png)

- **Revised Hypothesis:** Identified the fault as local data corruption rather than a server-side synchronisation lag.

![T-01.5](..\images/t-01/T-01.5.png)
![T-01.6](..\images/t-01/T-01.6.png)

- **Action:** Coordinated with the user to schedule a remote support session for deeper diagnostics.  
&nbsp;

## 🪠 The Fix  

![T-01.7](..\images/t-01/T-01.7.png)

- **Remote Access:** Established a Remote Desktop session to the workstation.  

- **Diagnostics:** Ran the Outlook Inbox Repair Tool (scanPST.exe) to verify the integrity of data files, which identified several directory structure errors.  

- **Repair:** Executed a repair of the affected files after performing a mandatory backup.  

- **Verification:** Restarted Outlook and monitored the "Deleted Items" behaviour to ensure the fix held.  
&nbsp;

## ⛱ Confirmation & Closure  

![T-01.8](..\images/t-01/T-01.8.png)

- **Validation:** User confirmed via follow-up that the mailbox was functioning correctly and emails were permanently deleting.

![T-01.9](..\images/t-01/T-01.9.png)

- **Ticket Lifecycle:** Updated status to "Resolved", then closed ticket following final confirmation.  

- **Documentation:** Work notes record all actions and findings gathered throughout the process. A summary of the Outlook account related data errors and their repair via the Inbox Repair Tool is logged in the resolution notes.  
  