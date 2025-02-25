# 🔄 Implementing Auto-Scaling with VM Scale Sets

This guide walks you through setting up auto-scaling for your application using Azure Virtual Machine Scale Sets (VMSS). Auto-scaling allows your infrastructure to automatically adjust to changing demand, ensuring optimal performance and cost efficiency.

## 🏗️ Architecture Overview

Here's what we'll build in this section:

```
                          ┌─────────────────┐
                          │                 │
                          │  Load Balancer  │◀───── Internet
                          │                 │
                          └────────┬────────┘
                                   │
                                   ▼
           ┌───────────────────────────────────────────┐
           │                                           │
           │          Virtual Machine Scale Set        │
           │                                           │
┌──────────┴──────────┐ ┌──────────┬──────────┐ ┌─────┴──────────────┐
│                     │ │                     │ │                     │
│   Application VM 1  │ │   Application VM 2  │ │   Application VM 3  │
│                     │ │                     │ │   (added when       │
│                     │ │                     │ │    traffic increases)│
└──────────┬──────────┘ └──────────┬──────────┘ └──────────┬──────────┘
           │                       │                       │
           └───────────────────────┼───────────────────────┘
                                   │
                                   ▼
                          ┌─────────────────┐
                          │                 │
                          │   Database VM   │
                          │                 │
                          └─────────────────┘
```

## 📋 What You'll Learn

- Understanding Virtual Machine Scale Sets
- Setting up a load balancer
- Configuring auto-scaling rules
- Implementing health monitoring
- Managing VM instances
- Troubleshooting common issues

## 🧠 Understanding Virtual Machine Scale Sets

### What This Means for Beginners

A Virtual Machine Scale Set (VMSS) is like having a smart hotel manager for your application servers:

- It automatically adds more rooms (VMs) when more guests (users) arrive
- It removes unnecessary rooms when demand decreases to save money
- All rooms are identical and set up the same way
- A front desk (load balancer) directs guests to available rooms
- If a room has problems, it's automatically fixed or replaced

### Core Concepts

A **Virtual Machine Scale Set (VMSS)** is a service that enables you to deploy and manage a group of identical virtual machines (VMs) in Azure. By treating the group as a single resource, VMSS simplifies management, supports automatic scaling based on demand, and ensures high availability by distributing instances across multiple availability zones.

#### Why Use a Virtual Machine Scale Set?

- **Scalability:** Automatically adjust the number of VMs according to your application load.
  - *Real-world analogy:* Like a restaurant that calls in more staff during busy hours and sends people home when it's quiet.
  
- **High Availability:** Distribute VM instances across multiple availability zones to improve reliability.
  - *Real-world analogy:* Like having backup generators in different locations so if one area loses power, you're still covered.
  
- **Cost-Efficiency:** Only pay for the resources you need by scaling in and out as required.
  - *Real-world analogy:* Like only turning on lights in rooms that are being used, saving on your electricity bill.
  
- **Simplified Management:** Manage a group of VMs as a single entity using a scale set model.
  - *Real-world analogy:* Like managing a team through a team leader rather than giving instructions to each person individually.

## 🔧 Key Architectural Components

### A. Compute Instances

- **Uniformity:**  
    Every VM instance is created from the same configuration (same OS, application code, startup script), ensuring consistency.
    - *What this means:* All your application servers are identical clones, making them predictable and easier to manage.
    
- **Instance Size and Zones:**  
    In this design, each instance is a cost-effective **Standard_B1s** VM. The instances are distributed across zones 1, 2, and 3 to provide resilience in case of a localized failure.
    - *What this means:* Your VMs are spread across different physical locations within the data center, so if one area has problems, your application keeps running.

### B. Auto Scaling and Orchestration

- **Scaling Policies:**  
    The VMSS monitors metrics such as CPU usage. When CPU usage exceeds 75%, the scale set automatically adds instances (scaling out up to a maximum of 3). Conversely, if CPU usage drops below 20%, it scales in (down to a minimum of 2).
    - *What this means:* Your system automatically adds more servers when busy and removes them when quiet, like a restaurant adding more tables during rush hour.
    
