# AZURE CLOUD & DEVOPS – COMPLETE BEGINNER TO ADVANCED NOTES

**Created for:** DevOps Engineers & Cloud Engineers  
**Learning approach:** Fundamentals → Architecture → Implementation → Real-world Projects  
**Cloud Provider:** Microsoft Azure

---

# MODULE 1: AZURE FUNDAMENTALS

## 1. Resource Group

**What is a Resource Group?**

A Resource Group is a logical container used to organize and manage Azure resources.

**Why do we use it?**
- To organize resources belonging to the same application.
- To manage permissions centrally.
- To monitor resource costs.
- To deploy or delete related resources together.

**How does it work?**

Imagine building a Swiggy application. You need:
- Virtual Machine
- Virtual Network
- Storage Account
- Database
- Load Balancer

You can keep all these resources inside one Resource Group called `Swiggy-RG`.

**Real-world example:**

One application = One logical Resource Group (although production environments may use multiple resource groups).

**Azure CLI:**

```bash
az group create \
  --name Swiggy-RG \
  --location eastus

az group list

az group delete \
  --name Swiggy-RG
```

**Interview takeaway:** Resource Group = Container for Azure resources.

---

# MODULE 2: COMPUTE SERVICES

## 2. Virtual Machine (VM)

**AWS equivalent:** EC2

### What is a VM?

A Virtual Machine is a software-based computer running an operating system on cloud infrastructure.

### Why do we use it?
- To host applications.
- To install software.
- To run web servers.
- To host databases and backend services.
- To run custom workloads.

### How does it work?

Azure provides virtual CPU, RAM, disk and networking.

You select the required configuration, create the VM and connect through SSH or RDP.

### Important components

| Component | Purpose |
|---|---|
| CPU | Processes instructions |
| RAM | Temporary working memory |
| OS Disk | Stores operating system |
| Data Disk | Stores application data |
| NIC | Connects VM to network |
| NSG | Controls network traffic |
| Public IP | Enables internet connectivity |
| SSH Key | Secure Linux authentication |

### Real-world example

Imagine hosting a Swiggy application.

1. Create an Ubuntu VM.
2. Install NGINX.
3. Download application code.
4. Deploy the application.
5. Access it through the VM's public IP or load balancer.

### Hands-on commands

```bash
sudo apt update
sudo apt install nginx -y

git clone https://github.com/karishma1521success/swiggy-clone.git

sudo cp -r swiggy-clone/* /var/www/html/
```

### Azure CLI

```bash
az vm list

az vm start \
  --resource-group clirg \
  --name raham

az vm stop \
  --resource-group clirg \
  --name raham
```

**Interview takeaway:** VM = A computer running in the cloud.

---

## 3. VM Image

**AWS equivalent:** AMI

### What is an Image?

An image is a reusable template containing an operating system and optionally preconfigured software and application components.

### Why do we use it?
- To create identical servers.
- To avoid installing software repeatedly.
- To deploy applications faster.
- To maintain consistent environments.

### How does it work?

Imagine you have one VM with:
- Ubuntu
- NGINX
- Docker
- Application dependencies
- Application configuration

You capture an image from that VM and use it to create additional VMs.

### Real-world example

Instead of installing NGINX and application dependencies on 50 servers individually, create one standardized image and deploy all 50 from it.

### Azure implementation

1. Create and configure a VM.
2. Open the VM.
3. Select Capture.
4. Create an image or Azure Compute Gallery image version.
5. Select the target region.
6. Review and create.
7. Use the image while creating another VM.

**Interview takeaway:** Image = A reusable server template.

---

## 4. Vertical Scaling

### What is Vertical Scaling?

Vertical scaling means increasing or decreasing the CPU and RAM capacity of an existing VM.

### Why do we use it?
- To handle increased application traffic.
- To improve application performance.
- To support resource-intensive workloads.

### How does it work?

Suppose your VM has:

- 2 vCPUs
- 4 GB RAM

Your application starts experiencing high CPU usage.

You resize it to:

- 4 vCPUs
- 16 GB RAM

The same VM receives more computing capacity.

### Azure implementation

1. Open the VM.
2. Stop/deallocate if required.
3. Open Availability + Scale.
4. Select Size.
5. Choose a larger VM size.
6. Resize and restart.

**Important:** VM resizing can require downtime. Availability depends on the VM size and region.

**Interview takeaway:** Vertical Scaling = Increase the power of one server.

---

## 5. VM Scale Sets (VMSS)

**AWS equivalent:** Auto Scaling Groups (ASG)

### What is VMSS?

Virtual Machine Scale Sets allow you to deploy and manage multiple identical VMs as a group.

### Why do we use it?
- To handle changing application traffic.
- To automatically increase or decrease VM instances.
- To improve availability.
- To reduce manual server management.

### How does it work?

Imagine your shopping application normally receives 1,000 users.

During a sale, traffic increases to 100,000 users.

VMSS can automatically increase the number of VM instances based on configured scaling rules.

When traffic decreases, it can reduce the number of instances.

### Important components

- Instance count
- Autoscaling rules
- CPU metrics
- Availability zones
- Load Balancer
- VM image

### Hands-on implementation

1. Open Virtual Machine Scale Sets.
2. Select Create.
3. Configure VM image and size.
4. Select availability zones.
5. Configure instance count.
6. Configure autoscaling.
7. Configure Load Balancer.
8. Review and create.

