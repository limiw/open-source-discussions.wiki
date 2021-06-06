# Video APIs: A DevSecOps Guide
![Video API](https://cdn.pixabay.com/photo/2016/09/21/11/31/youtube-1684601_960_720.png)

Source: [Pixabay](https://pixabay.com/vectors/youtube-website-page-layout-1684601/)

Video APIs are increasingly used for mission critical operations at many types of organizations. Like other APIs, they are vulnerable to a wide range of security threats. In this article, I’ll explain [the basics of video APIs](https://cloudinary.com/video_api), and how to implement a DevSecOps-oriented [information security process](https://www.exabeam.com/information-security/information-security/) to secure them from development to deployment in production.
## What Is a Video API?
Video APIs provide access to reliable server infrastructure required for real-time video collaboration. It can meet a wide range of needs, from small streamers to large-scale televised events. With a Video API, you can implement a full video experience on a mobile application or website, without worrying about uploading, syncing, hosting and delivering video content. 
## Video API Use Cases
### Video Streaming
A video streaming API provides three core services. It encodes and compresses videos, converting them to a suitable format for streaming over the Internet. It stores large volumes of video content in a managed environment. And it helps you deliver videos over the Internet, typically optimizing delivery using a CDN.
### Video on Demand (VOD)
Video APIs that provide VOD capabilities help you deliver video content to users, with the ability to protect videos and make them private, add subtitles to enable viewers from more geographical locations to consume the content, and divide videos into chapters to organize them and allow viewers to easily access the parts they want to see.
### Analytics
Video analytics is important in determining what video content you display to your users. You can use analytics to create a personalized content experience for your viewers. If you know that your viewers like videos on a particular topic, you can recommend other videos with that topic on their next visit. 

Some of the performance data provided by the video API for analysis are session information by viewer, events that occurred during each session, such as duration of play, rewind, and pause position, which videos users watched during the session, and how many times videos played.
## API Security Threats
There are several common API security threats:

* **Broken object level authorization**—APIs, usually by design, are exposed to endpoints handling object identifiers. This creates a wide attack surface. You should use object level authorization checks in every function that employs user input to access data sources.
* **Broken user authentication**—when an authentication mechanism is misconfigured, threat actors can compromise authentication tokens or exploit flaws. The actor can then use these vulnerabilities to assume the identities of users. 
* **Excessive data exposure**—developers often expose all object properties without accounting for security concerns. In this case, clients are trusted to perform data filtering before it is displayed to the user.
* **Lack of resources and rate limiting**—APIs do not always impose restrictions on the number or size of resources that clients or users can request. This is highly dangerous, because it can critically impact the performance of the API server. It can also lead to Denial of Service (DoS) attacks.
* **Broken function level authorization**—threat actors can exploit authorization flaws to gain access into the resources of authorized users, including administrators. Authorization flaws are often a result of misconfigured access control policies.
* **Mass assignment**—often the result of misconfigurations, such as binding data provided by clients (JSON) to data models without properly setting up properties for filtering. This can allow threat actors to modify object properties. 
* **Security misconfigurations**—can occur as a result of poorly secured default configurations, ad-hoc or incomplete configurations, misconfigured HTTP headers and unnecessary HTTP methods, verbose error messages that contain sensitive information, and more.
* **Injection flaws**—can occur when malicious code or script is sent to an interpreter as part of a query or a command, and the API does not sanitize user inputs. The malicious data can then trick the interpreter into executing unauthorized commands or providing unauthorized access to data.
* **Insufficient logging and monitoring**—as well as ineffective or missing integration with incident response, can allow threat actors to continue their attack on systems and maintain persistence. It can also allow them to pivot to more systems, and cause damage to data by modifying, extracting, or destroying the data. 
## API Security Best Practices
You can secure your video APIs by implementing several best practices and technologies, including vulnerability scanners, threat modeling, OAuth, data encryption, and zero-trust.
### Identify Vulnerabilities
In order to effectively secure video APIs, you need to identify the non-secured components of the API lifecycle. To identify vulnerabilities, you need to consider APIs as software artifacts that span across an entire lifecycle, which require continuous monitoring and maintenance. As you learn about vulnerable artifacts, you should retire or patch them.

Pay special attention to vulnerabilities in cloud storage. Video is commonly stored in storage services that can be accessible from the public Internet. Ensure that all storage buckets are secured with strong authentication, and monitored to ensure you are alerted about any anomalies.
### Adopt a Zero-Trust Philosophy
The perimeter security model creates distinct borders around the network, separating the trusted inside components from untrustworthy outside components. This traditional model is now considered old fashioned, because today’s networks need to establish complex connectivity with distributed systems and endpoints are distributed and may be located outside the network perimeter. 

[A zero-trust security model](https://www.hysolate.com/learn/zero-trust/zero-trust-security/) shifts the focus from locations to endpoints, which can be users, assets, resources, devices, and more. The goal of this model is to enable the network to connect with a wide variety of endpoints, while continuously verifying their identity to ensure the network and its components remain secure. 
### Develop a Threat Model
You can employ threat models to identify and evaluate risks, as a preventive measure. Ideally, you should create a continuous cycle of threat modelling, which includes assessment, mitigation, and prevention of application vulnerabilities. This can be a highly efficient process, if implemented using automated tools.
### Leverage OAuth
OAuth is a token-based authorization framework. OAuth uses tokens to let third-party services gain access to information without exposing any user credentials. Prefer to use video APIs that support OAuth or equivalent strong authentication methods.
### Encrypt Communications
Encryption is considered a must-have security measure for communication with Internet services, and video services are no exception. There is a wide range of techniques and technologies that enable data encryption. The most commonly used encryption method for data in transit is the Transport Layer Security (TLS). To ensure only authorized users can decrypt and modify data, you should also require signatures.
## Conclusion
In this article I explained the basics of video APIs and presented several best practices for securing your video APIs in line with a DevSecOps mentality:

1. Continuously identify vulnerabilities
1. Develop a threat model
1. Leverage OAuth
1. Encrypt communications
1. Adopt a zero-trust philosophy

I hope this will be of help as you transition video APIs to a secure operating model.