- **Uniform Orchestration Mode:**  
    This mode ensures that all instances adhere to the same configuration defined in the scale set model (e.g., VM size, disk configuration). This simplifies both scaling and overall management.
    - *What this means:* All your servers are managed as a single unit with identical settings, making them easier to maintain.

### C. Load Balancing and Traffic Distribution

- **Public Load Balancer:**  
    A dedicated load balancer (named **tech501-haashim-sparta-app-lb**) distributes incoming HTTP traffic (port 80) evenly across the VM instances.
    - *What this means:* The load balancer acts like a traffic cop, directing user requests to different servers to prevent any single server from becoming overwhelmed.
    
    - **Health Probes:** Periodic HTTP probes (on port 80, path `/`) monitor instance health.
      - *What this means:* The system regularly checks if each server is responding correctly, like a supervisor checking if employees are at their stations.
    
    - **NAT Rules for SSH:** Instead of exposing each VM directly, NAT rules (starting at port 50000) allow secure SSH access to individual instances through the load balancer.
      - *What this means:* You can still access individual servers for maintenance, but through a secure, controlled channel.

### D. Network and Security Configuration

- **Networking:**  
    The VMSS is deployed into an existing Virtual Network (e.g., **tech501-haashim-2-subnet-vnet**) using the **public-subnet** (address range 10.0.2.0/24), ensuring that instances have proper connectivity.
    - *What this means:* Your servers are connected to the same network, allowing them to communicate with each other and the database.
    
- **Network Security Group (NSG):**  
    An NSG (named **tech501-haashim-sparta-app-allow-http-ssh-3000**) is applied to control inbound traffic. It permits only HTTP (port 80) and SSH (port 22) traffic to the VM instances.
    - *What this means:* A security guard (NSG) only allows legitimate visitors (HTTP traffic) and maintenance staff (SSH access) to enter.

### E. Health and Auto-Repair Mechanisms

- **Health Extension:**  
    The built-in health monitoring extension uses an HTTP probe (on port 80, path `/`) to regularly check the health of each instance.
    - *What this means:* The system continuously monitors each server to ensure it's functioning correctly.
    
- **Auto Repairs Policy:**  
    If an instance becomes unhealthy, the auto repair policy (with a 10-minute grace period) automatically replaces or reimages it to ensure the scale set remains healthy and that startup scripts (such as those starting your Node.js app with PM2) run correctly.
    - *What this means:* If a server starts having problems, the system will automatically fix or replace it after waiting 10 minutes to see if it recovers on its own.

### F. Initialization and Startup

- **User Data Script:**  
    Each VM runs an encoded startup script upon provisioning. For example, the script might be:
    
    ```bash
    #!/bin/bash
    cd /repo/app
    pm2 start app.js
    ```
    
    - *What this means:* Every new server automatically runs a script that starts your application, ensuring it's ready to handle traffic immediately.

### G. Administrative Credentials

- **Secure Access:**  
    All VM instances are accessed using the SSH key **tech-501-haashim-az-key** and the username **adminuser**, ensuring secure, key-based authentication.
    - *What this means:* You use a digital key instead of a password to access your servers, which is more secure.

## 📝 Parameters File Overview

The parameters file customizes the deployment template. Key parameters include:

- **Location:**  
    Deploy resources in the **uksouth** Azure region.
    
- **OS Disk Type:**  
    Uses **StandardSSD_LRS** to balance performance and cost.
    
- **Networking:**
    
    - **Virtual Network:** References an existing VNet (e.g., `tech501-haashim-2-subnet-vnet`).
    - **Subnet:** Uses the **public-subnet** within that VNet.
    - **Network Security Group (NSG):** Applies rules from **tech501-haashim-sparta-app-allow-http-ssh-3000** to control inbound HTTP and SSH traffic.
- **Load Balancer:**
    
    - **Name:** `tech501-haashim-sparta-app-lb`
    - **Backend Pool Name:** `bepool`
    - **Ports:**
        - Frontend & backend ports: **80** (HTTP)
        - NAT Rule Ports: Starting at **50000** (for SSH access)
    - **Protocol:** TCP