### Azure CLI

```bash
az vmss create \
  --name MyVmss \
  --resource-group raham \
  --instance-count 5 \
  --image Debian11 \
  --size Standard_B2s \
  --location eastus2
```

### Load testing

Install stress:

```bash
sudo apt update
sudo apt install stress -y

stress --cpu 4 --timeout 300
```

Monitor VMSS metrics and observe scaling behavior.

**Interview takeaway:** VMSS = Automatically add or remove servers based on demand.

---

# MODULE 3: STORAGE SERVICES

## 6. Azure Managed Disks

### What is a Managed Disk?

A Managed Disk is block-level storage attached to an Azure Virtual Machine.

### Why do we use it?
- To store operating system files.
- To store application data.
- To increase storage capacity.
- To create snapshots.
- To recover data.

### Types of disks

| Disk | Purpose |
|---|---|
| OS Disk | Stores operating system |
| Data Disk | Stores application data |
| Temporary Disk | Temporary nonpersistent storage |

### What is a Snapshot?

A snapshot is a point-in-time copy of a managed disk.

### Why do we use snapshots?

- Backup and recovery.
- Disaster recovery.
- Disk duplication.
- Creating disks from existing data.

### Real-world example

Your application server contains important application data.

Before performing major changes:
1. Create a disk snapshot.
2. Preserve the snapshot.
3. Restore a disk from the snapshot if required.

### Azure implementation

1. Create a VM.
2. Open Disks.
3. Select the OS or data disk.
4. Create Snapshot.
5. Select resource group and region.
6. Create.
7. Create another disk from the snapshot.
8. Attach it to another VM.

**Interview takeaway:** Managed Disk = Hard drive for an Azure VM.

---

## 7. Azure Storage Account

**AWS equivalent:** Amazon S3 (for Blob Storage)

### What is Azure Storage?

Azure Storage is a cloud storage platform used to store files, objects, messages and other data.

### Why do we use it?
- To store application files.
- To store images and videos.
- To store backups.
- To host static websites.
- To maintain application data.

### Important storage services

| Service | Purpose |
|---|---|
| Blob Storage | Object storage |
| Azure Files | Managed file shares |
| Queue Storage | Message storage |
| Table Storage | NoSQL key-value storage |

### What is Blob?

Blob stands for Binary Large Object.

It is used to store unstructured data such as:
- Images
- Videos
- Documents
- Backups
- Application files

### Important Blob concepts

**1. Storage Account**

The main storage resource.

**2. Container**

A logical grouping of blobs.

**3. Blob**

The actual object or file stored inside the container.

### Real-world example

Your Swiggy application stores:
- Restaurant images.
- Customer profile pictures.
- Food images.
- Application documents.

You can store these objects in Azure Blob Storage.

---

## 8. Shared Access Signature (SAS)

### What is SAS?

SAS is a security mechanism that provides limited access to Azure Storage resources through a signed URL or token.

### Why do we use it?

Instead of making an entire storage account public, you can provide limited access to a specific resource.

### How does it work?

Suppose a customer wants to download an invoice.

You generate a SAS URL with:
- Read permission.
- Expiration time.
- Restricted resource access.

The customer can access the invoice until the SAS expires.

### Hands-on

1. Open Storage Account.
2. Open Container.
3. Select a Blob.
4. Choose Generate SAS.
5. Select permissions.
6. Configure expiration.
7. Generate SAS URL.

**Interview takeaway:** SAS = Temporary, controlled access to storage.

---

## 9. Storage Access Tiers

### What are Access Tiers?

Access tiers define the storage cost and access characteristics of data.

### Why do we use them?

Not all data is accessed frequently.

For example:
- Current application images are frequently accessed.
- Old reports are accessed occasionally.
- Historical backups are rarely accessed.

Instead of paying the same storage cost for everything, we use different tiers.

### Important tiers

| Tier | Usage |
|---|---|
| Hot | Frequently accessed data |
| Cool | Infrequently accessed data |
| Cold | Rarely accessed data |
| Archive | Long-term archival |

**Interview takeaway:** Storage Tier = Select storage based on how frequently data is accessed.

---

## 10. Lifecycle Management

### What is Lifecycle Management?

Lifecycle Management automatically moves or deletes storage objects based on configured rules.

### Why do we use it?
- Reduce storage costs.
- Automate data management.
- Move old data to cheaper tiers.
- Delete expired data.

### Real-world example

A company stores daily application logs.

You can configure:
- After 30 days → Cool.
- After 90 days → Cold.
- After 365 days → Delete, if retention requirements permit.

### Azure implementation

1. Open Storage Account.
2. Select Data Management.
3. Open Lifecycle Management.
4. Add Rule.
5. Define filters.
6. Configure age-based actions.
7. Save.

**Interview takeaway:** Lifecycle Management = Automatically move or delete old data.

---

## 11. Object Replication

**AWS equivalent:** S3 Cross-Region Replication (CRR)

### What is Object Replication?

Object Replication copies blobs from one storage account/container to another.

### Why do we use it?
- Disaster recovery.
- Data redundancy.
- Regional data availability.
- Maintaining copies of important files.

### Real-world example

Your primary storage account is in East US.

