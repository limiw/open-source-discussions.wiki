![honeypot diagram](https://upload.wikimedia.org/wikipedia/commons/7/76/Honeypot_diagram.jpg)

In September 2019 alone, [531 million records](https://www.itgovernance.co.uk/blog/list-of-data-breaches-and-cyber-attacks-in-september-2019-531-million-records-leaked) were leaked due to cybercriminal activity. As new security technologies become available, hackers quickly find ways around them. It’s no surprise, then, that businesses are turning to those with hacking experience, such as “white hat” hackers. 

Relying on potential attackers to be caught by bug bounty programs isn’t the only solution to gaining insider information. Honeypots are another way of learning about attackers. With a honeypot, you can collect valuable security insights and minimize the damage an attacker might cause.
## What Is a Honeypot?
A honeypot is a tool used to lure and trap attackers. It can be used against internal or external threats. The idea behind a honeypot is that it contains data or systems that are tempting enough to draw an attacker’s attention and distract them from real assets. A honeypot often contains bait in the form of “vulnerable” systems or “poorly” encrypted password files. Honeypots are often part of solutions that use [deception technology](https://www.cynet.com/platform/threat-protection/deception/) to restrict attackers and minimize the damage they might cause.

Honeypots can be as simple as a single file or as complex as an entire network environment, which is known as a honeynet. These traps are often placed in a network’s Demilitarized Zone (DMZ), where open connections to other networks and the Internet are available. 

The term demilitarized refers to the lack of strict protections, such as blocked ports, that these zones use. DMZs are isolated from the rest of a network, to moderate the risks created by open connections. DMZs are where you typically place mail and web servers for a network.

Honeypots can be used by both security researchers and professionals, such as IT teams. Once an attacker has accessed a trap, whoever deployed the honeypot can monitor the attackers activity. 

By analyzing the actions an attacker takes, security teams can gain information useful for securing vulnerabilities. They can also use this information to develop new security technologies. Researchers can use data to investigate currently used hacking techniques, tools, and what terminology hackers are using.
## Types of Honeypots
There are two main types of honeypots.

**1. Low Interaction**
Low interaction honeypots are mostly static environments that give limited access to an operating system or other basic features. These tools only contain enough functionality to initially deceive attackers. Attackers expose these traps easily if they attempt to probe past the surface of the supposed system. 

The benefit of this type of honeypot is that it is easy to deploy and only requires a small number of resources. The downside is that it cannot capture complex attacks, like zero-day exploits. Low interaction honeypots are good for alerting security teams to breaches. Teams can also use these honeypots as signals to attackers that they are being monitored.

**2. High Interaction**
High interaction honeypots use virtual machines to duplicate realistic systems in isolated environments. These tools enable the collection of data on most types of attacks because they are fully functional systems. The downside of this type of honeypot is that it can be complex to set up and use a significant amount of resources. 
## Tips for Creating an Effective Honeypot
When creating a honeypot, you can either make one from scratch or you can use one that’s [already been created](https://github.com/paralax/awesome-honeypots). If you lack the time and expertise required for manually creating honeypots, you can also consider adopting a deception technology solution that incorporates honeypot technology. Whichever methods you choose, consider the tips below, to ensure that the honeypot you’re using is effective.

**1. Environment**
Whenever possible you should use an isolated virtual machine. This will allow you to create a realistic honeypot while consuming fewer resources. Placing it in a sandboxed environment can help ensure that any damage done is contained. If you must place your honeypot on a real server make sure to configure it with an administrator account that does not have access to vital, live systems.

Any honeypot you create should only contain dummy data and use different passwords than what you use for your live system. The point is to create a device/server/etc. that no one needs to access legitimately. Doing this effectively eliminates false positives and ensures that access attempts are not mistaken for benign activity.

When configuring your honeypot, it’s important to make the security believable but not impenetrable. If it is too easy to access or the configuration is not convincing, attackers can easily identify it as a trap. If it is too difficult to access, attackers may bypass it for easier targets.

**2. Access**
When deploying your honeypot, make sure to restrict access to the honeypot environment only. If you are using high interaction honeypots, you should use microsegmentation to keep your system secure. Microsegmentation is an architecture in which secure zones are created to isolate workloads and processes. This architecture limits access between zones and can prevent lateral movement should an attacker try to move from your trap. 

You need to be selective with which ports you leave open. For example, leaving all ports open will make your trap too obvious. Consider what communication needs to come in and what needs to go out. You can also use connection or bandwidth throttling to control traffic.

**3. Logging**
Logging is key to monitoring your honeypot and gaining valuable data on your attacker’s activity and methods. You should log login attempts, application events, and file access events. If you are using a Windows environment, you can use shadow copy services to see what changes an attacker makes to files. 

An issue to consider with logging is that it happens inside the honeypot environment. This means that an attacker can, and likely will, clear or alter them. To minimize this issue, consider using alternative logging to catch information. This method uses non-system-based tools, like [Elastic](https://www.elastic.co/products/) or [Fluentd](https://www.fluentd.org/), to capture information. 

**4. Monitoring**
Once your honeypot is configured and deployed, you need to monitor it. Monitoring should include firewall logs, Intrusion Detection System (IDS) events, memory dumps, packet captures, etc. You are likely to see a large number of events and can quickly become overwhelmed with data. To manage this, set up an automated process for filtering data. Once your honeypot has been active for a while, you should be able to determine a baseline of events. You can use this baseline to configure your monitoring and alert systems to prioritize active vs passive attacks.

**5. Legal Concerns**
You should be aware that there are some legal issues with using honeypots. If an attacker uses your compromised resources to attack another system, you can be held civilly liable. If an attacker stores illegal material on your servers, you can be held criminally liable. There is also the slim chance that an attacker could sue you for invasion of privacy. This is because honeypots are monitored “without user knowledge”.

Thankfully, you don’t need to worry about legal issues with entrapment. The term entrapment refers to when bait is placed by law enforcement to encourage criminals into action. Entrapment laws only apply to law enforcement not private citizens or organizations.	
## Conclusion
Honeypots are not a comprehensive security solution but are useful for alerting you to an attacker’s presence and informing you of their behavior. Criminals are constantly innovating new methods of attack and infiltration. Honeypots can provide you with a view into these methods that would not be possible otherwise. With this insider information, you can begin better understanding where your vulnerabilities lie and how to protect them.

