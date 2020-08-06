# Running Linux on Azure: Everything You Need to Know

![](https://lh6.googleusercontent.com/dgzINK4Z5WPASgu4Uht0sLuF6Hbw9pYfOkjCzwQkn0YLsy7qmNRV1s6XXVEaKWsueNg79HsYuFjeWlpQosG2L0TX2F8cIZy65QaUX_hpAD1uL18vfakgSZZXOOklRgfdxB4TG_o-)

Azure Virtual Machines (VMs) enable you to run Linux on Azure resources. You can use Azure VMs for a wide range of applications, including development and testing, cloud deployments. You can also leverage Azure VMs for extending your on-premise datacenter, when you need to quickly scale on-prem resources. However, before you start running Linux on Azure, there are certain aspects you should consider, such as migration and VM limitations.

## Linux Virtual Machines in Azure
Azure Virtual Machines (VMs) are resources you can use to run [Linux on Azure](https://cloud.netapp.com/ma-anf-linux-file-services) resources. These VMs are scalable, on-demand computing resources that you can deploy for various purposes, including:

* **Development and testing** - you can quickly and easily deploy resources with your required configuration for application builds, testing, or staging. 
* **Applications in the cloud** - applications can be deployed to production on-demand and scaled as service demand increases or decreases. Applications 
                                  can be hosted as is or containerized.
* **Extended datacenter** - VMs can be used to extend on-premises resources or to enable virtual, distributed desktops. 

**VM resource sizes**

When deploying VMs in Azure, you can choose from multiple resources sizes. These include customizing storage, memory, and processing power. The types you can choose from include general purpose, compute optimized, memory optimized, storage optimized, GPU-based, and high-performance compute options. 

**VM limits**

For standard subscriptions, you can deploy up to 20 VMs per region. You can manually increase these limits by filing a support ticket. 

**Distributions**

When deploying Linux VMs there are numerous distributions you can choose from. These include Ubuntu, Debian, SUSE Linux Enterprise, and Red Hat Enterprise. If the distro you want is not currently available in the Marketplace, you can also "bring your own Linux" by uploading your preferred Linux virtual hard disk (VHD). Microsoft is actively working with multiple Linux communities to continue adding more options to the supported distributions list. 

## Ways to Migrate Virtual Machines to Azure
[Azure migrations](https://cloud.netapp.com/blog/enterprise-migration-to-azure-keys) are supported by a variety of services and options, designed to help you transition data smoothly. Before transitioning your workloads, consider the following services to see if your migration needs are supported. 

**Azure Site Recovery**

You can use the Azure Site Recovery (ASR) service to perform and prepare for disaster recovery. You can also use ASR to transfer machines from Hyper-V deployments to Azure. With ASR, you can use Hyper-V Replica’s asynchronous capabilities to replicate active VMs to Azure. 
ASR enables you to set up Azure resources as failover machines. When you use this failover capability, you can transition workloads to the cloud with minimal downtime. 

**Azure Migrate: Server Migration tool**

The Server Migration tool enables you to migrate data from on-premises virtual machines, physical servers, Hyper-V VMs, or VMware VMs. You can perform this migration via agents, installed on the VM, or as an agentless process. For agentless migration, an appliance, deployed on-premises is required. 

**Microsoft Virtual Machine Converter**

The Virtual Machine Converter service enables you to turn vSphere virtual machines into Azure-compatible VHDs. You can then upload these VHDs to Azure VMs during your migration. With Virtual Machine Converter, you can use a GUI for spot migrations or PowerShell for larger or batch migrations. 

**Manual upload of VHDs**

You can manually upload VHDs for greater control. You can upload with a generalized OS, that can easily scale up to thousands of identical instances. Or, you can use one-off machines. The latter requires manually configuring your VM and preparing the guest OS; this is done for you when you use a generalized OS. 

## Best Practices To Optimize Azure Linux VMs Costs

When deploying Linux VMs in Azure, consider the following best practices that can help you control your costs. 

**Consider using B-Series virtual machines**

B-series machines are general purpose VMs designed for burstable workloads, those that are often idle but still need to remain available. These machines are available at a 15-55% discount over D-series machines. B-series machines work by building up burst credits during idle time. These credits can then be used during high traffic periods to provide full CPU performance. 

**Right-size your resources**

When using VMs, one of the primary determinants of cost are the size of your resources. Depending on the purpose of your VM and the workloads it hosts, less is better. Whenever possible, you should opt for the least amount of resources needed to support your peak workloads. This is for mission critical workloads that can’t stand downtime. 

For more flexible workloads, you should try to size just over your standard traffic requirements. This helps reduce costs for idle resources with minimal interference in performance. 

To determine the size you need, you can either leverage a dedicated cloud optimization tool or manually evaluate your use with metrics. Either way, the results can indicate whether you need to adjust resources and in which direction. 

**Consider using Azure Functions instead of Virtual Machines**

Azure Functions is a serverless service that now supports Linux operations. Adopting a [serverless model](https://platform9.com/blog/what-is-serverless-and-what-it-means-for-you-part-1/) can save significant costs over VMs since operations are billed by the second. 

Rather than deploying and maintaining VMs, you can simply run your code on demand in ephemeral instances. This method is best for smaller or temporary operations and is not cost effective for constant or lengthy computational processes. 

**Leverage Spot VMs for low priority workloads**

If Azure Functions cannot provide the functionality you need, but you do not need to run full time machines, Azure Spot VMs may be an alternative. In exchange for up to a 90% discount, you can use unused resources from various servers to perform operations. 

The downside is that resources are unpredictable and can be interrupted with minimal notice. This makes Spot VMs better for low priority workloads such as batch processing, development or testing, or large compute operations.


## Conclusion
Running Linux on Azure can help you help you quickly scale as needed, but you should consider VM resource sizes, limitations, and distribution options before implementation. Assessing distros is particularly important, because not all are available in the Marketplace and you might need to upload your VHD. 

If you are migrating, rather than creating a new environment, you can use native Azure services or the wide range of third-party migration offerings on the market. Once you implement Linux VMs, you can try out the B-Series virtual machines for burstable workloads. For low priority workloads, you might want to consider Spot VMs.
