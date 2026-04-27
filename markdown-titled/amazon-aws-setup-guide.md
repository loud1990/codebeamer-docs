# Amazon AWS Setup Guide

_Source HTML: 937898.html_

Amazon AWS Setup Guide

This rough guide is about how to create, setup your own Amazon AWS cloud based Codebeamer server. Note that your requirements may vary from the hints and best practices you will find here.

Time to complete a deployment

The time to complete the deployment depends on the deployment type:

â€¢ First installation with an empty database: 1-2 hours.

â€¢ Migrating data to an already existing deployment: Depends on the size of the data from hours to days.

Getting started with Amazon cloud services

[Amazon AWS](https://aws.amazon.com/what-is-aws/)![](../../codebeamer/images/out_336.png) is a cloud services platform which offers several services. In this guide we give you hints about how to:

â€¢ Create your Amazon AWS server.

â€¢ Install and configure your own Codebeamer server on this.

â€¢ Maintain and manage your Codebeamer server there.

So first we will create a virtual machine on [Amazon EC2](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)![](../../codebeamer/images/out_336.png) and install Codebeamer there. This virtual machine will be dedicated to your Codebeamer server and will run safe in the Amazon cloud.

Registering with Amazon AWS services

First to get started you will need to create an Amazon AWS account: [click here](https://portal.aws.amazon.com/gp/aws/developer/registration/index.html)![](../../codebeamer/images/out_336.png) and register on Amazon AWS.

The registration itself is free, and you will just pay for the services you will use in the future. For some limited testing and learning Amazon AWS [offers free services](https://aws.amazon.com/free/)![](../../codebeamer/images/out_336.png) too, for example you can create a small virtual machine for free and run for a month. Note however that such small instances are not suitable for a Codebeamer installation.

Choosing your Amazon AWS instance type: planning capacity and costs

Amazon EC2 cloud offers variously sized virtual machines too choose from. You should plan how many users will use your Codebeamer server and how much data/disk is needed there in advance. See also our [General System Requirements](../../codebeamer/install_guide/8690.html#wwID0EPFVHB "General Hardware Requirements") for planning.

Later you can switch to a larger virtual machine if necessary or resize/increase the used disk, but that will require some extra administration costs.

The list of [Amazon Instance types](https://aws.amazon.com/ec2/instance-types/)![](../../codebeamer/images/out_336.png) is acessible on this link. Generally we recommend creating a virtual machine with the following parameters:

â€¢ Use at least 3.75 GB memory as minimum, 7.5 or more is recommended

â€¢ Use at least 2 vCPU, more is recommended depending on the number of concurrent users in your system

â€¢ Choose SSD disks if possible

So as minimum we would recommend an m3.large virtual machine. Our Codebeamer.com server is using an C3.2xlarge instance with 8 CPU and 15 GB of memory.

Amazon AWS security management

[Amazon AWS security management](https://aws.amazon.com/compliance/iso-27001-faqs)![](../../codebeamer/images/out_336.png) is conform to ISO/IEC 27001.

Amazon AWS Available Regions

Please refer [https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html)![](../../codebeamer/images/out_336.png) about available regions.

Estimating costs

Amazon AWS EC2 servers' costs will depend on the virtual machine's size (instance type) and also on disks. You can calculate and estimate this in advance using [Amazon AWS Pricing Calculator](http://calculator.s3.amazonaws.com/index.html).

Starting an Amazon AWS server instance

After you have decided what kind of AWS instance you start with and registered for Amazon AWS: you can create and start up your EC2 instance. [This guide of Amazon helps you how to do this](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html)![](../../codebeamer/images/out_336.png).

You will also need to choose what operating system you will run on your Amazon EC2 instance. We generally recommend using an 64 bit Ubuntu linux instance. You can pick your OS on Amazon AWS marketplace, for example this search lists [Ubuntu instances](https://aws.amazon.com/marketplace/search/results/ref=srh_navgno_search_box?page=1&searchTerms=ubuntu)![](../../codebeamer/images/out_336.png).

Setting up Codebeamer on Amazon AWS

When starting your new EC2 instance you will get just an empty linux/Ubuntu virtual matchine. You should get an [ssh/console access that server](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstancesLinux.html)![](../../codebeamer/images/out_336.png) using the [key-pair you have used during the instance creation](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html)![](../../codebeamer/images/out_336.png).

The next task is to set up the linux/Ubuntu instance and install Codebeamer and the required services there. We provide two step-by-step guide for this:

â€¢ [Step by step: how to configure a Linux-Ubuntu instance for running with](../../codebeamer/install_guide/937835.html#wwID0EEF5HB "Step by Step: How to Configure a Linux-Ubuntu Instance to Run with Codebeamer") [Codebeamer](../../codebeamer/install_guide/937835.html#wwID0EEF5HB "Step by Step: How to Configure a Linux-Ubuntu Instance to Run with Codebeamer").

â€¢ [Step by step: how to configure a Linux-SUSE instance for running with](../../codebeamer/install_guide/937833.html#wwID0E5CAIB "Step by Step: How to Configure a Linux-SUSE Instance to Run with Codebeamer") [Codebeamer](../../codebeamer/install_guide/937833.html#wwID0E5CAIB "Step by Step: How to Configure a Linux-SUSE Instance to Run with Codebeamer").

If you follow the instructions then your server should be up and running Codebeamer happily.

Configuring fixed IP and DNS: using Amazon DNS

Once your Codebeamer instance on Amazon AWS is running, you should assign a fixed IP address to that and set up a DNS name for that bound IP so users will be able to access it easily. Typically this means:

â€¢ Allocate an fix IP address called [Elastic IP address](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html)![](../../codebeamer/images/out_336.png) on the Amazon AWS console, and assign this IP address to your instance, so it gets this fix IP.

â€¢ Register your domain name - if not yet registered-: you can use any provider, but we recommend using [Amazon Route 53 for Domain name registration](http://docs.aws.amazon.com/Route53/latest/DeveloperGuide/registrar.html)![](../../codebeamer/images/out_336.png).

â€¢ Configure your DNS server and bind fix IP to your domain name. You can use any DNS server/provider, we recommend [Amazon Route 53 DNS Service](http://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html?console_help=true)![](../../codebeamer/images/out_336.png).

Configuring LDAP/Active Directory

See [LDAP/Active Directory](../../codebeamer/install_guide/8737.html#wwID0EW2OJB "Post-installation Configuration") configuration instructions.

Configuring Amazon AWS firewall & security

Once the Codebeamer instance is up and running the access to this server from public should be restricted. For this you should \]configure an custom Security Group\|http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-network-security.html\] for your instance, and allow only those ports through the firewall which are really necessary.

Also you should limit access to SSH server, for example for key-pair logins only there.

For example these are the typical ports enabled on our servers:

![](../../codebeamer/images/937898_securityGroup.png)

Migrating your data to Amazon AWS

The easiest way to migrate your data to Amazon AWS is either:

â€¢ Do a database backup/dump and import to Amazon AWS.

â€¢ Or export using Codebeamer's project export and import on Amazon AWS server. Note that project export/import has few [known limitations!](../../codebeamer/user_guide/562151.html#wwID0EVNWO "Project Import and Export").

Backup and Disaster Recovery on Amazon AWS

There are 2 disks that need to be backed up:

1. The EBS volume (media disk) attached to your EC2 instance.

2. The RDS Database.

Backing up the EBS

â€¢ The easiest way is to create a Snapshot from the disk.

â€¢ This is a live snapshot, therefore Codebeamer does not have to be stopped during the backup.

â€¢ The frequency is up to the user. Usually, it is done once a day.

â€¢ The backups are retained as long as they are not deleted.

Backing up RDS

â€¢ Create snapshot using AWS backup service.

â€¢ This is a live snapshot, thus no downtime is required.

â€¢ The backup frequency is up to the user. It is usually done once a day.

â€¢ The backups are retained as long as they are not deleted.

Point in time recovery

â€¢ This is also a live snapshot, downtime is not required.

â€¢ It is possible to restore to any seconds between the retention period and the last 5 minutes.

â€¢ Maximum of 35 days retention period.

There are more options for backing up data that can be discovered, but the above options should provide users with a good disaster recovery ability.

Was this helpful?
