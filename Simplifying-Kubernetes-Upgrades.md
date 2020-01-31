![Image Source: https://pixabay.com/vectors/update-download-icon-icons-3314287/](https://cdn.pixabay.com/photo/2018/04/12/18/13/update-3314287_960_720.png)

If you are running container workloads, you are most likely using Kubernetes. It is the most popular container orchestration platform and benefits from significant community support. One of the outcomes of this support is frequent version releases. For better or worse, these releases mean frequent upgrades for anyone managing a Kubernetes deployment.

In this article, you’ll learn some basic information you need to know before upgrading your deployments. You’ll also learn about some tools and strategies you can use to make sure your upgrades happen as smoothly as possible.

## Kubernetes Upgrade General Information
To get started with upgrading your Kubernetes deployments, there are several things you should keep in mind. First, make sure you pay attention to versioning. You should not skip minor versions when upgrading. Instead, go through each step if you’re several versions behind. Failing to do this can cause your upgrade to fail due to breaking changes.

Kubernetes versioning follows a scheme of v X.Y.Z. with X standing for the major version, Y the minor, and Z the patch. A new minor release is issued roughly every three months. Patch releases are issued as needed. Patch releases are pushed to your clusters automatically and don’t require action from you. 

When upgrading, even when doing so one minor version at a time, be aware of possible breaking changes. These changes are highlighted in the [release notes](https://kubernetes.io/docs/setup/release/notes/#) which you should read before any upgrade. You should also check to make sure you are not using deprecated features. If you are, you will need to change your configurations to implement feature replacements or create an alternate workflow.

Once you’re ready to upgrade, always make sure to backup all data first. Backups should include data stored in active clusters. You should also have a backup plan in case of any downtime or upgrade failure.

## Simplifying Your Kubernetes Upgrades

Upgrading Kubernetes can seem daunting, particularly when you are running mission-critical workloads in your clusters. Below are a few ways you can help smooth your upgrade process and hopefully reduce the chance of any issues arising.

### Choose the Right Upgrade Strategy
Planning your upgrade and sufficiently researching version changes can make the upgrade process smoother. So can choosing the right upgrade strategy and timing. 

When it’s time to upgrade, you need to update etcd and kubeapi-load-balancer separately from your masters/workers. You can do this either before or after, just make sure that whatever version you’re using is compatible with the version you plan to upgrade your clusters to.

For your main deployment upgrade, you need to first upgrade your masters and then your worker nodes. You need to go through and upgrade each master independently. Then, you can upgrade your worker nodes via one of two options:

* **Upgrade in place**—a rolling update process in which nodes are replaced one at a time. Workloads are distributed to existing nodes if possible and redistributed after upgrade.
* **Blue/green**—you create a new worker pool and pause the old one. Your workload migrates to the updated pool. Once you verify the migration was successful, you can eliminate the old nodes.

Whichever method you choose, you should rerun a cluster validation after the upgrade is finished to verify success. 

There are also two additional elements you may need to upgrade—Flannel and easyrsa. Flannel is a network overlay you can use to facilitate communication between pods. easyrsa is a root certificate authority you can use to request and sign certificates. Both Flannel and easyrsa can be updated at any time. However, a Flannel upgrade will cause a temporary network interruption that you should plan for.

### Use Tooling

There are a few different open-source tools you can use to manage and automate your upgrades, making the process easier. 

**Gardener**

[Gardener](https://gardener.cloud/) is an open-source tool you can use to create and update Kubernetes clusters at scale. Gardener uses the kubectl command-line tool for management and includes a central dashboard for monitoring, debugging, and analysis. With it, you can assign clusters to be self-healing, auto-scaling, and auto-updating. 

Auto-updating in Gardener causes patch updates to be automatically applied. However, minor and major upgrades still need to be manually initiated, then Gardener will take over. You can use it with GCP, AWS, OpenStack, Azure, and Alicloud as well as in private clouds. 

**Keel**

[Keel](https://keel.sh/) is an open-source tool that enables you to automate Daemonset, StatefulSet, Helm, and deployment updates. It operates in a single container as a Kubernetes service. With Keel, you control updates through Helm charts or application deployment files. It then monitors the image registries you define and updates your resources when a new image is found.

Keel can be used for major, minor, and patch upgrades. You can set it to either update automatically or prompt for permission before performing update processes. You can use Keel with any Kubernetes deployment.

### Consider Managed Services

As an alternative to managing updates on your own, you might consider using a managed Kubernetes service. Many cloud providers offer managed services that can handle updates for you, or at least simplify the process. Managed services include Google’s GKE, Amazon’s EKS, and Azure’s AKS. 

Of the major cloud providers, however, GKE is the only one that offers fully automated upgrades. AKS offers on-demand upgrades and EKS offers on-demand master upgrades but requires you to update nodes manually.

There are also a variety of third-party vendors that provide [managed services](https://platform9.com/managed-kubernetes/). These providers typically take care of provisioning, deployment, and upgrades for you. These providers are good for organizations that don’t have the expertise to manage their own deployments or want to outsource tasks. Depending on the vendor, you can use managed services with on-premise, private, or public cloud deployments.

## Conclusion

Day-two operations, such as upgrading clusters, are an ongoing responsibility for any Kubernetes deployment. While it may be tempting to put off updating for long periods, doing so puts your deployment and workloads at risk. It also prevents you from benefiting from feature and build improvements. 

Rather than putting off upgrades, take some time to plan your upgrade process and familiarize yourself with version release notes. With preparation and care, you can upgrade smoothly and hopefully without downtime. 
