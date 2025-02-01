# Creating a Virtual Machine Scale Set (VMSS)

Virtual Machine Scale Sets (VMSS) let you deploy and manage a group of identical VMs as a single resource. They ensure high availability and scalability by automatically increasing or decreasing the number of instances based on demand or schedules.

---

## Why Use a Virtual Machine Scale Set?

- **Scalability:**  
    Automatically adjust the number of VMs according to your application load.
    
- **High Availability:**  
    Distribute VM instances across multiple availability zones to improve reliability.
    
- **Cost-Efficiency:**  
    Only pay for the resources you need by scaling in and out as required.
    
- **Simplified Management:**  
    Manage a group of VMs as a single entity using a scale set model.
    

---

## Architecture Overview

### 1. Core Concept

A **Virtual Machine Scale Set (VMSS)** is a service that enables you to deploy and manage a group of identical virtual machines (VMs) in Azure. By treating the group as a single resource, VMSS simplifies management, supports automatic scaling based on demand, and ensures high availability by distributing instances across multiple availability zones.

### 2. Key Architectural Components

#### A. Compute Instances

- **Uniformity:**  
    Every VM instance is created from the same configuration (same OS, application code, startup script), ensuring consistency.
    
- **Instance Size and Zones:**  
    In this design, each instance is a cost-effective **Standard_B1s** VM. The instances are distributed across zones 1, 2, and 3 to provide resilience in case of a localized failure.
    

#### B. Auto Scaling and Orchestration

- **Scaling Policies:**  
    The VMSS monitors metrics such as CPU usage. When CPU usage exceeds 75%, the scale set automatically adds instances (scaling out up to a maximum of 3). Conversely, if CPU usage drops below 20%, it scales in (down to a minimum of 2).
    
- **Uniform Orchestration Mode:**  
    This mode ensures that all instances adhere to the same configuration defined in the scale set model (e.g., VM size, disk configuration). This simplifies both scaling and overall management.
    

#### C. Load Balancing and Traffic Distribution

- **Public Load Balancer:**  
    A dedicated load balancer (named **tech501-haashim-sparta-app-lb**) distributes incoming HTTP traffic (port 80) evenly across the VM instances.
    - **Health Probes:** Periodic HTTP probes (on port 80, path `/`) monitor instance health.
    - **NAT Rules for SSH:** Instead of exposing each VM directly, NAT rules (starting at port 50000) allow secure SSH access to individual instances through the load balancer.

#### D. Network and Security Configuration

- **Networking:**  
    The VMSS is deployed into an existing Virtual Network (e.g., **tech501-haashim-2-subnet-vnet**) using the **public-subnet** (address range 10.0.2.0/24), ensuring that instances have proper connectivity.
    
- **Network Security Group (NSG):**  
    An NSG (named **tech501-haashim-sparta-app-allow-http-ssh-3000**) is applied to control inbound traffic. It permits only HTTP (port 80) and SSH (port 22) traffic to the VM instances.
    

#### E. Health and Auto-Repair Mechanisms

- **Health Extension:**  
    The built-in health monitoring extension uses an HTTP probe (on port 80, path `/`) to regularly check the health of each instance.
    
- **Auto Repairs Policy:**  
    If an instance becomes unhealthy, the auto repair policy (with a 10-minute grace period) automatically replaces or reimages it to ensure the scale set remains healthy and that startup scripts (such as those starting your Node.js app with PM2) run correctly.
    

#### F. Initialization and Startup

- **User Data Script:**  
    Each VM runs an encoded startup script upon provisioning. For example, the script might be:
    
    bash
    
    Copy
    
    `#!/bin/bash cd /repo/app pm2 start app.js`
    
    This ensures that the application starts automatically on each instance.

#### G. Administrative Credentials

- **Secure Access:**  
    All VM instances are accessed using the SSH key **tech-501-haashim-az-key** and the username **adminuser**, ensuring secure, key-based authentication.

---

## Parameters File Overview

The parameters file customizes the deployment template. Key parameters include:

- **Location:**  
    Deploy resources in the **uksouth** Azure region.
    
