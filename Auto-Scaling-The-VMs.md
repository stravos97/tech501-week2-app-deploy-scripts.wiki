# Creating a Virtual Machine Scale Set (VMSS)

Virtual Machine Scale Sets (VMSS) let you deploy and manage a group of identical VMs. They ensure high availability and scalability by automatically increasing or decreasing the number of instances based on demand or schedules.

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

## Parameters File Overview

The parameters file customizes the deployment template. Key parameters include:

- **Location:**  
    Deploy resources in the **uksouth** Azure region.
    
- **OS Disk Type:**  
    Uses **StandardSSD_LRS** to balance performance and cost.
    
- **Networking:**
    
    - **Virtual Network:** References an existing VNet (e.g., `tech501-haashim-2-subnet-vnet`).
    - **Subnet:** Uses the `public-subnet` within that VNet.
    - **Network Security Group (NSG):** Applies rules from `tech501-haashim-sparta-app-allow-http-ssh-3000` to control inbound HTTP and SSH traffic.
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
    - **SSH Key:** Use `tech-501-haashim-az-key` from the Azure store.
- **Health Extension:**
    
    - **Protocol:** HTTP
    - **Port:** 80
    - **Request Path:** `/`  
        Monitors application health via periodic HTTP checks.
- **Auto Repairs Policy:**
    
    - **Enabled:** true
    - **Grace Period:** 10 minutes (`PT10M`) before initiating repairs
    - **Action:** Replace faulty instances.
- **User Data (Custom Script):**
    
        
        `#!/bin/bash cd /repo/app pm2 start app.js`
        
    - **Purpose:** Navigates to the application directory and starts the app using PM2.

---

## Step-by-Step Guide to Creating the VM Scale Set

### Prerequisites

- **Existing Virtual Network (VNet):**  
    A VNet named `tech501-haashim-2-subnet-vnet` with a subnet called `public-subnet`.
    
- **Network Security Group (NSG):**  
    Ensure `tech501-haashim-sparta-app-allow-http-ssh-3000` exists with inbound rules for HTTP and SSH.
    
- **Load Balancer:**  
    A new load balancer will be created as part of the setup.
    
- **User Data Script:**  
    Prepare and encode your startup script (e.g., `sparta-app-first-deploy.sh`).
    

---

### 1. Orchestration Mode

- **Uniform Orchestration Mode:**  
    Use Uniform mode to take advantage of simplified scaling and management.  
    _The scale set model defines attributes (e.g., VM size, disk configuration) for all instances, and scaling is handled automatically._

---

### 2. Create a New Load Balancer

#### **A. Navigate to the Azure Portal**

1. Sign in to the Azure Portal.
2. Click **"Create a resource"** in the upper left corner.
3. Search for **"Load Balancer"** and select it.
4. Click **"Create"**.

#### **B. Configure the Load Balancer**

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
    - _Leave empty initially; it will be associated with the VM Scale Set later._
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

#### **C. Review and Create**

- Review your load balancer settings.
- Click **"Create"** to deploy the load balancer.

> **Explanation:**  
> The load balancer distributes incoming HTTP traffic across VM instances, uses health probes to monitor instance health, and employs NAT rules to enable secure SSH access without exposing each VM directly to the Internet.

---

### 3. Configure Network Interface (NIC) Settings for the Scale Set

- **Subnet Configuration:**
    
    - **Subnet:** Assign the `public-subnet` (address range: 10.0.2.0/24) so that VM instances can communicate and access necessary resources.
- **Associate NSG:**
    
    - **NSG Name:** `tech501-haashim-sparta-app-allow-http-ssh-3000`
    - In the NIC settings, under **"Network security group"**, choose the existing NSG.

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
> These rules allow the application to handle increased load by scaling out and reduce costs by scaling in when demand decreases.

---

### 6. Health Monitoring and Auto Repairs

- **Enable Application Health Monitoring:**  
    Ensures that health checks (HTTP on port 80 with path `/`) keep track of the VM instances’ performance.
    
- **Configure Auto Repairs:**
    
    - **Enabled:** true
    - **Grace Period:** PT10M (10 minutes)
    - **Action:** Replace faulty instances

> **Explanation:**  
> If an instance becomes unhealthy, Azure waits for 10 minutes before automatically repairing or replacing it, minimizing downtime.

---

### 7. Reimaging VM Scale Set Instances

