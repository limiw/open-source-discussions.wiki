![Photo by Magda Ehlers from [Pexels](https://www.pexels.com/photo/orange-cube-1340185/)](https://images.pexels.com/photos/1340185/pexels-photo-1340185.jpeg?auto=compress&cs=tinysrgb&dpr=3&h=750&w=1260)
## What Is EBS?
Elastic Block Store (EBS) is an AWS service used in combination with Elastic Cloud Compute (EC2) instances for storing persistent data, including after an instance has been shut down. EBS volumes are available as either Solid State Drives (SSD) or Hard Disk Drives (HDD), with two different levels of each depending on need. 

EBS is scalable and allows the resizing of volumes and the changing of types during operations with no downtime. Volumes are available in sizes from 1GiB to 16TiB and can be used in a Redundant Array of Independent Disks (RAID) configuration for improved performance and fault tolerance.
## Best Practices for Optimizing EBS Performance and Cost
Using [AWS EBS](https://cloud.netapp.com/blog/ebs-volumes-5-lesser-known-functions) can save you money and provide increased performance but only if you optimize your configuration. The following practices can help you on your way.

**#1. Monitor Your Metrics**

Certain metrics are sent to Cloudwatch automatically for each of your volumes; you can access this data through the console, the CLI, or through API. Whether you use CloudWatch or another method, [monitoring your metrics](https://www.technology.org/2019/07/15/metrics-to-watch-for-aws-ebs-volume-health/) will help you identify when your set up is not ideal and give you clues as to how it can be changed. 

There are three categories of metrics you should be watching: disk I/O, disk activity, and latency. Disk I/O can inform you if you need to adjust the size of your volumes, switch their type, or if you could benefit from a caching layer or load balancer. Disk activity can tell you if the type of volumes you’re using and the limits you have set on them are correct. Latency can tell you if your volumes need higher IOPS limits.

Along with metrics, AWS collects data on volume status and can send you alerts when certain events, such as a disabled volume, occur. Checking these statuses and responding to the alerts they create can help you ensure that your data is always available and that you aren’t paying for unusable storage.

**#2. Select Appropriate Volume Types**

Different volume types have different performance capabilities and pricing. In general, SSD volumes are used for high-performance workloads needing low latency and high I/O Operations per Second (IOPS) and HDD volumes are used for high volume, throughput intensive workloads or those with infrequent access. Less frequently accessed data, such as EBS snapshots, should be moved to Cold HDD volumes if it is kept in EBS.

EC2 instances should use General Purpose SSD volumes, as opposed to the higher cost Provisioned IOPS SSD ones unless the applications being run on them are mission-critical or need high resources, such as large database workloads. Regardless of priority or workload, if you are performing many small operations provisioned volumes are not a great choice as they count each operation under 256K as an individual IOPS use, unlike general volumes which combine them into 256K chunks.

**#3. Use Correct Volume Sizes**

EBS offers elastic volume sizes that you should be using to avoid overprovisioning; the ability to [resize with no downtime](https://hackernoon.com/tutorial-how-to-extend-aws-ebs-volumes-with-no-downtime-ec7d9e82426e) allows you to make use of volumes with minimum amounts of buffer space at minimal risk. 

If you have blocks with low throughput, downgrade them rather than pay for resources you aren’t using. When you delete EC2 instances, you leave behind unattached EBS volumes that you are no longer of use. Period volume audits and the use of modification protocols can help you eliminate these volumes or repurpose them.

**#4. Manage EBS Snapshots**

EBS snapshots are billed at a lower rate than EBS volumes so take advantage of them for data that you are not actively using but need to keep or instead of using redundancy as a failsafe. The frequency of your snapshots and the size of the volumes being captured can have an effect depending on when snapshots are created and for how long they are kept. 

Automate the process of taking snapshots so they are created during low demand times and manage their life cycle policies to ensure that you are only keeping the ones you need.

**#5. Use Burst Credits Wisely**

Your volumes have burst credits to help offset sudden increases in activity. Volumes are initially assigned 5.4 million credits, enough to sustain a burst of 3,000 IOPS for 30 minutes, and earn additional credits at 3 IOPS per GiB up until the 5.4 million mark is filled. If your credit balance is depleted by a sustained burst of increased activity, your volume performance will drop to and your IOPS and throughput will suffer until the activity decreases below the baseline. 

If you are seeing repetitive drops in performance, and you find that burst credit use is the cause, you should increase the size of your volume. If you are using volumes that are 1Tib or larger, burst credits are not relevant for you as you’re already getting maximum performance on those volumes.

**#6. Tag Your Volumes**

[Tagging your volumes](https://ajardin.fr/2018/03/22/aws-ebs-tags/) can help simplify their management by grouping together like resources. Tagging can simply permissions settings and help limit the existence of unattached volumes. If you make use of cost allocation tags, you will be able to more easily generate reports on cost and compare usage costs to verify optimization.
## Wrap Up
EBS volumes can be a valuable tool in your cloud configuration but also a costly one if they are not configured correctly. Using the practices mentioned here, you can work to ensure that your setup is optimized for both performance and cost. If you monitor your volumes and make use of EBS’ elasticity and flexibility you can sustain this optimization no matter how your business develops. 

Whatever your configuration, remember that EBS is only one service in AWS’s line and it will best serve you if it is used in combination with other services.