You create another storage account in West US.

When replication rules are configured, eligible objects are copied to the destination account.

### Azure implementation

1. Create two storage accounts.
2. Create source and destination containers.
3. Enable the required blob versioning and change-feed features.
4. Open source Storage Account.
5. Select Object Replication.
6. Create a replication rule.
7. Select destination account.
8. Map source and destination containers.

**Interview takeaway:** Object Replication = Copy storage objects between accounts.

---

## 12. Blob Versioning

### What is Versioning?

Versioning maintains multiple versions of a blob when it is modified.

### Why do we use it?
- Recover accidentally modified files.
- Restore previous versions.
- Track object changes.
- Protect important data.

### Real-world example

You upload `index.html`.

Later, you update the file.

Versioning allows you to retain the previous version and restore it when needed.

### Azure implementation

Storage Account → Data Management → Data Protection → Enable Versioning.

**Interview takeaway:** Versioning = Maintain previous versions of files.

---

## 13. Static Website Hosting

### What is Static Website Hosting?

Static website hosting allows you to host HTML, CSS, JavaScript and other static files directly through Azure Storage.

### Why do we use it?
- Host portfolio websites.
- Host documentation.
- Host static frontend applications.
- Avoid maintaining a dedicated web server.

### How does it work?

Azure creates a special `$web` container.

You upload your website files and access the generated endpoint.

### Hands-on

1. Open Storage Account.
2. Select Data Management.
3. Open Static Website.
4. Enable it.
5. Set `index.html` as the index document.
6. Upload files into `$web`.
7. Open the website URL.

**Interview takeaway:** Static Website Hosting = Host frontend files without managing a VM.

---

# MODULE 4: MONITORING AND INFRASTRUCTURE

## 14. Azure Monitor and Dashboards

**AWS equivalent:** Amazon CloudWatch

### What is Azure Monitor?

Azure Monitor is a monitoring platform used to collect, analyze and act on telemetry from Azure resources and applications.

### Why do we use it?
- Monitor CPU and memory-related metrics.
- Monitor application performance.
- Detect failures.
- Create alerts.
- Collect logs.

### Important components

| Component | Purpose |
|---|---|
| Metrics | Numerical performance data |
| Logs | Detailed event records |
| Alerts | Notify when conditions occur |
| Dashboards | Visual representation of metrics |
| Log Analytics | Query and analyze logs |

### Real-world example

Imagine your production VM reaches 90% CPU utilization.

You configure an alert rule.

Azure Monitor evaluates the metric and sends an email notification when the configured condition is met.

### Hands-on

1. Create a VM.
2. Open Monitoring.
3. Configure an Alert Rule.
4. Select CPU metric.
5. Define threshold.
6. Configure email notification.
7. Generate CPU load.
8. Verify alert notifications.

**Interview takeaway:** Azure Monitor = Observe, analyze and alert on infrastructure health.

---

## 15. ARM Templates

**AWS equivalent:** CloudFormation

### What is ARM?

Azure Resource Manager (ARM) is Azure's deployment and management layer for creating and managing resources.

ARM templates are JSON-based Infrastructure as Code templates used to describe Azure infrastructure.

### Why do we use ARM templates?
- Automate resource creation.
- Maintain consistent infrastructure.
- Deploy multiple resources together.
- Repeat deployments.
- Reduce manual configuration.

### How does it work?

You define your desired infrastructure in a JSON template.

Azure Resource Manager processes the template and deploys the specified resources.

### Important concepts

- Template
- Parameters
- Variables
- Resources
- Outputs
- Resource dependencies

### Real-world example

You need to deploy:
- One VM.
- One VNet.
- One Storage Account.
- One NSG.

Instead of creating them manually, define everything in an ARM template and deploy it.

**Interview takeaway:** ARM Template = JSON-based Azure Infrastructure as Code.

---

## 16. Azure Load Balancer

### What is a Load Balancer?

A Load Balancer distributes incoming network traffic across multiple backend servers.

### Why do we use it?
- Distribute traffic.
- Improve availability.
- Avoid overloading one server.
- Support scalable applications.

### How does it work?

Imagine two web servers:

- VM1
- VM2

A user sends a request to the Load Balancer.

The Load Balancer distributes eligible traffic across healthy backend servers according to its configured rules.

### Important components

- Frontend IP.
- Backend pool.
- Health probes.
- Load-balancing rules.
- Inbound NAT rules.

### Real-world example

Your e-commerce application runs on two VMs.

If one VM becomes unhealthy, the health probe detects the problem and the Load Balancer stops sending eligible traffic to that VM.

### Azure implementation

1. Create two VMs.
2. Place them in suitable availability zones.
3. Create Azure Load Balancer.
4. Configure frontend IP.
5. Create backend pool.
6. Configure health probes.
7. Configure load-balancing rules.
8. Test traffic distribution.

**Interview takeaway:** Load Balancer = Distributes incoming traffic across servers.

---

# MODULE 5: AZURE CLI

## 17. Azure CLI

### What is Azure CLI?

Azure CLI is a command-line tool used to create, manage and monitor Azure resources.

### Why do we use it?
- Automate infrastructure creation.
- Manage resources from terminals.
- Integrate with CI/CD pipelines.
- Avoid repetitive portal operations.

### Installation

**Windows:**

