![https://pixabay.com/illustrations/lock-padlock-access-security-3216823/](https://cdn.pixabay.com/photo/2018/03/11/13/45/lock-3216823_960_720.jpg)

Gartner research predicts that through 2025, [99%](https://www.gartner.com/smarterwithgartner/is-the-cloud-secure/) of cloud security incidents will be due to cloud customer error. Many of these errors occur due to confusion regarding who is responsible for security in the cloud. 

In this article, you’ll learn about shared security responsibility in the cloud and what cloud services are available to help you secure your systems. You’ll also learn some considerations for ensuring that your cloud configurations are as secure as possible.

## What Is Shared Security Responsibility?
The shared security responsibility model defines which aspects of cloud security are managed by customers vs vendors. All cloud providers use shared responsibility models. The specific breakdown of responsibilities depends on which services and vendors you’re using. 

In general, shared security aligns with the following breakdown:
<i></i> | Cloud Customer| Cloud Vendor
--- | --- | ---
**Software as a Service (SaaS)** | Endpoints, data | hardware, storage, network, virtualization, operating system, middleware, applications
**Platform as a Service (PaaS)** | Endpoints, data, applications | hardware, storage, network, virtualization, operating system, middleware
**Infrastructure as a Service (IaaS)** | Endpoints, data, applications, operating system, middleware | hardware, storage, network, virtualization

Cloud vendors typically supply services for the security aspects that fall under your responsibility. These services can either be free or include an additional charge. Often, vendor-provided services can be used across your cloud implementation and require little to no integration work from you. 

Below are some of the security services offered by the three major cloud vendors:
<i></i> | AWS| Azure| GCP
--- | --- | --- | ---
**Security Management** | AWS Security Hub| Azure Security Center |Cloud Security Command Center
**Identity and Access Management (IAM)** | AWS IAM, Secrets Manager, Amazon Cognito | Active Directory, Role-Based Access Control, Multi-Factor Authentication | Cloud IAM, Managed Active Directory, Cloud Identity
**Key Management** | AWS KMS | Azure Key Vault | Cloud KMS
**Network Access** | VPC, Web Application Firewall | VPN Gateway, Web Application Firewall | VPC, Cloud Armor, G Suite Device Management
**Monitoring** | GuardDuty, CloudWatch | Azure Monitor, Application Insights | Cloud Asset Inventory, Event Threat Detection
**Logging** | CloudWatch Logs, CloudTrail | Log Analytics, Security Event Logs | Cloud Audit Logs, Backstory
**Backup and Disaster Recovery** | CloudEndure, AWS Backup | [Azure Backup](https://cloud.netapp.com/blog/5-considerations-before-you-backup-on-azure), Azure Site Recovery | Must be done manually

## Considerations for Managing Shared Security
The best way to secure your cloud is to include security configuration planning into your cloud migration strategy. While planning, refer to any best practices listed in your cloud vendor’s documentation. These best practices will often provide you with specific configurations to use. Regardless of your vendor, you should also keep the following considerations in mind.

**Encryption**

All three cloud vendors provide automatic at-rest encryption for their services. Some services also provide either automatic or configurable in-transit encryption. You are responsible for ensuring that encryption is enabled as well as for configuring key management services.

Make sure you are using both at-rest and in-transit encryption for all data transfers. This includes cloud services and data center regions. You may need to use third-party services for this if the cloud services you’re using don’t provide it.

For [encryption key management](https://www.wired.com/insights/2012/08/encryption-key-management/), all major cloud vendors enable you to use both vendor and self-managed keys. With vendor managed keys, the service can often automatically rotate keys for you, safeguarding your encryption. 

With self-managed keys, you have more control over exactly who can decrypt your data. You can also use the same keys for third-party and cloud services. If you are using external services for in-transit encryption, self-managed is a better option.

**Access Controls**

You are responsible for configuring all of the access controls in your cloud systems. You, unfortunately, cannot control how cloud vendor administrators access your data but you can control any other access.

When configuring access privileges, tie privileges to roles, not individual users. With role-based access, it is easier to ensure that privilege granting is uniform. You can also more quickly update role-based privileges than individual ones. 

When choosing what access to grant, use the principle of least privilege. This principle states that you should only grant the minimal access needed. Minimal access limits the damage that attackers can cause with compromised credentials or hijacked services.

**Serverless Functions**

For traditional applications, hosted in an instance or virtual machines, the customer is entirely responsible for security. With serverless functions, however, you have only supplied the code to be run. You cannot configure the settings of operating systems or infrastructures as you can with hosted applications. These aspects are up to the cloud vendor.

To secure serverless functions, you need to account for the content of your code, the way data is stored and accessed, and what access you allow to the serverless service or the function itself. Verify that the code for your functions is secure. You can do this by limiting the number of dependencies you include in scripts and following [secure coding practices](https://snyk.io/blog/10-serverless-security-best-practices/). 

Using the previously mentioned access controls, limit access to the serverless service, your functions themselves, and the data created or stored by functions. Only you should be able to access or modify your functions or when or how functions run. Any data that is used or created, unless meant to be public, should be transferred and stored securely. 

## Conclusion
It is vital to understand and apply your cloud vendor’s shared responsibility model to protect your data and systems. Clouds can be more secure than on-premise systems but only if you configure them correctly. Hopefully, this article helped you understand the shared security responsibility model and provided you with some services and considerations you can use to ensure your data stays safe. 


