- **VM Scale Set:**
    
    - **Name:** `tech501-haashim-sparta-app-vmss`
    - **Instance Count:** Starts with **2 instances**
    - **Instance Size:** **Standard_B1s** for cost-effective performance
    - **Zones:** Distributes VMs across zones **1, 2, and 3**
    - **Scaling Policies:**
        - **Auto Scaling:** Minimum 2 and maximum 3 instances
        - **Scale-Out Rule:** Triggered by CPU usage exceeding 75%
        - **Scale-In Rule:** Triggered by CPU usage dropping below 20%
    - **Upgrade Policy:** Set to **Manual** for controlled updates.
- **Admin Credentials:**
    
    - **Username:** `adminuser`
    - **SSH Key:** Use **tech-501-haashim-az-key** from the Azure store.
- **Health Extension:**
    
    - **Protocol:** HTTP
    - **Port:** 80
    - **Request Path:** `/`
- **Auto Repairs Policy:**
    
    - **Enabled:** true
    - **Grace Period:** 10 minutes (PT10M) before initiating repairs
    - **Action:** Replace faulty instances.
- **User Data (Custom Script):**
    
    - **Value:**
        
        ```bash
        #!/bin/bash
        cd /repo/app
        pm2 start app.js
        ```
        
    - **Purpose:** Navigates to the application directory and starts the app using PM2.

## 🛠️ Step-by-Step Guide to Creating the VM Scale Set

### Prerequisites

Before you begin, ensure you have:

- **Existing Virtual Network (VNet):**  
    A VNet named **tech501-haashim-2-subnet-vnet** with a subnet called **public-subnet**.
    
- **Network Security Group (NSG):**  
    An NSG named **tech501-haashim-sparta-app-allow-http-ssh-3000** with inbound rules for HTTP and SSH.
    
- **Application Code:**  
    Your Node.js application code deployed and tested on a single VM.
    
- **User Data Script:**  
    A startup script (e.g., `sparta-app-first-deploy.sh`) that initializes your application.

### 1. Orchestration Mode

#### What This Means for Beginners

The orchestration mode determines how your VMs are managed. Think of it like choosing between having identical hotel rooms (uniform mode) or custom rooms for each guest (flexible mode).

#### Step-by-Step Instructions

- **Select Uniform Orchestration Mode:**  
    Use Uniform mode to take advantage of simplified scaling and management. The scale set model defines attributes (such as VM size and disk configuration) that apply to every instance, and scaling is handled automatically.

### 2. Create a New Load Balancer

#### What This Means for Beginners

The load balancer distributes user traffic across your VMs. Think of it like a receptionist directing visitors to different rooms based on availability.

#### Step-by-Step Instructions

##### A. Navigate to the Azure Portal

1. Sign in to the Azure Portal.
2. Click **"Create a resource"** in the upper left corner.
3. Search for **"Load Balancer"** and select it.
4. Click **"Create"**.

##### B. Configure the Load Balancer

- **Basic Settings:**
    
    - **Name:** `tech501-haashim-sparta-app-lb`
    - **SKU:** Standard
    - **Type:** Public
- **Frontend IP Configuration:**
    
    - **Name:** PublicIPAddress
    - **IP Version:** IPv4
    - **Public IP Address:** Create a new public IP or select an existing one.
- **Backend Pool Configuration:**
    
    - **Name:** `bepool`  
        _(Leave empty initially; it will be associated with the VM Scale Set later.)_
- **Health Probes:**
    
    - **Name:** `healthprobe`
    - **Protocol:** HTTP
    - **Port:** 80
    - **Path:** `/`
    - **Interval:** 15 seconds
    - **Unhealthy Threshold:** 2
- **Load Balancing Rules:**
    
    - **Name:** `httpRule`
    - **Frontend IP Address:** Select PublicIPAddress.
    - **Backend Pool:** Select `bepool`.
    - **Protocol:** TCP
    - **Frontend Port:** 80
    - **Backend Port:** 80
    - **Health Probe:** Select `healthprobe`.
    - **Idle Timeout:** 5 minutes
    - **Enable Floating IP:** Disabled
- **NAT Rules for SSH Access:**
    
    - **Name:** `SSH_NAT`
    - **Frontend IP Address:** Select PublicIPAddress.
    - **Protocol:** TCP
    - **Frontend Port Range:** 50000–50099
    - **Backend Port:** 22
    - **TCP Reset:** Enabled