- **OS Disk Type:**  
    Uses **StandardSSD_LRS** to balance performance and cost.
    
- **Networking:**
    
    - **Virtual Network:** References an existing VNet (e.g., `tech501-haashim-2-subnet-vnet`).
    - **Subnet:** Uses the **public-subnet** within that VNet.
    - **Network Security Group (NSG):** Applies rules from **tech501-haashim-sparta-app-allow-http-ssh-3000** to control inbound HTTP and SSH traffic.
- **Load Balancer:**
    
    - **Name:** `tech501-haashim-sparta-app-lb`
    - **Backend Pool Name:** `bepool`
    - **Ports:**
        - Frontend & backend ports: **80** (HTTP)
        - NAT Rule Ports: Starting at **50000** (for SSH access)
    - **Protocol:** TCP
- **VM Scale Set:**
    
    - **Name:** `tech501-haashim-sparta-app-vmss`
    - **Instance Count:** Starts with **2 instances**
    - **Instance Size:** **Standard_B1s** for cost-effective performance
    - **Zones:** Distributes VMs across zones **1, 2, and 3**
    - **Scaling Policies:**
        - **Auto Scaling:** Minimum 2 and maximum 3 instances
        - **Scale-Out Rule:** Triggered by CPU usage exceeding 75%
        - **Scale-In Rule:** Triggered by CPU usage dropping below 20%
    - **Upgrade Policy:** Set to **Manual** for controlled updates.
- **Admin Credentials:**
    
    - **Username:** `adminuser`
    - **SSH Key:** Use **tech-501-haashim-az-key** from the Azure store.
- **Health Extension:**
    
    - **Protocol:** HTTP
    - **Port:** 80
    - **Request Path:** `/`
- **Auto Repairs Policy:**
    
    - **Enabled:** true
    - **Grace Period:** 10 minutes (PT10M) before initiating repairs
    - **Action:** Replace faulty instances.
- **User Data (Custom Script):**
    
    - **Value:**
        
        bash
        
        Copy
        
        `#!/bin/bash cd /repo/app pm2 start app.js`
        
    - **Purpose:** Navigates to the application directory and starts the app using PM2.

---

## Step-by-Step Guide to Creating the VM Scale Set

### Prerequisites

- **Existing Virtual Network (VNet):**  
    Ensure you have a VNet named **tech501-haashim-2-subnet-vnet** with a subnet called **public-subnet**.
    
- **Network Security Group (NSG):**  
    Ensure **tech501-haashim-sparta-app-allow-http-ssh-3000** exists with inbound rules for HTTP and SSH.
    
- **Load Balancer:**  
    A new load balancer will be created as part of this setup.
    
- **User Data Script:**  
    Prepare and, if necessary, encode your startup script (e.g., `sparta-app-first-deploy.sh`).
    

---

### 1. Orchestration Mode

- **Uniform Orchestration Mode:**  
    Use Uniform mode to take advantage of simplified scaling and management. The scale set model defines attributes (such as VM size and disk configuration) that apply to every instance, and scaling is handled automatically.

---

### 2. Create a New Load Balancer

#### A. Navigate to the Azure Portal

1. Sign in to the Azure Portal.
2. Click **"Create a resource"** in the upper left corner.
3. Search for **"Load Balancer"** and select it.
4. Click **"Create"**.

#### B. Configure the Load Balancer

- **Basic Settings:**
    
    - **Name:** `tech501-haashim-sparta-app-lb`
    - **SKU:** Standard
    - **Type:** Public
- **Frontend IP Configuration:**
    
    - **Name:** PublicIPAddress
    - **IP Version:** IPv4
    - **Public IP Address:** Create a new public IP or select an existing one.
- **Backend Pool Configuration:**
    
    - **Name:** `bepool`  
        _(Leave empty initially; it will be associated with the VM Scale Set later.)_
- **Health Probes:**
    
    - **Name:** `healthprobe`
    - **Protocol:** HTTP
    - **Port:** 80
    - **Path:** `/`
    - **Interval:** 15 seconds
    - **Unhealthy Threshold:** 2
