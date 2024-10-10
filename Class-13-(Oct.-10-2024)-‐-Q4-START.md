Securing Passwords
* Default Passwords should be changed
* Password Reuse should be prohibited
* Password Expiration should not be utilized
* Password age should be set to at least 1
* Provisioning (Initially setting up user accounts) should include policies that address best password practices
* De-provisioning should have policies such as suspending accounts when an employee leaves an organization

Secure Authentication Technologies
* Single Sign-On
* * Identity management using a single auth credit across multiple networks / accounts'
* * Federation (Sometimes call federated identity management or FIM) is when networks are owned by multiple organizations

* Security Assertion Markup Language (SAML) is an XML standard that allows secure web domains to exchange user auth data
* * Allows user's login credentials to be stored with a single identity provider instead of being stored on each web service provider's server
* Lightweight Directory Access Protocol (LDAP) makes it possible for almost any application to obtain directory info

* OAuth
* OpenID
* Shibboleth

---

Access Control Schemes
* ACS is a predefined framework that determines which users can access what data and how they can use that data (Read / Write / Execute (RWX) )
* Windows uses DAC (Discretionary Access Control)
* * Full Control / Modify / Read & Execute / Read / Write / Special Permissions
* You can assign users to a group and set perms for that group

Mandary Access Control (MAC) assigns users access control strictly according to the custodian's desires
* 2 Key Elements:
* * Labels - Every entity is assigned a classification label
* * Levels - A hierarchy based on the labels used for objects and subjects
* Windows uses Mandatory Integrity Control (MIC) that insures data integrity by controlling access using a security identifier (SID)
* End user cannoy set controls

Role-Based Access Control (RBA)
* Assigns perms to specific roles in org and then users are assigned to the roles
* Most 'real-world' approach

Rule-Based Access Control
* Dynamically assigns roles to subjects based on a set of rules defined by the custodian
* Used for managing user access to one or more systems

Attribute-Based Access Control (ABAC)
* Uses policies that can combine attributes
* More flexible

Access Control Lists (ACLs)
* Set of perms that is attached to obj
* * List specifies who is allowed to access and object and what operations they can perform on it
* ACLs provide filesystem permissions for protecting files managed by the OS
* Some disadvantages of ACLs includes inefficiency and difficulty to manage in an enterprise setting