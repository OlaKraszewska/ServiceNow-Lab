# Ticket 4: Microsoft Teams Login Failure

## 📬 Request

![T-04.1](..\images/t-04/T-04.1.png)

- **Issue:** User reported a persistent login failure on the Teams desktop application, receiving the error message: “We’re sorry we’ve run into an issue.”  
&nbsp;

## 🥨 Triage & Investigation

![T-04.2](..\images/t-04/T-04.2.png)

- **Ticket Lifecycle:** Assigned incident to myself and updated status to “In Progress”. Categorised as Software > Microsoft 365.  
- **Initial Action:** Guided the user to attempt a login via the Teams web interface to determine if the fault was account based or application specific.
- **Initial Hypothesis:** Suspected local application cache corruption, as account level issues usually affect both web and desktop platforms.  
&nbsp;

## 🩺 Diagnosis & RD Scheduling

![T-04.3](..\images/t-04/T-04.3.png)

- **Feedback:** User confirmed successful login via the web version, isolating the fault to the local desktop client.

![T-04.4](..\images/t-04/T-04.4.png)

![T-04.5](..\images/t-04/T-04.5.png)

![T-04.6](..\images/t-04/T-04.6.png)

- **Action:** Coordinated and scheduled a Remote Desktop session, providing the user with clear instructions regarding the connection prompt and the need to save work.  
&nbsp;  

## 🪠 The Fix

![T-04.7](..\images/t-04/T-04.7.png)

- **Remote Access:** Established a secure remote session to the Bristol based workstation.
- **Action:** Purged the Microsoft Teams cache folders within the AppData directory.
- **Target:** Remove corrupted temporary files to force the application to regenerate a fresh login state and synchronise correctly with Microsoft 365.
- **Verification:** Prompted the user to sign back into the desktop app to verify that the error was suppressed and the connection was stable.  
&nbsp;

## ⛱ Confirmation & Closure

![T-04.8](..\images/t-04/T-04.8.png)

- **Validation:** User confirmed the desktop application was fully functional and the login loop had been resolved.

![T-04.9](..\images/t-04/T-04.9.png)

- **Ticket Lifecycle:** Updated status to “Resolved”, then Closed following user satisfaction.
- **Documentation:** Work notes record all actions and findings gathered throughout the process. A summary of the Teams desktop client login failure and its resolution via a local application cache reset is logged in the resolution notes.