```powershell
winget install --exact --id Microsoft.AzureCLI
```

**Linux:**

```bash
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash
```

### Authentication

```bash
az login
```

For device-code authentication:

```bash
az login --use-device-code
```

### Important commands

**Resource Groups**

```bash
az group list

az group create \
  --name clirg \
  --location westus2
```

**Virtual Machines**

```bash
az vm list

az vm start \
  -g clirg \
  -n raham

az vm stop \
  -g clirg \
  -n raham
```

**Disks**

```bash
az disk list

az disk list -g raham
```

**VM Scale Sets**

```bash
az vmss list
```

**Storage**

```bash
az storage account list
```

**Resources**

```bash
az resource list -g raham
```

### Azure CLI vs Azure Portal

| Azure Portal | Azure CLI |
|---|---|
| GUI-based | Command-based |
| Manual operations | Automation-friendly |
| Click to create resources | Commands to create resources |
| Suitable for visual management | Suitable for scripting and CI/CD |

**Interview takeaway:** Azure CLI = Manage Azure resources using commands.

---

# MODULE 6: KUBERNETES AND CONTAINERS

## 18. Azure Kubernetes Service (AKS)

### What is AKS?

Azure Kubernetes Service is a managed Kubernetes service used to deploy, manage and scale containerized applications.

### Why do we use AKS?
- Run containerized applications.
- Manage microservices.
- Scale application workloads.
- Perform rolling deployments.
- Support high availability.
- Automate container orchestration.

### How does it work?

AKS provides a managed Kubernetes control plane.

You create worker node pools, deploy applications and manage workloads using Kubernetes tools such as `kubectl`.

### Important components

| Component | Purpose |
|---|---|
| Control Plane | Manages Kubernetes operations |
| Node Pool | Group of worker nodes |
| Node | Machine running workloads |
| Pod | Smallest deployable Kubernetes unit |
| Deployment | Manages application replicas |
| Service | Exposes workloads |
| Ingress | Manages HTTP/HTTPS routing |
| ConfigMap | Stores non-sensitive configuration |
| Secret | Stores sensitive configuration |

### Real-world example

Your Swiggy application has:
- Frontend
- Backend
- Payment service
- Restaurant service

You package each service into a container and deploy them to AKS.

Kubernetes manages the desired number of replicas and application lifecycle.

### AKS creation

1. Open Azure Portal.
2. Search AKS.
3. Select Create.
4. Configure Subscription and Resource Group.
5. Give Cluster Name.
6. Select Region.
7. Configure Node Pool.
8. Configure CPU, RAM and node count.
9. Configure networking.
10. Review and Create.

### Connect to AKS

```bash
az login

az aks get-credentials \
  --resource-group Prod-Env \
  --name Prod-Cluster \
  --overwrite-existing
```

Verify:

```bash
kubectl get nodes

kubectl get pods -A

kubectl get deployments -A
```

### Monitoring

Enable the supported Azure Monitor metrics and managed Prometheus/Grafana integration as required.

**Interview takeaway:** AKS = Managed Kubernetes service in Azure.

---

## 19. Azure Container Registry (ACR)

### What is ACR?

Azure Container Registry is a managed private container registry used to store and manage container images.

### Why do we use it?
- Store Docker images.
- Manage application versions.
- Share images securely.
- Integrate with AKS.
- Support CI/CD pipelines.

### How does it work?

1. Build a Docker image.
2. Tag the image.
3. Authenticate with ACR.
4. Push the image.
5. Pull the image into AKS.

### Real-world example

Your Jenkins pipeline builds a Java application.

It creates a Docker image and pushes it to ACR.

AKS pulls the image and deploys the application.

**Interview takeaway:** ACR = Private Docker image storage in Azure.

---

# MODULE 7: AZURE APPLICATION SERVICES

## 20. Azure App Service

### What is Azure App Service?

Azure App Service is a managed platform for hosting web applications and APIs.

### Why do we use it?
- Host web applications.
- Deploy APIs.
- Avoid managing operating systems.
- Integrate with deployment pipelines.
- Scale web applications.

### How does it work?

You upload application code or deploy a container.

Azure manages the underlying application hosting platform.

### Real-world example

You have a Python Flask application.

Instead of creating a VM and installing Python, NGINX and application dependencies yourself, you can deploy it using Azure App Service.

### Important concepts

- App Service Plan.
- Web App.
- Deployment slots.
- Scaling.
- Application settings.
- Custom domains.

**Interview takeaway:** App Service = Managed platform to host web applications.

---

# MODULE 8: DATABASE SERVICES

## 21. Azure Database for PostgreSQL

### What is Azure Database for PostgreSQL?

It is a managed relational database service based on PostgreSQL.

### Why do we use it?
- Store structured data.
- Manage application transactions.
- Support SQL queries.
- Avoid manually managing database servers.
- Enable managed backups and maintenance capabilities.

### How does it work?

Your application connects to a PostgreSQL server.

The server stores data inside databases, tables and rows.

### Important components

- Server.
- Database.
- Tables.
- Users.
- Networking.
- Backup.
- High availability.
- Storage.

### Real-world example

Your e-commerce application stores:

- Customer details.
- Product details.
- Orders.
- Payments.
- Delivery information.

PostgreSQL manages this structured data.

### Create a database

