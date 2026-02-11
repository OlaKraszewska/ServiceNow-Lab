# Ticket 2: Printer Not Printing

## 📬 Request

![T-02.1](..\images/t-02/T-02.1.png)

- **Issue:** User reported that the HR department printer was unresponsive with several documents stuck in the print queue.  
&nbsp;

## 🥨 Triage & Investigation

- **Ticket Lifecycle:** Assigned incident to myself and updated status to "In Progress". Categorised as Hardware > Printer.
- **Initial Hypothesis:** Suspected a hung print spooler or a corrupted print job causing a bottleneck in the local print queue for PTR-LON-HR.
- **Action:** Verified the printer status and active job list remotely via the print server console.  
&nbsp;

## 🩺 Troubleshooting

- **Analysis:** Confirmed that multiple jobs were stalled in the queue, preventing new documents from being processed.
- **Target:** Clear the software bottleneck to restore hardware functionality without requiring an on-site visit.  
&nbsp;

## 🪠 The Fix

![T-02.2](..\images/t-02/T-02.2.png)

- **Action:** Purged the stalled print jobs manually from the queue for PTR-LON-HR.
- **Secondary Action:** Restarted the Print Spooler service to re-establish a stable communication link between the workstation and the printer.
- **Verification:** Performed successful internal test prints to ensure the queue was processing documents correctly.  
&nbsp;

## ⛱ Confirmation & Closure

![T-02.3](..\images/t-02/T-02.3.png)

- **Validation:** User confirmed via follow up that all HR printing capabilities were restored and the device was working fine.

![T-02.4](..\images/t-02/T-02.4.png)

- **Ticket Lifecycle:** Updated status to "Resolved", then closed the ticket following final user confirmation.
- **Documentation:** Work notes record all actions and findings gathered throughout the process. A summary of the stalled print queue and the subsequent purge of the HR printer is logged in the resolution notes.  
  