1. Explain how someone might use the Task Scheduler maliciously.  
The Task Scheduler can be utilized maliciously to plant tasks with future execution dates or times. The attacker can first go undetected as a result of this delay. When the time comes, the harmful code activates, frequently without the user's knowledge. They can incorporate viruses or scripts within these scheduled processes. These tasks may have been programmed to do keylogging, data exfiltration, or the download of more malware.
Attackers can also create tasks that repeat at regular intervals using Task Scheduler. This is a particularly serious risk since it gives the attacker ongoing access to the compromised system. They may, for instance, set up a task to run every day, hour, or even every few minutes to carry out a variety of harmful tasks, such as periodically launching denial-of-service attacks, disseminating spam emails, or stealing confidential data.  

2. How might the Event Viewer be useful when investigating a security incident?  
Security events frequently take the form of unusual behaviors or departures from a system's intended behavior. By highlighting security events that are unexpected or suspicious, the Event Viewer aids in finding these abnormalities. This includes unauthorized access attempts, failed login attempts, and unforeseen system configuration changes.