```sql
CREATE DATABASE abc;
```

Connect to it:

```sql
\c abc
```

Create a table:

```sql
CREATE TABLE users (
    sno SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    city VARCHAR(100)
);
```

Insert records:

```sql
INSERT INTO users (name, city)
VALUES
('Ravi Kumar', 'Hyderabad'),
('Ayesha Khan', 'Bangalore'),
('John Paul', 'Delhi');
```

Read records:

```sql
SELECT * FROM users;
```

### Important production considerations

- Use private networking wherever possible.
- Enable encryption.
- Use managed identities or secure authentication where supported.
- Store credentials in Key Vault.
- Configure backups.
- Enable high availability based on requirements.
- Restrict database access.

**Interview takeaway:** Azure Database for PostgreSQL = Managed relational database.

---

## 22. Azure Database for MySQL

### What is it?

A managed relational database service that provides MySQL database hosting in Azure.

### Why do we use it?

- Store structured application data.
- Support MySQL-based applications.
- Reduce database administration overhead.
- Enable managed backup and maintenance capabilities.

### Real-world example

A WordPress application uses MySQL to store:
- Users.
- Posts.
- Comments.
- Website configuration.

Azure can host the managed MySQL database while the web application runs separately.

**Interview takeaway:** Azure Database for MySQL = Managed MySQL database service.

---

# MODULE 9: NETWORKING AND SECURITY

## 23. Virtual Network (VNet)

### What is a VNet?

A Virtual Network is a private network environment in Azure where cloud resources communicate securely.

### Why do we use it?
- Isolate resources.
- Control network communication.
- Create subnets.
- Connect cloud and on-premises networks.
- Implement private networking.

### Important components

| Component | Purpose |
|---|---|
| VNet | Private network |
| Subnet | Network segmentation |
| NSG | Traffic filtering |
| Route Table | Controls traffic routes |
| Public IP | Internet-facing connectivity |
| Private IP | Internal communication |

### Real-world example

For a three-tier application, create:

- Web subnet.
- Application subnet.
- Database subnet.
- Bastion subnet.

Each subnet has a separate networking purpose.

### Example CIDR

```text
VNet: 10.0.0.0/16

Web: 10.0.1.0/24

App: 10.0.2.0/24

Database: 10.0.3.0/24
```

**Interview takeaway:** VNet = Private networking environment in Azure.

---

## 24. VPN Gateway

### What is VPN Gateway?

VPN Gateway enables secure encrypted connectivity between Azure virtual networks and external networks.

### Why do we use it?
- Connect on-premises infrastructure to Azure.
- Connect remote offices.
- Establish site-to-site connectivity.
- Enable point-to-site access.

### How does it work?

Imagine a company has an office in Hyderabad and workloads hosted in Azure.

A VPN Gateway creates an encrypted network connection between the office network and Azure VNet.

### Important components

- Virtual Network.
- Gateway Subnet.
- Public IP.
- Virtual Network Gateway.
- Local Network Gateway.
- VPN Connection.
- Shared authentication configuration.

### Real-world example

A company employee working from the office needs to access a private Azure database.

VPN connectivity allows authorized network communication without exposing the database publicly.

**Interview takeaway:** VPN Gateway = Secure encrypted connection between networks.

---

## 25. Network Security Group (NSG)

### What is NSG?

A Network Security Group filters network traffic using inbound and outbound security rules.

### Why do we use it?
- Control access to VMs.
- Restrict unwanted connections.
- Allow required ports.
- Improve network security.

### Real-world example

A web server requires:
- HTTP: Port 80.
- HTTPS: Port 443.
- SSH: Port 22, restricted to trusted administrator IPs.

Configure NSG rules to permit only the required traffic.

**Interview takeaway:** NSG = Firewall rules for Azure network traffic.

---

## 26. Azure Entra ID

### What is Azure Entra ID?

Microsoft Entra ID is Microsoft's cloud-based identity and access management service.

### Why do we use it?
- Authenticate users.
- Manage identities.
- Control application access.
- Implement Single Sign-On.
- Enforce access policies.

### Important concepts

| Concept | Purpose |
|---|---|
| User | Individual identity |
| Group | Collection of users |
| Role | Defines permissions |
| Service Principal | Application identity |
| Managed Identity | Azure-managed identity for resources |
| MFA | Additional authentication factor |

### Real-world example

A DevOps engineer needs permission to deploy Terraform infrastructure.

Instead of sharing administrator credentials, configure an appropriate identity and assign the minimum required Azure permissions.

**Interview takeaway:** Entra ID = Identity and access management.

---

## 27. Azure Key Vault

### What is Key Vault?

Azure Key Vault securely stores and manages secrets, keys and certificates.

### Why do we use it?
- Store database passwords.
- Store API keys.
- Manage certificates.
- Protect encryption keys.
- Avoid hardcoding credentials.

### Real-world example

Your application requires a database password.

Instead of writing the password directly inside Terraform or application code, retrieve it securely from Key Vault using an authorized identity.

**Interview takeaway:** Key Vault = Secure storage for secrets, keys and certificates.

---

## 28. Microsoft Defender for Cloud

### What is Defender for Cloud?

It is a cloud security platform that helps assess security posture and detect threats across cloud environments.

