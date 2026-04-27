# OpenShift

_Source HTML: 5562724.html_

OpenShift

[OpenShift](https://www.openshift.com)![](../../codebeamer/images/out_336.png) is a family of [containerization software](https://en.wikipedia.org/wiki/Operating-system-level_virtualization)![](../../codebeamer/images/out_336.png) developed by [Red Hat](https://en.wikipedia.org/wiki/Red_Hat)![](../../codebeamer/images/out_336.png). Its flagship product is the OpenShift Container Platformâ€“ an [on-premises](https://en.wikipedia.org/wiki/On-premises)![](../../codebeamer/images/out_336.png)[platform as a service](https://en.wikipedia.org/wiki/Platform_as_a_service)![](../../codebeamer/images/out_336.png) built around [Docker containers](https://en.wikipedia.org/wiki/Docker_(software))![](../../codebeamer/images/out_336.png) orchestrated and managed by [Kubernetes](https://en.wikipedia.org/wiki/Kubernetes)![](../../codebeamer/images/out_336.png) on a foundation of [Red Hat Enterprise Linux](https://en.wikipedia.org/wiki/Red_Hat_Enterprise_Linux)![](../../codebeamer/images/out_336.png). The family's other products provide said platform through different environments: [OKD](https://www.okd.io/)![](../../codebeamer/images/out_336.png) serves as the community-driven [upstream](https://en.wikipedia.org/wiki/Upstream_(software_development))![](../../codebeamer/images/out_336.png) (akin to [CentOS](https://en.wikipedia.org/wiki/CentOS)![](../../codebeamer/images/out_336.png)), OpenShift Online is the platform offered as [software as a service](https://en.wikipedia.org/wiki/Software_as_a_service)![](../../codebeamer/images/out_336.png), Openshift Dedicated is the platform offered as a [managed service](https://en.wikipedia.org/wiki/Managed_service)![](../../codebeamer/images/out_336.png), and [OpenShift.io](https://openshift.io/)![](../../codebeamer/images/out_336.png) is an [application development environment](https://en.wikipedia.org/wiki/Application_development_environment)![](../../codebeamer/images/out_336.png) for the platform available online.

Codebeamer on OpenShift

[TABLE]

In the 9.3 version of Codebeamer, we focused on refactoring our docker images, as a result of the new images built on [centos7](https://hub.docker.com/_/centos/)![](../../codebeamer/images/out_336.png) with only required dependencies. Other benefit of these changes is that Codebeamer is able to run in OpenShift environment, docker image is prepared for running with non-admin user and waiting for database start up.

Was this helpful?
