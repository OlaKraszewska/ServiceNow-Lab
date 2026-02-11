# Ticket 8: Domain Connection Failure

## 📬 Request

![T-08.1](..\images/t-08/T-08.1.png)

- **Issue:** User returned from leave and was unable to log in to their laptop.  
&nbsp;

## 🥨 Triage & Account Verification

![T-08.2](..\images/t-08/T-08.2.png)

- **Ticket Lifecycle:** Acknowledged and assigned to myself. Categorised as Network > Connectivity, updated status to “In Progress” and Priority to “Medium”.  
- **Initial Hypothesis:** Suspended domain account, an expired password, or a standard credential lockout following a period of leave.
- **Target:** Rule out account level restrictions within the identity management system.
- **Action:** Conducted a comprehensive audit of the user's credentials within Active Directory.  
&nbsp;

## 🩺 Troubleshooting & Escalation

![T-08.3](..\images/t-08/T-08.3.png)

- **Revised Hypothesis:** Confirmed the account was "Active", the password was valid, and no lockouts were detected. This ruled out credential issues and shifted the focus to a local network configuration issues preventing communication with the domain.
- **Target:** Establish if the device has any functional network connectivity or an assigned IP address.
- **Action:** Instructed the user to attempt a forced domain login format (EAS\username) and to verify the status of the network icon on the login screen.

![T-08.4](..\images/t-08/T-08.4.png)

- **Fault Isolation:** User confirmed the "Globe" icon was present, indicating no network connectivity and thus preventing authentication with the domain controller.  

![T-08.5](..\images/t-08/T-08.5.png)

- **Escalation:** Since the laptop lacked connectivity, making remote access impossible, I escalated the case to L2 on-site Tech Team. To ensure a seamless handover and immediate availability, I initiated the device drop-off request at HQ.  

![T-08.6](..\images/t-08/T-08.6.png)
![T-08.7](..\images/t-08/T-08.7.png)
&nbsp;

## 🪠 The Fix

- **Diagnosis:** Upon physical inspection the technician identified that the DHCP lease had expired during the user's absence. The laptop was failing to pull a new IP address automatically.
- **Action:** Executed a manual IP lease renewal via CLI:  
   > `ipconfig /release`  
   > `ipconfig /renew`  
- **Verification:** Connectivity to the domain was immediately restored, allowing the user to authenticate and log in to the system successfully.  
&nbsp;

## ⛱ Confirmation & Closure

![T-08.8](..\images/t-08/T-08.8.png)

- **Validation:** User confirmed full access to all network resources and applications was restored.
- **Ticket Lifecycle:** Updated status to “Resolved” then Closed following final validation.
- **Documentation:** Work notes record all actions and findings gathered throughout the process. A summary of the expired DHCP lease causing the network connectivity failure, and its resolution via a manual IP lease renewal is logged in the resolution notes.  
  