Vulnerability Scanning

Some challenges:
* Volume of scan data
* * If you're scanning an entire network, that's a lot of data
* Identification of vulnerabilities
* Technical limitations
* Remediations

What should be scanned:
* Before: important to know the value of specific data
* Data should be grouped for similar protections
* * Confidential, private, sensitive, critical, public, restricted
* Once data has been identified, its value can be determined, and the type and frequency of vulnerability scan can be calculated

Scanning Decisions:
* Network: Can id possible attacks / vulnerabilities on wired networks
* Endpoint: Can locate / id vulnerabilities in servers, workstations, other endpoints / provide visibility into the config settings / patch history
* Wireless Network: Can id rouge access points
* Database: Can id weakpoints in a database
* Application: Can id vulnerabilities / odd config in web apps

Types of Scans
* Active / Passive:
* * Active: Sends test traffic to network and monitors response of endpoints
* * Passive: Listens for normal traffic to learn needed info
* Credentialed / Non-Credentialed
* * Credentialed: Valid authentication credentials are supplied to the scanner to mimic the work of a threat actor who possesses these credentials 
* * Non-Credentialed: Doesn't do that

When should it be scanned:
* Spread out scans at specific times
* Move the scans to off hours; nights / weekends
* Specific regulations can dictate how frequently a scan must be performed
* Organization's tolerance for exposure to a vulnerability is known as a risk appetite
* * Systems with low risk appetite may be scanned more frequently

---

Agent-Based Scanning:
* Agents are programs installed on devices that report to a manager

---

Sources of Threat Intelligence
* Threat Intel is data that is collected, processed, and analyzed to understand a threat actor's motive, target, and behaviors
* Some threat intel data is owned by an entity and not open to outsiders
* Some large enterprises hire security researchers / offer bug bounties