### Why do we use it?
- Identify security weaknesses.
- Detect potential threats.
- Assess cloud security posture.
- Receive security recommendations.
- Improve compliance.

### Real-world example

A VM has an exposed management port.

Defender for Cloud can identify security risks and provide recommendations to improve the configuration.

**Interview takeaway:** Defender for Cloud = Cloud security posture and threat protection.

---

## 29. Azure Front Door and WAF

### What is Azure Front Door?

Azure Front Door is a global application delivery service that provides routing, acceleration and availability for web applications.

### Why do we use it?
- Global traffic routing.
- Improve application performance.
- Support application availability.
- Integrate web application security.

### What is WAF?

Web Application Firewall protects web applications against common HTTP-based attacks.

### Why do we use WAF?
- Protect against SQL injection.
- Protect against cross-site scripting.
- Filter malicious HTTP requests.
- Apply security rules.

### Real-world example

A global shopping application receives requests from customers worldwide.

Azure Front Door routes users to suitable application endpoints, while WAF rules help filter malicious requests.

**Interview takeaway:**
- Front Door = Global application traffic management.
- WAF = Web application protection.

---

# MODULE 10: INFRASTRUCTURE AS CODE

## 30. Terraform on Azure

### What is Terraform?

Terraform is an Infrastructure as Code tool used to create, update and manage cloud infrastructure through configuration files.

### Why do we use it?
- Automate infrastructure provisioning.
- Maintain reusable configurations.
- Track infrastructure changes.
- Support version control.
- Create repeatable environments.

### How does it work?

You write infrastructure definitions in `.tf` files.

Terraform compares the desired configuration with the current infrastructure and generates an execution plan.

### Important Terraform commands

```bash
terraform init

terraform validate

terraform fmt

terraform plan

terraform apply

terraform destroy
```

### Important concepts

| Concept | Purpose |
|---|---|
| Provider | Connects Terraform to Azure |
| Resource | Creates infrastructure |
| Variable | Accepts dynamic input |
| Output | Displays resource information |
| Module | Reusable Terraform code |
| State | Tracks managed infrastructure |
| Backend | Stores state remotely |
| Data Source | Reads existing infrastructure |

### Azure Terraform setup

1. Install Azure CLI.
2. Authenticate with Azure.
3. Install Terraform.
4. Configure AzureRM provider.
5. Write Terraform configuration.
6. Initialize Terraform.
7. Validate configuration.
8. Review execution plan.
9. Apply infrastructure.

### Example provider

```hcl
provider "azurerm" {
  features {}
  subscription_id = var.subscription_id
}

variable "subscription_id" {
  type = string
}
```

### Create Resource Group

```hcl
resource "azurerm_resource_group" "example" {
  name     = "raham-resources"
  location = "East US"
}
```

### Create Storage Account

```hcl
resource "azurerm_storage_account" "example" {
  name                     = "rahamsirtorageacct"
  resource_group_name      = azurerm_resource_group.example.name
  location                 = azurerm_resource_group.example.location
  account_tier             = "Standard"
  account_replication_type = "GRS"

  tags = {
    environment = "staging"
  }
}
```

### Create Storage Container

```hcl
resource "azurerm_storage_container" "example" {
  name                  = "container1"
  storage_account_id    = azurerm_storage_account.example.id
  container_access_type = "private"
}
```

### Important: Remote Backend

**What is a Terraform Backend?**

A backend defines where Terraform stores its state file.

**Why do we use an Azure Storage Backend?**

- Share state across team members.
- Maintain centralized state.
- Support collaborative deployments.
- Protect state with appropriate access controls.

Example initialization:

```bash
terraform init \
  -backend-config="storage_account_name=tfproject" \
  -backend-config="container_name=tfcontainer" \
  -backend-config="key=terraform.tfstate"
```

Production setup should also configure state locking through the supported AzureRM backend mechanism, appropriate access controls and state protection.

**Interview takeaway:** Terraform = Automate cloud infrastructure using code.

---

# MODULE 11: AZURE DEVOPS AND CI/CD

## 31. Azure DevOps

### What is Azure DevOps?

Azure DevOps is a platform that provides development collaboration, source control, build automation and deployment capabilities.

### Why do we use it?
- Manage source code.
- Automate application builds.
- Run automated tests.
- Build and push Docker images.
- Deploy applications.
- Implement CI/CD.

### Important components

| Component | Purpose |
|---|---|
| Azure Repos | Source code management |
| Azure Pipelines | CI/CD automation |
| Azure Boards | Work tracking |
| Azure Test Plans | Testing management |
| Azure Artifacts | Package management |
| Service Connection | Connect external services securely |

### Real-world example

A developer pushes Java code to Azure Repos.

Azure Pipeline automatically:
1. Downloads source code.
2. Builds Java application.
3. Executes tests.
4. Builds Docker image.
5. Pushes image to Docker Hub or ACR.
6. Deploys the application.

**Interview takeaway:** Azure DevOps = Platform to manage software development and delivery.

---

## 32. Azure DevOps Service Connection

### What is a Service Connection?

A Service Connection establishes an authenticated connection between Azure DevOps and an external service such as Azure Resource Manager or Docker Hub.

### Why do we use it?
- Authenticate deployment pipelines.
- Access Azure resources.
- Push Docker images.
- Avoid manually entering credentials in every task.