##### C. Review and Create

- Review your load balancer settings.
- Click **"Create"** to deploy the load balancer.

> **Explanation:**  
> The load balancer distributes incoming HTTP traffic across VM instances, uses health probes to monitor instance health, and employs NAT rules to enable secure SSH access without exposing each VM directly to the Internet.

### 3. Create the VM Scale Set

#### What This Means for Beginners

Now we'll create the actual scale set that will manage your application VMs. This is like setting up an automated system that creates and manages identical servers based on demand.

#### Step-by-Step Instructions

1. In the Azure Portal, click **"Create a resource"**.
2. Search for **"Virtual Machine Scale Set"** and select it.
3. Click **"Create"**.

4. **Basics Tab:**
   - **Resource Group:** Select the same resource group as your other resources.
   - **Virtual Machine Scale Set Name:** `tech501-haashim-sparta-app-vmss`
   - **Region:** Select the same region as your other resources (e.g., uksouth).
   - **Availability Zone:** Select zones 1, 2, and 3 for high availability.
   - **Orchestration Mode:** Uniform
   - **Image:** Ubuntu Server 22.04 LTS
   - **Size:** Standard_B1s
   - **Authentication Type:** SSH public key
   - **Username:** adminuser
   - **SSH Public Key:** Use your existing SSH key or create a new one.

5. **Disks Tab:**
   - **OS Disk Type:** Standard SSD

6. **Networking Tab:**
   - **Virtual Network:** Select your existing VNet (e.g., tech501-haashim-2-subnet-vnet).
   - **Subnet:** Select public-subnet.
   - **Load Balancing Options:** Select "Azure load balancer".
   - **Load Balancer:** Select the load balancer you created earlier.
   - **Select a backend pool:** Select bepool.
   - **Network Security Group:** Select your existing NSG.

7. **Scaling Tab:**
   - **Initial Instance Count:** 2
   - **Scaling Policy:** Custom
   - **Scale-out:**
     - **Scale-out CPU Threshold (%):** 75
     - **Increase Instance Count By:** 1
     - **Scale-out Cooldown (minutes):** 5
   - **Scale-in:**
     - **Scale-in CPU Threshold (%):** 20
     - **Decrease Instance Count By:** 1
     - **Scale-in Cooldown (minutes):** 5
   - **Instance Limits:**
     - **Minimum:** 2
     - **Maximum:** 3

8. **Management Tab:**
   - **Upgrade Policy:** Manual
   - **Health Monitoring:**
     - **Enable Application Health Monitoring:** Yes
     - **Protocol:** HTTP
     - **Port:** 80
     - **Request Path:** /
   - **Auto Repairs:**
     - **Enable Auto Repair:** Yes
     - **Grace Period:** 10 minutes
     - **Action:** Replace

9. **Advanced Tab:**
   - **Custom Data:** Enter your startup script (e.g., the PM2 startup script).

10. **Review and Create:**
    - Review all settings.
    - Click **"Create"** to deploy the VM Scale Set.

### 4. Configure Network Interface (NIC) Settings

#### What This Means for Beginners

The network interface connects your VMs to the network. This step ensures your VMs can communicate with each other and the internet.

#### Step-by-Step Instructions

- **Subnet Configuration:**  
    Assign the **public-subnet** (address range: 10.0.2.0/24) so that VM instances can communicate and access necessary resources.
    
- **Associate NSG:**  
    In the NIC settings under **"Network security group"**, choose the existing NSG **tech501-haashim-sparta-app-allow-http-ssh-3000**.

> **Explanation:**  
> This ensures that only HTTP and SSH traffic is allowed as defined in your NSG rules.

### 5. Verify and Test the Deployment

#### What This Means for Beginners

Now we'll check that everything is working correctly. This is like testing a new system to make sure it's functioning as expected.

#### Step-by-Step Instructions

1. **Monitor Deployment:**  
   - In the Resource Group, locate **tech501-haashim-sparta-app-vmss** and verify that two VM instances are running.
   
2. **Test the Load Balancer:**
   - Obtain the Public IP of **tech501-haashim-sparta-app-lb**.
   - Open a web browser and navigate to `http://<Load_Balancer_Public_IP>/`.
   - Confirm that the application loads and traffic is balanced across the VMs.
   
