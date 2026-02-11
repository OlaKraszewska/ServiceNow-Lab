# Ticket 6: Adobe Reader Application Failure

## 📬 Request

![T-06.1](..\images/t-06/T-06.1.png)

- **Issue:** User reported that Adobe Reader fails to launch on their laptop. Clicking the application shortcut results in no system response.  
&nbsp;

## 🥨 Triage & Scheduling

![T-06.2](..\images/t-06/T-06.2.png)

- **Ticket Lifecycle:** Assigned incident to myself and changed status to “In Progress”. Categorised as Software > Applications and adjusted Priority level to "Moderate".
- **Action:** Acknowledged the request and requested the device name to facilitate a remote session.

![T-06.3](..\images/t-06/T-06.3.png)

![T-06.4](..\images/t-06/T-06.4.png)

- **Coordination:** Arranged a remote session for the following day to align with the user's availability.  
&nbsp;

## 🩺 Troubleshooting

- **Remote Access:** Established a Remote Desktop session to the London based workstation at the scheduled time.
- **Analysis:** Isolated the fault to the local application environment. Since the OS remained responsive, the issue was identified as a start-up conflict within the application's temporary data.  
&nbsp;

## 🪠 The Fix

![T-06.5](..\images/t-06/T-06.5.png)

- **Target:** Clear corrupted cache files to force Adobe Reader to rebuild its configuration files upon the next launch.
- **Action:** Located and purged the Adobe application cached data from the user's local AppData profile.
- **Verification:** Validated the fix by successfully triggering the application launch, ensuring the process was no longer hanging in the background.  
&nbsp;

## ⛱ Confirmation & Closure

![T-06.6](..\images/t-06/T-06.6.png)

- **Validation:** User confirmed that Adobe Reader was now opening correctly and working as expected.

![T-06.7](..\images/t-06/T-06.7.png)

- **Ticket Lifecycle:** Updated status to “Resolved”, then Closed following final confirmation.
- **Documentation:** Work notes record all actions and findings gathered throughout the process. A summary of the Adobe Reader startup conflict and its resolution via the clearing of local application cache data is logged in the resolution notes.  