- **When to Reimage:**  
    If the startup script (e.g., `pm2 start app.js`) runs only once and isn’t re-executed on stop/start, reimaging ensures that the VM instances initialize correctly.
    
- **Steps to Reimage:**
    
    1. Navigate to the VM Scale Set (e.g., `tech501-haashim-sparta-app-vmss2`) in the Azure Portal.
    2. Under **Instances**, select an instance (e.g., `tech501-haashim-sparta-app-vmss2_0`).
    3. Click **"Reimage"** and confirm.
    4. Repeat for additional instances as needed.

> **Alternative Fix:**  
> Enable Autohealing to automatically detect and remediate unhealthy instances.

---

### 8. SSH Access via the Load Balancer

- **Why Use NAT via the Load Balancer?**  
    Direct SSH access to individual VM instances is not recommended. Using NAT rules via the load balancer provides controlled and secure access.
    
- **Steps to SSH:**
    
    1. Obtain the Public IP of the load balancer (`tech501-haashim-sparta-app-lb`).
    2. Determine the NAT port assigned for the desired instance (e.g., port 50000 for `tech501-haashim-sparta-app-vmss2_0`).
    3. Use the SSH command:
        
        
        `ssh adminuser@<Load_Balancer_Public_IP> -p <NAT_Port>`
        
        _Example:_
        
        
        `ssh adminuser@52.174.34.12 -p 50000`
        

> **Explanation:**  
> SSH through the load balancer ensures secure access without exposing the VMs directly to the Internet.

---

### 9. Deallocating and Reimaging Unhealthy Instances

- **Identify Unhealthy Instances:**  
    Check the health status in the VM Scale Set overview.
    
- **Deallocate and Reimage:**
    
    1. Select the unhealthy instance.
    2. Click **"Stop"** to deallocate it.
    3. Click **"Reimage"** to refresh the instance.
    4. Confirm the reimaging process.

> **Explanation:**  
> This process resets the VM instance to a healthy state and ensures that all startup scripts run correctly.

---

### 10. Deleting the VM Scale Set

- **Steps:**
    1. Navigate to the Resource Group containing the scale set.
    2. Select the VM Scale Set (`tech501-haashim-sparta-app-vmss`).
    3. Click **"Delete"** at the top.
    4. Confirm deletion by typing the scale set name.

> **Explanation:**  
> Deleting the VM Scale Set removes all associated instances and resources, preventing unnecessary charges.

---

### 11. Deleting the Load Balancer

- **Steps:**
    1. Navigate to the Resource Group with the load balancer.
    2. Select the load balancer (`tech501-haashim-sparta-app-lb`).
    3. Click **"Delete"** and confirm by typing the load balancer name.

> **Explanation:**  
> Removing the load balancer clears all related configurations (frontend IPs, backend pools, health probes, etc.) and stops any unintended traffic routing.

---

### 12. Verifying the VM Scale Set Deployment

- **Monitor Deployment:**  
    In the Resource Group, locate `tech501-haashim-sparta-app-vmss` and verify that two instances are running.
    
- **Test the Load Balancer:**
    
    1. Obtain the Public IP of `tech501-haashim-sparta-app-lb`.
    2. Open a browser and navigate to `http://<Load_Balancer_Public_IP>/`.
    3. Confirm that the application loads and that traffic is balanced across the VMs.
- **Verify Scaling Policies:**
    
    1. Simulate load (e.g., using Apache Bench) to push CPU usage above 75%.
    2. Observe that the scale set increases the instance count to three.
    3. Remove load and verify that the scale set scales back in to two instances.
- **Health Checks:**  
    Ensure that the health extension is monitoring the application and that auto repairs are replacing unhealthy instances as configured.
    

---

## Summary of Key Configurations

- **Orchestration Mode:** Uniform for simplified management and scaling.
- **Scaling Policy:**
    - Auto scaling between 2 and 3 instances based on CPU thresholds (75% for scale-out, 20% for scale-in).
- **Load Balancer:**
    - `tech501-haashim-sparta-app-lb` with a backend pool (`bepool`), health probes, and NAT rules for SSH.
- **Networking:**
    - VM instances are placed in the `public-subnet` and secured with the NSG `tech501-haashim-sparta-app-allow-http-ssh-3000`.
- **Health Monitoring & Auto Repairs:**
    - Health extension on port 80 and auto repair enabled with a 10-minute grace period.
- **User Data Script:**
    - Automates application startup using PM2.
- **Admin Credentials:**
    - Uses the SSH key `tech-501-haashim-az-key` for secure access.