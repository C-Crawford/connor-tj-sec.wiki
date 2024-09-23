Privilege Escalation: Where someone else can access your system / network with admin permissions

---

Application Attacks:

Web-based attacks:
* Common type of attack directed at programs running on internet web servers
* In order to host a website, many people use outside services that provide hosting servers for a website
* Frequently result in directory traversal
* Takes advantage of a vulnerability so that a user can move from root directory to other restricted directories

Cross-Site Scripting (XSS)
* Attacker tricks valid website into injecting a malicious script to a user's browser
* Sites which do not validate user input can be exploited for XSS attacks
* Most common injection attack- SQL Injection (Structured Query Language) inserts statements to a data server
* Ex: Putting script into a username box to force application to execute it
* Ex: Writing script into a comment box that is publicly displayed
* By entering crafted SQL statements as user input, information can be extracted or manipulated

![exploits_of_a_mom](https://github.com/user-attachments/assets/17e5abc7-11a8-40ed-b298-aefcf94ff429)

If a website responds with ex: "Username exists but password was wrong", it provides info to potential attackers. Don't do that.

---
Protecting Endpoints

Data Sanitization
* Input only accepts valid input
* Ex: Field asking for a phone number should only accept numbers, no letters or symbols

Antivirus (AV): Software that can examine a computer for file-based viruses and delete them automatically

Secure Cookies: Sent to website with encrypted request over secure HTTPS protocol

Host Intrusion Detection System (HIDS): Software-based application that runs on endpoint and can detect if an attack occurs and notifies admins

Host Intrusion Prevention System (HIPS): See above, but also tries to prevent it rather than just notifying

Endpoint Detection and Response (EDR): Can aggregate data to detect anomalies

Hardening Endpoints:
* Involves patch management and OS protections
* Patch management software automatically administrates patches to devices at staggered times to prevent choking bandwidth
* Updates a computer on the network whenever it boots up
* * Windows Server Update System (WSUS) does this
* Also enables rollback in the event of a faulty / incompatible update
* Protections at the OS include the following:
* * Disabling unnecessary ports and protocols
* * Application allow list
* * Sandboxing- a "container" in which applications can be safely tested