- **Load Balancing Rules:**
    
    - **Name:** `httpRule`
    - **Frontend IP Address:** Select PublicIPAddress.
    - **Backend Pool:** Select `bepool`.
    - **Protocol:** TCP
    - **Frontend Port:** 80
    - **Backend Port:** 80
    - **Health Probe:** Select `healthprobe`.
    - **Idle Timeout:** 5 minutes
    - **Enable Floating IP:** Disabled
- **NAT Rules for SSH Access:**
    
    - **Name:** `SSH_NAT`
    - **Frontend IP Address:** Select PublicIPAddress.
    - **Protocol:** TCP
    - **Frontend Port Range:** 50000–50099
    - **Backend Port:** 22
    - **TCP Reset:** Enabled

#### C. Review and Create

- Review your load balancer settings.
- Click **"Create"** to deploy the load balancer.

> **Explanation:**  
> The load balancer distributes incoming HTTP traffic across VM instances, uses health probes to monitor instance health, and employs NAT rules to enable secure SSH access without exposing each VM directly to the Internet.

---

### 3. Configure Network Interface (NIC) Settings for the Scale Set

- **Subnet Configuration:**  
    Assign the **public-subnet** (address range: 10.0.2.0/24) so that VM instances can communicate and access necessary resources.
    
- **Associate NSG:**  
    In the NIC settings under **"Network security group"**, choose the existing NSG **tech501-haashim-sparta-app-allow-http-ssh-3000**.
    

> **Explanation:**  
> This ensures that only HTTP and SSH traffic is allowed as defined in your NSG rules.

---

### 4. Configure Instance Details

- **License Type:**  
    Select **"Other"** when your VM does not require a specific license.

> **Explanation:**  
> Choosing the proper license type ensures compliance and correct billing.

---

### 5. Define the Scaling Policy

- **Scaling Mode:** Auto
    
- **Scaling Rules:**
    
    - **Minimum Instances:** 2
    - **Maximum Instances:** 3
- **Scale-Out Rule:**
    
    - **Condition:** CPU usage > 75%
    - **Action:** Increase instance count (e.g., adjustment of +1)
    - **Cooldown:** 300 seconds
- **Scale-In Rule:**
    
    - **Condition:** CPU usage < 20%
    - **Action:** Decrease instance count (e.g., adjustment of –1)
    - **Cooldown:** 300 seconds

> **Explanation:**  
> These rules allow your application to handle increased load by scaling out and reduce costs by scaling in when demand decreases.

---

### 6. Health Monitoring and Auto Repairs

- **Enable Application Health Monitoring:**  
    Ensures that health checks (HTTP on port 80 with path `/`) continuously monitor each VM instance’s performance.
    
- **Configure Auto Repairs:**
    
    - **Enabled:** true
    - **Grace Period:** 10 minutes (PT10M)
    - **Action:** Replace faulty instances

> **Explanation:**  
> If an instance becomes unhealthy, Azure waits for 10 minutes before automatically repairing or replacing it, minimizing downtime.

---

### 7. Reimaging VM Scale Set Instances

- **When to Reimage:**  
    If the startup script (e.g., `pm2 start app.js`) only runs once on initial creation and does not execute on stop/start cycles, reimaging ensures the VM instances initialize correctly.
    
- **Steps to Reimage:**
    
    1. Navigate to the VM Scale Set (e.g., `tech501-haashim-sparta-app-vmss2`) in the Azure Portal.
    2. Under **Instances**, select an instance (e.g., `tech501-haashim-sparta-app-vmss2_0`).
    3. Click **"Reimage"** and confirm.
    4. Repeat for additional instances as needed.

> **Alternative Fix:**  
> Enable auto-healing to automatically detect and remediate unhealthy instances.

---

### 8. SSH Access via the Load Balancer

- **Why Use NAT via the Load Balancer?**  
    Direct SSH access to individual VM instances is not recommended. Using NAT rules via the load balancer provides controlled, secure access.
    
