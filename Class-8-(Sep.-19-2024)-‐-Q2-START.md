Quizzes are less quizzes, more riddles / puzzles. Try to figure out what keyword the question wants.

---

Endpoint devices: Computers / servers / tablets / etc

---

Malware types:

Kidnap:
* Blocking Ransomware: Blocks user from using endpoint device in normal fashion
* Locking Ransomware: Encrypts some or all files on a device

Eavesdrop:
* Spyware: Silently gives attacker info
* * Keylogger: Silently keeps track of all inputs from keyboard, sends it to owner
* * Hardware Keylogger: Physical device attached to USB, keeps track of all inputs that flow through it

Masquerade:
* Trojan: Executable program that disguises itself as something benign
* Remote Access Trojan (RAT): Trojan that gives attacker remote control over the device

Launch:
* Virus: Malicious program that replicates itself and spreads to other computers
* * File-less Virus: Code is directly loaded into RAM
* Worm: Malicious program that uses the network to replicate (sometimes called a Network Virus)
* Bloatware: Software installed on device without user requesting it
* * Not always malicious, sometimes preinstalled
* Bot: Turns computer into a bot / zombie, connects it up to a botnet. Botnets are often used for DDoS

Sidestep:
* Logic Bomb: A script that is typically added to legitimate programs. Lies dormant until certain date / certain logic algorithm activates it. Starts messing with the system.
* Rootkit: Hides presence of self and other malware, by accessing "lower layers" of OS to make modifications
* Backdoor: Gives access to a device / program / service that bypasses normal security restrictions

---

Indicator of Attack (IoA)

IoAs are not Indicator of Compromise (IoC). IoAs are not foolproof.

* Account Lockout: Cannot access account
* Concurrent Session Usage: Legitimate user and unknown user are both logged into the same account
* Blocked Content: Data is no longer accessible
* Impossible Travel: Accessing resource in a way that is not physically possible; i.e user checks in from New York, then LA 5 minutes later
* Resource consumption: Unusual resource consumption
* Resource inaccessibility: Resources are no longer accessible
* Out-of-cycle logging: Log records do not correspond to actual events that have occurred
* Published / documented: Evidence from external sources
* Missing logs: Missing logs