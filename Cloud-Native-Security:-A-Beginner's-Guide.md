![](https://cdn.pixabay.com/photo/2018/05/13/12/53/network-3396348_960_720.jpg)

## What Is Cloud Native?
The original definition of cloud-native development claimed that any software built for the cloud is cloud-native. This definition was good for the beginning but required further specification. Organizations like the Cloud Native Computing Foundation (CNCF) started creating industry standards for cloud-native development, and expanded the definition to include basic criteria.

CNCF has identified three tools that form the basis of cloud native: containers, dynamic orchestration, and microservice architecture. Containers allow you to deploy software in the cloud, dynamic orchestration helps place containers in the cloud, and can optimize resources in a microservices architecture.
## Cloud Native Security Challenges
Cloud native applications have their distinct advantages, but also present significant security challenges. Here are some of the most common [cloud native security](https://www.aquasec.com/aqua-cloud-native-security-platform/) challenges you might encounter:

* **A larger space and number of resources to secure**—infrastructure and DevOps teams run cloud-native applications using a complex stack of technologies required for the deployment of microservices, including Kubernetes, containers, and serverless capabilities. This technology stack increases the number of entities that need to be protected in the production environment and application lifecycle.
* **Dynamic environments**—public and private cloud environments are continuously evolving due to today’s rapid development cycles. Many enterprises are deploying software on a weekly or even daily basis. This type of rapidly changing environment can limit the ability to secure deployments without slowing down the release cycle.
* **Architectures are diverse, spanning multi-cloud and hybrid-cloud environments**—enterprises leverage a wide range of architectures, creating a continuously changing mix of cloud services and models. This complexity needs to be accounted for when securing the entire infrastructure. Often this requires identifying and fixing security gaps, to prevent security breaches.
## A Security Model for Containerized Cloud-Native Applications
This security model follows a widely used framework, called "Depth in Defense". The main goal is to use an overlap of multiple perimeter defenses. This should help ensure the organization is covered when responding to a wide variety of threats.

### Cloud
The key to ensuring the security of your cloud lies in understanding how your chosen cloud vendor operates. This means that you need to pay close attention to terms specified, and learn basic concepts such as “[shared responsibility](https://aws.amazon.com/compliance/shared-responsibility-model/)”. 

Most cloud vendors operate under the “shared responsibility” model, which means the vendor is responsible for security of the cloud infrastructure, but cloud users are responsible for securing their own workloads and anything they keep in the cloud, including clusters and microservices. 
### Cluster
Securing clusters is a unique endeavour with its own set of challenges. Below are a few common challenges, some of which are unique to cluster security while others should be practiced by anyone using the cloud.

**RBAC**

Kubernetes provides role-based access control (RBAC) capabilities. Features such as ClusterRoles and ClusterRoleBindings enable you to control and manage access to Kubernetes resources. This can potentially help prevent unauthorized access by malicious actors.

**PodSecurityPolicies**

PodSecurityPolicies let you define how pods should run on nodes. This is useful if you do not want your pod to run as root on Linux or if you want to prevent a pod from mapping a particular hostPath. This helps ensure that Kubernetes can launch only pods that comply with these policies.

**Secret management**

Today’s Kubernetes secrets have undergone major improvements. However, there is still room for growth when it comes to encryption of data at-rest. You should make sure your data is encrypted, and that includes secrets. 

That means specifying that secrets only get decrypted when a pod requires access. Otherwise, secretes at-rest should remain encrypted. This may sound simple but this policy is not always defined by cloud providers or by default configurations. 
### Container
Container security is similar to virtual machine security. This is because a container is essentially a [miniature VM](https://docs.microsoft.com/en-us/virtualization/windowscontainers/about/containers-vs-vm). The most important elements in container security are management of vulnerabilities, binary files, and capabilities. You must have tight control over the processes an application can invoke and its operating system dependencies. 

By gaining control over these elements, you can ensure:
* Operating systems and applications are patched for vulnerabilities (there are many automated tools available to scan containers for vulnerabilities)
* Only the binaries absolutely necessary to run their application exist on the container
* No sensitive capabilities can be performed by those binaries
### Code
Secure coding standards are always a good idea, but are not a solution for cloud native, because there are too many languages and libraries to consider. If you are already using statically compiled language, you are in the right direction. Interpreted languages are more vulnerable to attack because the source code must be executed in a production environment, making it vulnerable to attackers. 

To mitigate these threats, use the same measures we suggested for containers - identify dependencies, and remove those that are not a must for the code to run. Scan for vulnerabilities, and ensure code does not have permission to do more than its intended functionality.
## A Security Model for Serverless Cloud-Native Applications
### Implement Perimeter Security at the Function Level
Cloud-native applications development splits applications into smaller and callable components, while using event triggers from different sources like message queues, storage, databases, etc.. This means attackers get more targets and attack vectors to exploit. 

The most basic security measure you should take is ensuring that Web API and Application Protection ([WAAP](https://securityboulevard.com/2019/05/cloud-waaps-are-the-future-of-application-security-but-what-does-that-mean/)) services are set up to meet the complexity of next-generation requirements. Additionally, you should also implement perimeter security at the functional level, and pay special attention to functions triggered by different sources.
### Craft Minimal Roles for Each Function
You need to configure roles for each interaction between cloud native resources. Consider also assigning unique permissions for each serverless function, to better secure your resources. This can help you turn simple IAM functionality into an AppSec tool. To ensure coverage, you should craft the suitable minimal role for each function, ensure functions are executed with the minimal set of privileges.
### Secure Application Dependencies
Most functions contain dependencies from npm (Node.js), PyPI (Python), Maven (Java), or other repositories. To protect application dependencies, you need access to good databases and automation tools. Continuously running these solutions can help prevent the exploitation of vulnerable packages and provide alerts when issues are made public.
### Make Security is Everyone’s Responsibility
It’s important to foster close relationships between developers, DevOps and AppSec teams. The key to good relationships often lies in creating and preserving a balance between all parties involved. For example, in a DevOps and AppSec collaboration, this might mean ensuring that while developers are not solely responsible for security, they are still expected to write secure code.

If there is a gap between team members, cross-site teams, and any collaborators, it’s critical to bridge the gap as soon as it occurs. Today’s development cycles are built for agile collaboration, and that means creating a culture that takes into account all roles and responsibilities, whether it is owned by one or more.
## Conclusion
There is a wide range of techniques you can implement to ensure the security of cloud-native applications. Some you can choose from according to the type of cloud vendor and resources, while others should be adopted in any environment. This article provides key security aspects that should be covered for each cloud-native application, and should be expended on to ensure customized measures suitable for each deployment.