### How does it work?

Azure DevOps uses a configured identity and authentication method to communicate with Azure.

For production, prefer Workload Identity Federation where supported instead of long-lived client secrets.

### Hands-on

1. Open Azure DevOps.
2. Select Project Settings.
3. Open Service Connections.
4. Select New Service Connection.
5. Select Azure Resource Manager.
6. Choose the authentication method.
7. Configure appropriate permissions.
8. Verify the connection.

**Interview takeaway:** Service Connection = Secure bridge between Azure DevOps and external services.

---

## 33. Azure Pipelines

### What is an Azure Pipeline?

Azure Pipelines is a CI/CD service used to automate application building, testing and deployment.

### Why do we use it?
- Automate builds.
- Execute tests.
- Build Docker images.
- Deploy applications.
- Reduce manual work.

### Important concepts

| Component | Purpose |
|---|---|
| Pipeline | Complete automation workflow |
| Stage | Major workflow phase |
| Job | Collection of steps |
| Step | Individual task |
| Agent | Executes pipeline jobs |
| Trigger | Starts pipeline execution |
| Variable | Stores configuration values |

### Real-world example

Java application delivery:

```text
Developer Push
      |
      v
Azure Repos
      |
      v
Azure Pipeline
      |
      v
Maven Build
      |
      v
Unit Testing
      |
      v
Docker Build
      |
      v
Docker Push
      |
      v
AKS Deployment
```

### Example YAML

```yaml
trigger:
  - master

pool:
  vmImage: ubuntu-latest

stages:
  - stage: Build
    jobs:
      - job: MavenBuild
        steps:
          - checkout: self

          - task: Maven@4
            inputs:
              mavenPomFile: pom.xml
              goals: clean package
```

### Docker build and push

```yaml
- task: Docker@2
  displayName: Build Docker Image
  inputs:
    command: build
    repository: raham/application
    dockerfile: '**/Dockerfile'
    containerRegistry: dockerhub-service-connection
    tags: |
      latest
      $(Build.BuildId)
```

**Interview takeaway:** Azure Pipeline = Automate build, test and deployment.

---

## 34. Self-hosted Agent

### What is a Self-hosted Agent?

A self-hosted agent is a machine that you manage and configure to execute Azure DevOps pipeline jobs.

### Why do we use it?
- Use custom tools.
- Access private networks.
- Control the execution environment.
- Reuse specific build dependencies.

### Real-world example

Your application must deploy to a private AKS cluster.

You configure a self-hosted agent inside a network that can access the cluster.

The pipeline executes deployment commands through that agent.

**Interview takeaway:** Self-hosted Agent = Your own machine executing pipeline jobs.

---

# MODULE 12: SERVICE LEVEL MANAGEMENT

## 35. SLA, SLI and SLO

These three concepts are important in production DevOps and SRE.

### What is SLA?

SLA stands for Service Level Agreement.

It is a formal commitment about the level of service provided to customers.

Example: A cloud service provider commits to a particular availability percentage.

### What is SLI?

SLI stands for Service Level Indicator.

It is the actual measurement of service performance.

Examples:
- Availability.
- Latency.
- Error rate.
- Throughput.

### What is SLO?

SLO stands for Service Level Objective.

It is the target value you want your service to achieve.

Example:

Target availability = 99.95%.

### Simple comparison

| Term | Meaning | Example |
|---|---|---|
| SLA | Promise | Contractual availability |
| SLI | Measurement | Actual availability |
| SLO | Target | 99.95% availability |

### Real-world example

Your shopping application has:

- SLO: 99.95% availability.
- SLI: Actual measured availability.
- SLA: Contractual commitment to customers.

**Interview takeaway:**
- SLA = Promise.
- SLI = Measurement.
- SLO = Target.

---

# MODULE 13: REAL-WORLD PROJECT

## 36. Azure Three-Tier Architecture

### What is Three-Tier Architecture?

Three-tier architecture separates an application into three logical layers:

1. Presentation Layer.
2. Application Layer.
3. Database Layer.

### Why do we use it?
- Improve security.
- Separate responsibilities.
- Scale application components independently.
- Simplify maintenance.
- Improve architecture flexibility.

### Architecture

```text
              USERS
                |
                v
         AZURE FRONT DOOR
                |
                v
          WEB SUBNET
                |
          WEB SERVERS
                |
                v
          APP SUBNET
                |
         APPLICATION
             SERVERS
                |
                v
          DATABASE SUBNET
                |
          POSTGRESQL DB
```

### Required Azure resources

| Resource | Purpose |
|---|---|
| Resource Group | Organize infrastructure |
| VNet | Private network |
| Web Subnet | Host web layer |
| App Subnet | Host application layer |
| Database Subnet | Database networking |
| NSG | Control network access |
| VM / VMSS | Compute infrastructure |
| Load Balancer | Distribute traffic |
| Database | Store application data |
| Key Vault | Store secrets |
| Azure Monitor | Monitor resources |

### Implementation steps

**Step 1:** Create Resource Group.

**Step 2:** Create VNet.

**Step 3:** Create three subnets:
- Web
- Application
- Database

**Step 4:** Configure NSG rules.

**Step 5:** Deploy web servers.

**Step 6:** Deploy application servers.

**Step 7:** Create managed database.

**Step 8:** Configure secure database connectivity.

