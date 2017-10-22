# Status
This project is in very early development stage.  No code as such is included yet, just beginning the framework.

# Introduction
This project is aimed to aid as an introduction to both Azure and Ansible.  This is the first in a series of projects to deploy infrastructure and supporting services to cloud environments.  This project is using Ansible as the tool to both provision the environment and deploy the VMs into that environment and in this instance the cloud is Azure. Also we are concentrating on using VMs based [IaaS](https://azure.microsoft.com/en-gb/overview/what-is-iaas/) as opposed to containers.  Containerized versions of the project will be created later. 

There are many methods and tools available to achieve the goals of this project but as mentioned the goal here is to learn and test Ansible with Azure.  The primary aim of this project and related ones is to use the principals of [Infrastucture as Code](https://martinfowler.com/bliki/InfrastructureAsCode.html) so we are not in the [IT Iron Age](https://www.thoughtworks.com/insights/blog/infrastructure-code-iron-age-cloud-age).  
We could have (and will be in other projects) used [Terraform](https://www.terraform.io/) to do the provisioning element of our Azure lab but Terraform might be more commonly used with cloud native [Immutable Infrastructure](https://martinfowler.com/bliki/ImmutableServer.html) but suffice it to say Terraform could have been used here.  In fact Matt Davis from the Ansible team demonstrated just that at MS Ignite 2017 in the session  [Infrastructure as code: Leverage Ansible and Terraform on Microsoft Azure](https://www.youtube.com/watch?v=9yJM2XY64jg) where his demo showed Azure provisioning using both pure Ansible and Terraform provisioning for the same application deployment.

In this project we are dealing more with the concept of Mutable Infrastruture, to understand the differences task a look at [What Is Immutable Infrastructure?](https://www.digitalocean.com/community/tutorials/what-is-immutable-infrastructure)  It very much depends on the particular use case whether you use Mutable or Immutable Infrastructure so there is no hard and fast rule of saying one is better that the other in different situations.  We are exploring using Ansible here to manage a more traditional style infrastructure in a cloud environment.

# Ansible Azure Documentation
The best place to start with finding out information on using Ansible with Azure is [Getting Started with Azure](http://docs.ansible.com/ansible/latest/guide_azure.html).

# Azure Subscription
You will need an Azure subscription to use this project.  If you don't currently have one then investigate the options for an [Azure Free Trial](https://azure.microsoft.com/en-gb/free/).  Note this link is for the UK so amend the country code to match your location.

# Azure Service Principals
This project is based on authenticating Ansible to Azure using Azure Service Principal Credentials.  This is mentioned in [Getting Started with Azure](http://docs.ansible.com/ansible/latest/guide_azure.html).

You can find information on how to create an Azure Service Principal in either the the [Azure Portal](https://portal.azure.com) or using the [Azure CLI](https://github.com/Azure/azure-cli) in the links below:

[Use portal to create an Azure Active Directory application and service principal that can access resources](https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-group-create-service-principal-portal)

[Create an Azure service principal with Azure CLI 2.0](https://docs.microsoft.com/en-us/cli/azure/create-an-azure-service-principal-azure-cli?view=azure-cli-latest)

# Supplying Azure Credentials to Ansible
In [Providing Credentials to Azure Modules](http://docs.ansible.com/ansible/latest/guide_azure.html#providing-credentials-to-azure-modules) it describes 3 methods of providing credentials to Ansible Azure modules:
1. Environment variables.  Included in the root of this project is an example azure_rc.sh file that can be used to load the environment variables (after the file has been modified with the correct values) by running:
```
source azure_rc.sh
```
*Note:* Do not include the modified version of the file in your GitHub repo!

2. Storing in a file ($HOME/.azure/credentials).

3. Passing as parameters.


We will use option 2 in this project as it seems the most logical to me.  Secure access to the file with file and directory permissions.

```
mkdir ~/.azure

chmod 0700 ~/.azure

cat <<EOF > ~/.azure/credentials
[default]
subscription_id=xxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
client_id=xxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
secret=xxxxxxxxxxxxxxxxx
tenant=xxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
EOF

chmod 0600 ~/.azure/credentials
```
Obviously replacing all of the xxxx patterns with the correct values.

