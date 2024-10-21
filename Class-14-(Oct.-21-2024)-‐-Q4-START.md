On-Path Attacks: Threat actor is in the middle of two party's communication
* Man In The Middle Attacks
* * MITM involves eavesdropping or impersonating one of the two parties
* * Attacker intercepts and then decrypts the packets being sent
* Man In The Browser Attacks
* * MITB intercepts communication via the browser, often with malicious browser extensions
* * Eavesdrops all info entered into browser

---

Domain Name System (DNS) attacks
* Involves silently replacing the IP in a DNS call so that the user is unknowingly redirected to a different website
* DNS Poisoning: Attacker will redirect the local host to a DNS server under their control
* DNS Hijacking: Attacker infects an outside DNS server with IPs that point to malicious sites

![image](https://github.com/user-attachments/assets/d503cc13-cc6a-482d-934d-07ed2632d95a)

Pictured: DNS poisoning

---

Malicious Coding and Scripting attacks


Powershell vs Cmd
* Cmd is 'brainless'
* Powershell can use cmdlet scripts to automate various things
* * Powershell can be used by attackers to inject malicious code without first storing it on the hard disk

Visual Basic for Applications (VBA) is an event-driven language
* VBA allows devs and users to automate processes, often through the use of macros
* Macros can be an attack vector

Python
* When using python, make sure to:
* * Use latest version
* * Stay up to date on vulnerabilities
* * Sanitize string inputs
* * Download only vetted libraries

Bash
* Commonly used for linux / unix