**Step 9:** Configure Load Balancer or Front Door.

**Step 10:** Configure monitoring and alerts.

**Step 11:** Deploy application.

**Step 12:** Validate end-to-end connectivity.

### Production security considerations

- Keep databases private.
- Avoid public SSH/RDP access.
- Use Bastion or controlled administration access.
- Use managed identities.
- Store secrets in Key Vault.
- Enable backups.
- Configure monitoring and alerts.
- Use availability zones where supported.
- Apply least-privilege access.

**Interview takeaway:** Three-Tier Architecture = Separate frontend, backend and database responsibilities.

---

# MODULE 14: QUICK INTERVIEW REVISION

## Azure Services – AWS Comparison

| Azure | AWS |
|---|---|
| Virtual Machine | EC2 |
| VM Image | AMI |
| VM Scale Sets | Auto Scaling Groups |
| Blob Storage | S3 |
| Azure Monitor | CloudWatch |
| ARM Templates | CloudFormation |
| Azure Kubernetes Service | EKS |
| Azure Container Registry | ECR |
| Azure Virtual Network | VPC |
| Network Security Group | Security Group / Network ACL concepts |
| Azure Load Balancer | Elastic Load Balancing |
| Azure CLI | AWS CLI |
| Azure Entra ID | IAM identity capabilities (not a complete one-to-one match) |
| Azure Key Vault | AWS Secrets Manager / KMS (different functions) |
| Azure Database for PostgreSQL | Amazon RDS for PostgreSQL |
| Azure DevOps | AWS developer tooling (no exact single equivalent) |
| Azure Front Door | CloudFront and related traffic-routing capabilities |

---

# MODULE 15: ONE-LINE DEFINITIONS

| Topic | Beginner-friendly definition |
|---|---|
| Resource Group | Container for cloud resources |
| VM | Computer in the cloud |
| Image | Reusable server template |
| Vertical Scaling | Increase server capacity |
| VMSS | Automatically scale VM instances |
| Managed Disk | VM hard drive |
| Snapshot | Point-in-time disk copy |
| Storage Account | Cloud storage foundation |
| Blob | Object or file storage |
| SAS | Temporary storage access |
| Storage Tier | Data storage cost/access level |
| Lifecycle Management | Automate data movement and deletion |
| Object Replication | Copy objects between storage accounts |
| Versioning | Keep previous file versions |
| Static Website | Host frontend files |
| Azure Monitor | Monitor cloud resources |
| ARM | Azure resource management |
| ARM Template | JSON infrastructure definition |
| Load Balancer | Distribute network traffic |
| Azure CLI | Manage Azure using commands |
| AKS | Managed Kubernetes |
| ACR | Private container image registry |
| App Service | Managed web application hosting |
| PostgreSQL | Relational database |
| VNet | Private cloud network |
| VPN Gateway | Encrypted network connectivity |
| NSG | Network traffic filtering |
| Entra ID | Identity management |
| Key Vault | Secure secrets management |
| Defender for Cloud | Cloud security protection |
| Front Door | Global application traffic delivery |
| WAF | Protect web applications |
| Terraform | Infrastructure as Code |
| Azure DevOps | Software delivery platform |
| Service Connection | Secure external service authentication |
| Pipeline | Automated build and deployment |
| Agent | Executes pipeline jobs |
| SLA | Service commitment |
| SLI | Service measurement |
| SLO | Service target |

---

# IMPORTANT PRODUCTION NOTES

These notes are designed for learning and practical implementation. Before using examples in production:

1. Never hardcode passwords, subscription IDs or client secrets in Terraform files or Git repositories.
2. Use Azure Key Vault and secure identity-based authentication.
3. Prefer modern Terraform resources and supported provider versions.
4. Validate networking, firewall rules and database connectivity before deployment.
5. Use remote Terraform state with appropriate security and locking.
6. Configure backups and disaster recovery according to business requirements.
7. Review resource SKUs, regional availability and cost before provisioning.
8. Use least-privilege RBAC permissions.
9. Validate Terraform with `terraform fmt`, `terraform validate` and `terraform plan`.
10. Review destructive operations before executing `terraform destroy`.

**Important:** Some source notes contain abbreviated or incomplete steps, particularly billing alarms, application services, ACR and certain database/network configurations. Those areas need additional hands-on validation before treating them as complete deployment procedures.

---

# FINAL LEARNING ROADMAP

| Phase | Topics | Goal |
|---|---|---|
| 1 | Azure Fundamentals | Understand cloud concepts |
| 2 | VM, Images, VMSS | Master compute |
| 3 | Storage and Disks | Master cloud storage |
| 4 | Monitor and Alerts | Master observability |
| 5 | VNet, NSG, VPN | Master networking |
| 6 | Entra ID, Key Vault | Master security |
| 7 | AKS and ACR | Master containers |
| 8 | Databases | Understand managed databases |
| 9 | Terraform | Automate infrastructure |
| 10 | Azure DevOps | Automate CI/CD |
| 11 | Three-Tier Project | Build production-style architecture |

**Final goal:** Understand every Azure service, know why it exists, know how it works, and be able to implement it through the Azure Portal, CLI and Terraform.

**DEVOPSBYRAHAM – LEARN IT. BUILD IT. AUTOMATE IT.**
