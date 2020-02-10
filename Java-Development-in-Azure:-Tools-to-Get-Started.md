![](https://cdn.pixabay.com/photo/2015/09/05/23/28/coding-926242_960_720.jpg)

Java is the backbone of many applications and services due to its flexibility, and open-source nature. This popularity makes working with Java applications a key skill for many developers. It also means that cloud providers need to provide robust support for Java developers who wish to work on cloud-native apps and services. 

Azure understands the need for Java support and includes many options and tools for developers. In this article, you’ll learn some basics of using Java in Azure. You’ll also be introduced to some tools that can help you develop applications quickly and easily.

## Java in Azure
Java development in Azure is well supported and enables you to take advantage of most Azure services. To assist developers, Azure has provided [documentation](https://docs.microsoft.com/en-us/azure/java/?WT.mc_id=jonathangiles.net-blog-jogiles&view=azure-java-stable), including several getting started tutorials. To get started using Java in Azure, you need to understand what host services, runtimes, and integrations you can use. 

**Host Services**

You can use Java applications and functions in Azure via:

* **App Service**—enables you to build and host web apps, RESTful APIs, and mobile backends.
* **Serverless Functions**—enables you to run scripts and functions on demand from managed servers.
* **Azure Kubernetes Service (AKS)**—a fully managed service that enables you to deploy and manage containerized applications.
* **Virtual Machines**—enables you to run workloads and deploy applications in the cloud.

**Runtimes**

The preferred Java runtime for Azure and Azure Stack is provided through Azul Zulu. Azul Zulu offers a collection of OpenJDK builds that are compatible with Java 7 and above. These builds are free to use for Java apps in Azure, Azure Stack, and Microsoft SQL Server. You can use other runtimes but only Azul Zulu is offered with free maintenance and support from Azure.

**Service Integrations**

You can integrate Java applications with most other Azure services. This includes native services as well as supported third-party services, such as [Azure file storage services](https://cloud.netapp.com/azure-netapp-files). Integration can be accomplished via API, plugin, or SDK.

## Development Tools You Can Use
Azure provides a variety of development tools to help you easily integrate your existing processes and tooling. 

### Software Development Kits (SDKs)
The Azure [Java SDK](https://azure.github.io/azure-sdk-for-java/core.html) is a collection of libraries you can use to integrate and manage Azure services with your Java applications. The latest release is from January 2020. Java 8 or above is required to use the newest release.
The included libraries contain features and functionality for working with:
* App configuration
* Application Insights
* Authorization
* Batching
* Cognitive Services
* Core
* Cosmos DB
* Event Grid and Event Hubs
* Identity and Key Vault management
* Log Analytics
* Media Services
* Service Bus
* Storage
* Text Analytics

### Plugins
Azure has created plugins for the most commonly used tools. All of these plugins are freely available. 

**Maven**

Maven is an open-source project management and comprehension tool you can use to manage builds, reporting, and documentation. 

You can include the Maven plug-in using:

```
<plugin>
    <groupId>com.microsoft.azure</groupId>
    <artifactId>azure—[service]-maven-plugin</artifactId>
    <version>[version]</version>
</plugin>
```

Plugin details can be found in the table below:

**Service** | **System Requirements** | **Use Cases**
  ---| --- | ---
*webapp* | JDK 1.8 or above, Maven 3.0 or above | Configuration and deployment of applications for Linux, Windows, and containers |
*functions* | JDK 1.8, Maven 3.0 or above, .Net Core SDK Latest version, Azure Functions Core Tools 2.0 or above | Packaging, adding, running, and deploying functions |
*spring-cloud* | JDK 1.8, Maven 3.0 | Configuration and deployment of microservices |
General Azure services | JDK 1.8, Maven 3.0 | Authentication |

**Eclipse**

Eclipse is an Integrated Development Environment (IDE) platform that provides a package for Java. The Java package includes a Java IDE, a Git client, and an XML editor. It can be integrated with the Mylyn, Maven, and Gradle frameworks.

This plugin enables you to create, develop, configure, test, and deploy web apps to Azure from Eclipse. It includes all key Azure service API clients, including Azure Management SDK, Application Insights SDK, Storage SDK, and JDBC. 

The Eclipse plugin includes functionality for deploying on any application server and enabling automated telemetry via Application Insights. You can use it with Eclipse version 4.6 and above.

The easiest way to include this plugin is via the Eclipse marketplace. Select the **Help** dropdown in Eclipse, followed by **Eclipse Marketplace**. Search for **Azure Toolkit for Eclipse** and select **Install**.

**IntelliJ IDEA**

IntelliJ IDEA is an IDE, written in Java. It includes features for code completion, navigation, refactoring, and linting. Linting is a process that analyzes code for potential errors. You can use IntelliJ in combination with a variety of frameworks, including Android, Gradle, and Maven.

This plugin enables you to create, develop, configure, test, and deploy Java web apps to Azure from IntelliJ. It offers support for Azure Web App, Container, Explorer, HDInsight, and SQL Server Big Data Cluster. You can use this plugin with IntelliJ version 14.1—2016.2.5 and above.

You can include this plugin via IntelliJ **Settings**. Select **Plugins**, followed by **Browse repositories**, and then select the **Azure Toolkit for IntelliJ**.

### Spring
Spring is an open-source framework you can use to speed the development of Java applications. It includes modules for data access and integration, aspect-oriented programming, instrumentation, testing, containerization, and web development. 

**Azure Spring Cloud**

Spring Cloud enables you to deploy Spring Boot-based microservice applications with zero changes. It manages the application lifecycle with features for monitoring, diagnostics, configuration management, service discovery, and blue-green deployments. Spring Cloud can be integrated with other Azure services, including monitoring, storage, and databases.

Currently, Spring Cloud is in public preview and should not be used for production until officially released. The estimated release is early 2020.

**Spring Intializer**

Spring Initializer is a web application you can use to generate a Spring Boot project structure. There are several Spring Boot starters you can use with Spring Initializer. Starters are pre-defined dependency descriptions you can include in your application code. 

Available starters are:
 
* **Azure Support**—supports auto-configuration of Azure services, including Service Bus and Cosmos DB.
* **Azure Active Directory**—integrates Spring Security with Active Directory for authentication services.
* **Azure Key Vault**—provides value annotation support for integration with Key Vault Secrets. Value annotation enables you to assign default values to variables and arguments.
* **Azure Storage**—provides integration support for storage services.

## Conclusion
Hopefully, this article gave you a better idea of the basics of Java development in Azure. Knowing what tools are available to you should make your development processes faster and easier. If you’re ready to try out these tools, you can try [creating](https://docs.microsoft.com/en-us/azure/app-service/app-service-web-get-started-java) an App Service to get a better idea of the Java deployment process in Azure.





