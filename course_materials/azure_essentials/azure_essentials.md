
---

# Azure Concepts

---


## Introduction

- **Regions and Availability Zones:** An Azure region is a geographic area, not a country; one country may contain several regions. Azure has more than 60 regions. A region may have one or three Availability Zones—groups of datacenters—depending on physical and capacity constraints. Azure customers select a region or, where supported, a zone; they don’t select individual datacenters.
- **Resilience and deployment:** Some services, such as storage accounts in the example, are deployed at the regional level. Others, such as virtual machines, can be placed in specific zones. Distributing VMs across zones can improve an application’s availability.
- **Governance hierarchy:** Azure resources are organized through management groups, subscriptions, resource groups, and individual resources, under the identity and access system.
- **Azure Resource Manager (ARM):** ARM is the common deployment control plane. Deployments from the portal, PowerShell, CLI, REST APIs, IDEs, or Terraform ultimately send requests to ARM. ARM handles authentication and authorization, then coordinates with the relevant Azure service.

## Azure Regions and Availability zones

1. **Start with Azure regions**
   - A **region** is a geographic area where Azure operates infrastructure.
   - It is **not the same as a country**: a country can contain multiple regions, such as East US and West US.
   - Azure has more than 60 regions worldwide.

2. **Understand Availability Zones**
   - Within some regions, Azure groups datacenters into **Availability Zones**.
   - Zones are separate locations within the same region, designed to help services remain available if one zone has a problem.
   - Azure customers typically choose a **region** or, when a service supports it, a **zone**—not an individual datacenter.

3. **Recognize that regions have different zone counts**
   - A region may have one or three zones. The video gives East US as an example of a region with three and South India as one with a single zone.
   - The number depends on practical factors such as available land and the ability to build separate facilities. Azure’s model doesn’t require every region to have two or three zones.

4. **Check how a service handles location**
   - Some services are deployed at the **region level**. The video uses a storage account as an example.
   - Other services let you select a specific zone. With virtual machines, for instance, you can place VMs in different zones within the same region.

5. **Use zones to improve application availability**
   - Imagine an application running on VMs in Zone 1, Zone 2, and Zone 3.
   - If one zone becomes unavailable, VMs in the other zones may continue serving the application. Zone placement can therefore improve resilience, though the application and its supporting services also need to be designed for it.

## Azure governance hierarchy

Azure’s governance hierarchy organizes resources so you can apply access, policy, and management consistently. From broadest scope to most specific, it is:

1. **Tenant / root management group**
   - The tenant is the organization’s Microsoft Entra ID directory (formerly Azure Active Directory).
   - At the top of the Azure management hierarchy is the **root management group**, which contains the organization’s management groups and subscriptions.

2. **Management groups**
   - Optional containers for organizing multiple subscriptions—for example, by department, business unit, or environment.
   - Governance settings applied here can flow down to the subscriptions and resources beneath them.

3. **Subscriptions**
   - Containers for Azure resources and a key boundary for billing, quotas, and access management.
   - An organization may use separate subscriptions for production and development, or for different teams.

4. **Resource groups**
   - Containers for related resources within a subscription, such as the components of one application.
   - They’re useful for managing resources together, though resources in one resource group don’t have to share the same lifecycle.

5. **Resources**
   - The individual Azure services you create, such as virtual machines, storage accounts, and virtual networks.

**How governance applies:** Azure role-based access control (RBAC) and Azure Policy can be assigned at supported scopes in this hierarchy. Their settings can be inherited by the levels below, so an organization can set broad rules centrally and add more specific controls farther down.

**Example:** A company could place its subscriptions in a “Production” management group, put an application’s resources in a resource group within a subscription, and apply company-wide policies at the management-group level.

**Important distinction:** Microsoft Entra ID ( formerly Azure Active Directory) provides identities and authentication, but it is not a level between the tenant and management groups. It works alongside the Azure resource hierarchy to determine who can access resources.


## Azure Resource Manager

**Azure Resource Manager (ARM)** is the common control plane for deploying and managing Azure resources.
Whether you use the Azure portal, PowerShell, CLI, REST APIs, an IDE, or Terraform, your deployment request ultimately goes through ARM.ARM checks authentication and authorization, then coordinates with the relevant Azure service to carry out the request.

**Putting it together:** Choose a region based on where you need resources; use zones where supported to improve resilience; organize resources through Azure’s governance hierarchy; and use ARM-backed tools to deploy and manage them.


---

# Azure Console Demo

---

Here’s a step-by-step walkthrough of what the demo covers:

1. **Start with an Azure account**
   - The demo explains that new users can begin with an Azure free trial, which may include credits and access to selected free services.
   - You sign in to the Azure portal at **portal.azure.com**.

2. **Find services in the portal**
   - You can start creating resources through **Create a resource** or search directly for a service, such as **Virtual machines**.
   - The portal’s **favorites** feature lets you pin commonly used services for quicker access.

3. **Review the identity foundation**
   - The demo introduces Azure Active Directory—now called **Microsoft Entra ID**—as the place to manage users, groups, application registrations, and domains.
   - A new tenant receives a default `*.onmicrosoft.com` domain and can add a custom domain.
   - Identity is connected to resource access, but it’s helpful to distinguish it from the resource hierarchy: Entra ID manages identities; management groups, subscriptions, resource groups, and resources organize Azure resources.

4. **Explore management groups**
   - Management groups are optional containers for organizing multiple subscriptions.
   - The demo shows the tenant’s default root group and explains how additional groups can help structure an organization’s Azure environment.

5. **Understand subscriptions and costs**
   - Subscriptions contain Azure resources and are important scopes for access, usage, and billing.
   - The demo shows how to review costs, charges, invoices, and billing information, including cost breakdowns by resource.

6. **Create a resource group**
   - A resource group is a required container for Azure resources within a subscription.
   - The demo creates one named **Great Learning**.
   - It also explains that a resource group has a **region** for its metadata. The resources inside it can be deployed in other regions.

7. **Apply tags for organization**
   - Tags are name-value labels attached to resources—for example, `department=finance`.
   - They help categorize and report on resources, including viewing costs by tag when cost-management data supports it.

8. **Create a storage account**
   - During setup, you select the subscription and resource group, choose a unique account name, pick the storage account’s location, and apply tags.
   - The demo illustrates that the storage account can be in a different region from the resource group.
   - It also discusses storage capacity limits and the pay-for-what-you-use model. Exact limits and pricing can change, so check current Azure documentation for up-to-date figures.

9. **Connect the steps to Azure Resource Manager**
   - The demo recaps that Azure Resource Manager (ARM) processes resource deployments and management requests made through the portal and other tools.

10. **Preview Availability Zones**
   - The session finishes by pointing toward Availability Zones as a next topic: they’re a way to distribute supported resources across separate locations within a region for resilience.

----