- **Steps to SSH:**
    
    1. Obtain the Public IP of the load balancer (**tech501-haashim-sparta-app-lb**).
    2. Determine the NAT port assigned for the desired instance (e.g., port 50000 for `tech501-haashim-sparta-app-vmss2_0`).
    3. Use the SSH command:
        
        bash
        
        Copy
        
        `ssh adminuser@<Load_Balancer_Public_IP> -p <NAT_Port>`
        
        _Example:_
        
        bash
        
        Copy
        
        `ssh adminuser@52.174.34.12 -p 50000`
        

> **Explanation:**  
> SSHing through the load balancer ensures secure access without exposing the VMs directly to the Internet.

---

### 9. Deallocating and Reimaging Unhealthy Instances

- **Identify Unhealthy Instances:**  
    Check the health status in the VM Scale Set overview.
    
- **Deallocate and Reimage:**
    
    1. Select the unhealthy instance.
    2. Click **"Stop"** to deallocate it.
    3. Click **"Reimage"** to refresh the instance.
    4. Confirm the process when prompted.

> **Explanation:**  
> Deallocating and reimaging resets the VM instance to a healthy state, ensuring that all startup scripts run correctly.

---

### 10. Deleting the VM Scale Set

- **Steps:**
    1. Navigate to the Resource Group containing the scale set.
    2. Select the VM Scale Set (e.g., `tech501-haashim-sparta-app-vmss`).
    3. Click **"Delete"** at the top.
    4. Confirm deletion by typing the scale set name.

> **Explanation:**  
> Deleting the VM Scale Set removes all associated instances and resources, preventing unnecessary charges.

---

### 11. Deleting the Load Balancer

- **Steps:**
    1. Navigate to the Resource Group with the load balancer.
    2. Select the load balancer (**tech501-haashim-sparta-app-lb**).
    3. Click **"Delete"** and confirm by typing the load balancer name.

> **Explanation:**  
> Removing the load balancer clears all related configurations (frontend IPs, backend pools, health probes, etc.) and stops any unintended traffic routing.

---

### 12. Verifying the VM Scale Set Deployment

- **Monitor Deployment:**  
    In the Resource Group, locate **tech501-haashim-sparta-app-vmss** and verify that two VM instances are running.
    
- **Test the Load Balancer:**
    
    1. Obtain the Public IP of **tech501-haashim-sparta-app-lb**.
    2. Open a web browser and navigate to `http://<Load_Balancer_Public_IP>/`.
    3. Confirm that the application loads and traffic is balanced across the VMs.
- **Verify Scaling Policies:**
    
    1. Simulate load (using tools such as Apache Bench) to push CPU usage above 75%.
    2. Verify that the scale set increases the instance count to three.
    3. Remove the load and check that the scale set scales back in to two instances.
- **Health Checks:**  
    Confirm that the health extension monitors the application and that auto repairs are replacing unhealthy instances as configured.
    

---

## Summary of Key Configurations

- **Orchestration Mode:**  
    Uniform mode for simplified management and scaling.
    
- **Scaling Policy:**  
    Auto scaling between 2 and 3 instances based on CPU thresholds (scale-out at 75% CPU, scale-in at 20% CPU).
    
- **Load Balancer:**
    
    - **Name:** `tech501-haashim-sparta-app-lb`
    - **Backend Pool:** `bepool`
    - **Health Probes:** Monitor instance health on port 80
    - **NAT Rules:** Facilitate SSH access through ports starting at 50000
- **Networking:**  
    VM instances are deployed into the **public-subnet** of the existing VNet and secured with the NSG **tech501-haashim-sparta-app-allow-http-ssh-3000**.
    
- **Health Monitoring & Auto Repairs:**  
    A health extension on port 80 and an auto repair policy with a 10-minute grace period ensure continuous availability.
    
- **User Data Script:**  
    Automates application startup using PM2 (e.g.,
    
    bash
    
    Copy
    
    `#!/bin/bash cd /repo/app pm2 start app.js ```)   to ensure each instance serves your application upon provisioning.`
    
- **Admin Credentials:**  
    Access is secured using the SSH key **tech-501-haashim-az-key** for the `adminuser` account.