3. **Verify Scaling Policies:**
   - Simulate load (using tools such as Apache Bench) to push CPU usage above 75%.
   - Verify that the scale set increases the instance count to three.
   - Remove the load and check that the scale set scales back in to two instances.
   
4. **Health Checks:**  
   - Confirm that the health extension monitors the application and that auto repairs are replacing unhealthy instances as configured.

## 🔍 Advanced Operations

### SSH Access via the Load Balancer

#### What This Means for Beginners

Sometimes you need to access individual VMs for troubleshooting. This method allows secure access through the load balancer.

#### Step-by-Step Instructions

1. Obtain the Public IP of the load balancer (**tech501-haashim-sparta-app-lb**).
2. Determine the NAT port assigned for the desired instance (e.g., port 50000 for the first instance).
3. Use the SSH command:
   
   ```bash
   ssh adminuser@<Load_Balancer_Public_IP> -p <NAT_Port>
   ```
   
   Example:
   
   ```bash
   ssh adminuser@52.174.34.12 -p 50000
   ```

> **Explanation:**  
> SSHing through the load balancer ensures secure access without exposing the VMs directly to the Internet.

### Reimaging VM Scale Set Instances

#### What This Means for Beginners

If a VM isn't working correctly, you can "reimage" it, which is like reinstalling the operating system and starting fresh.

#### Step-by-Step Instructions

1. Navigate to the VM Scale Set in the Azure Portal.
2. Under **Instances**, select the instance you want to reimage.
3. Click **"Reimage"** and confirm.
4. Repeat for additional instances as needed.

### Deallocating and Reimaging Unhealthy Instances

#### What This Means for Beginners

Sometimes you need to stop a VM before reimaging it. This process ensures a clean restart.

#### Step-by-Step Instructions

1. Select the unhealthy instance.
2. Click **"Stop"** to deallocate it.
3. Click **"Reimage"** to refresh the instance.
4. Confirm the process when prompted.

### Deleting the VM Scale Set

#### What This Means for Beginners

When you no longer need the scale set, you should delete it to avoid unnecessary charges.

#### Step-by-Step Instructions

1. Navigate to the Resource Group containing the scale set.
2. Select the VM Scale Set.
3. Click **"Delete"** at the top.
4. Confirm deletion by typing the scale set name.

### Deleting the Load Balancer

#### What This Means for Beginners

If you're cleaning up resources, you'll also want to delete the load balancer.

#### Step-by-Step Instructions

1. Navigate to the Resource Group with the load balancer.
2. Select the load balancer.
3. Click **"Delete"** and confirm by typing the load balancer name.

## 🔧 Troubleshooting Common Issues

| Issue | Possible Cause | Solution |
|-------|---------------|----------|
| Scale set doesn't create instances | Resource quota exceeded | Request a quota increase or use a different region |
| Instances are created but application doesn't work | Startup script issues | Check the custom data script and verify it's correct |
| Load balancer shows instances as unhealthy | Application not responding on port 80 | Verify NGINX is configured correctly and the application is running |
| Auto-scaling doesn't work | Incorrect metrics or thresholds | Check the scaling rules and adjust thresholds if necessary |
| Cannot SSH to instances | NAT rules not configured correctly | Verify the NAT rules in the load balancer settings |
| Instances keep being reimaged | Application health issues | Check application logs to identify and fix the root cause |
| Scale set doesn't scale in | Minimum instance count reached | Verify your minimum instance count setting |
| Scale set doesn't scale out | Maximum instance count reached | Verify your maximum instance count setting |

## 🎯 Learning Outcomes

By completing this section, you've learned how to:

- Create and configure a load balancer
- Set up a Virtual Machine Scale Set
- Configure auto-scaling rules
- Implement health monitoring and auto-repairs
- Manage VM instances
- Troubleshoot common issues

## 🔍 Next Steps

Now that you have your auto-scaling infrastructure set up, consider:

1. [Automating deployment](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Automating-Setup-And-Deployment#automating-deployment-with-user-data-scripts) with user data scripts
2. [Creating VM images](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Backup-The-VMs#creating-and-using-vm-images) for faster deployment
3. Implementing monitoring and alerting for your infrastructure
