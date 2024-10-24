MAC Spoofing
* MAC Cloning
* * Attacker finds a valid MAC address of a device connected to your system, and assigns it to their system.
* * This can allow them to impersonate that device, potentially gaining certain permissions
* * * DHCP servers issue IPs based on MAC, so if a device clones a MAC, the DHCP will assign it an already existing IP.
* * * * This can cause IP conflict.
* MAC Flooding
* * Attacker overflows a switch with Ethernet packets that each have a different spoofed MAC address

---

Monitoring Activities
* Scanning
* * Ongoing automated monitoring of a system
* Reporting
* * Generating documentation on the results of monitoring activities
* Quarantine
* * Isolating compromised systems
* Alerting
* * Notifying operators about IoCs and IoAs
* Alert Tuning
* * Tweaking the alert function to weed out false positives and false negatives
* Archiving
* * Storing reports

---

Tools for monitoring
* Wireshark
* Tcpdump
* Tcpreplay
* Flow analysis
* NetFlow
* Log Aggregation
* * Aggregates logs from different sources
* Data Loss Prevention (DLP)
* Simple Network Management Protocol (SNMP)
* * Used to  remotely monitor, manage, configure devices on the network
* * SNMP Trap is a PDU that alerts the manager about notable events on the device
* Security Content Automation Protocols (SCAP)
* * Helps automate vulnerability management and determine whether the enterprise is compliant with required policies
* Security Information and Event Management (SEIM)
* * Consolidates real-time monitoring and management, helps with analysis and reporting
* * Consists of:
* * * Aggregation
* * * Correlation
* * * Automated Alerts and Triggers
* * * Time Synchronization
* * * Event Duplication and Logs
* Security Orchestration, Automation, and Response (SOAR)
* Similar to SEIM, aggregates alerts and alarms

---

Email Threats
* Malicious Payload
* Embedded Links
* Impersonation
* Forwarding