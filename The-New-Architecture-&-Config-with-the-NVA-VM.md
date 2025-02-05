The goal is to keep the database (DB) private and secure while still allowing the application tier—and your own SSH connections—to reach it via a secured “middle” tier. In this design, a Network Virtual Appliance (NVA) in a DMZ subnet filters and forwards traffic from the publicly accessible application VMs to the private DB VM.

![Pasted image 20250204153542](Pasted%20image%2020250204153542.png)
> _(A diagram showing a single VNet with three subnets: Public, DMZ, and Private. Traffic flows from the Internet into the Public subnet, is routed through the DMZ (NVA), and then forwarded into the Private subnet where the DB lives.)_

---

## 1. Architecture Overview

### A. VNet and Subnets

- **VNet (10.0.0.0/16)**  
    A single Azure Virtual Network that contains three subnets, each with its own role and Network Security Group (NSG):
    
    1. **Public Subnet (e.g., 10.0.2.0/24)**
        
        - **Purpose:** Hosts publicly accessible VMs (your web application servers).
        - **Security:** NSG allows inbound HTTP (port 80) and SSH (port 22).
        - **Access:** Each VM may have a Public IP to serve external traffic.
    2. **DMZ Subnet (e.g., 10.0.3.0/24)**
        
        - **Purpose:** Acts as a secure “middle” layer and houses a Network Virtual Appliance (NVA).
        - **Security:** Contains a Linux VM configured with IP forwarding and firewall rules (iptables) to filter and forward traffic. Its NSG typically allows SSH (from known sources) and any forwarded ports.
    3. **Private Subnet (e.g., 10.0.4.0/24)**
        
        - **Purpose:** Houses the database VM (MongoDB, for example).
        - **Security:** No Public IP is assigned, so it is inaccessible directly from the Internet. The NSG here generally allows only SSH (from the DMZ) and the database port (e.g., 27017).

---

### B. Traffic Flow

1. **Ingress (HTTP/SSH) to the App VM**
    
    - Traffic (TCP 80 for HTTP and TCP 22 for SSH) reaches the Public IP of the VM in the **public subnet**.
    - The VM runs your application (for example, Node.js behind an NGINX reverse proxy) and is directly accessible from the Internet.
2. **Forwarding to the Database**
    
    - When the App VM needs to communicate with the DB in the private subnet, traffic is routed through the **DMZ** NVA.
    - A custom route (User-Defined Route or UDR) on the public subnet directs packets destined for the private subnet to the DMZ.
    - The DMZ VM—with IP forwarding enabled and firewall rules in place—ensures that only the allowed ports (e.g., 27017 for MongoDB) reach the DB.
3. **DB Subnet Isolation**
    
    - The DB VM sits in a private subnet without a Public IP.
    - The only way in or out is via the DMZ’s IP forwarding or through an SSH jump host in the DMZ.

---

### C. Key Azure Resources and Configuration

1. **Virtual Machines**
    
    - **VM #1 (App VM) in the Public Subnet:**
        - Runs Ubuntu, Node.js, NGINX, etc.
        - NSG allows inbound traffic on ports 22 and 80.
        - Has a Public IP for external access.
    - **VM #2 (NVA) in the DMZ Subnet:**
        - A Linux VM with IP forwarding enabled (both in Azure’s NIC settings and in the OS via sysctl).
        - Acts as a filter/forwarder for traffic from the Public to the Private subnet.
        - NSG restricts inbound access to necessary management ports (SSH) and forwarded traffic.
    - **VM #3 (DB VM) in the Private Subnet:**
        - Runs MongoDB.
        - Has no Public IP, enhancing security.
        - NSG is strict—allowing SSH from the DMZ (if needed) and the DB port (e.g., 27017) only.
2. **Network Security Groups (NSGs)**
    
    - NSGs are applied either to the subnets or directly to the VM NICs.
    - **Public Subnet NSG:** Allows HTTP (80) and SSH (22) from any source.
    - **DMZ Subnet NSG:** Allows SSH (from specific sources) and any custom ports required for forwarding.
    - **Private Subnet NSG:** Restricts access to the DB (allowing SSH only from the DMZ and MongoDB traffic from allowed sources).
3. **Route Tables / User-Defined Routes (UDRs)**
    
    - Custom routes force traffic destined for the private subnet (10.0.4.0/24) to go through the DMZ.
    - The UDR sets the “next hop” to the DMZ VM’s IP (e.g., 10.0.3.4) instead of the default system route.
4. **No Public IP on DB**
    
    - The DB VM deliberately has no Public IP to ensure it is not accessible directly from the Internet.

---

### D. Why This Architecture?

- **Separation of Tiers:**  
    Splitting your application and database tiers prevents direct Internet exposure of sensitive data.
    
- **DMZ Layer:**  
    Routing inbound traffic through a middle layer (the DMZ) allows additional inspection (firewall, logging, intrusion detection) before traffic reaches the private subnet.
    
- **Least Privilege:**  
    NSGs and route tables restrict traffic to only what is necessary for each tier, reducing the attack surface.
    

---

### E. Summary of the Architecture

- **Public Subnet:**  
    Hosts the application VMs with minimal exposure (HTTP and SSH).
- **DMZ Subnet:**  
    Houses the NVA VM that filters and forwards traffic.
- **Private Subnet:**  
    Contains the DB VM with no direct Internet access.

Together, these components create a secure, layered 3‑subnet design—a common best practice in Azure for isolating workloads and enforcing strict security.

---

## 2. Step-by-Step Configuration in the Azure Portal

Below are detailed steps to set up the environment.

---

### **Step 1. Create a Virtual Network with Three Subnets**

1. **Go to Virtual Networks:**  
    In the Azure portal, search for **“Virtual networks”** and select it.
    
2. **Create a New VNet:**
    
    - Click **“+ Create”**.
    - **Basics:**
        - **Subscription:** Select your subscription.
        - **Resource Group:** Choose `tech501`.
        - **Name:** Enter `tech501-haashim-3-subnet-vnet`.
        - **Region:** Choose **UK South**.
        - **IP Address Space:** Enter `10.0.0.0/16`.
3. **Configure Subnets:**  
    In the **IP Addresses** or **Subnets** tab, create:
    
    - **Public Subnet:**
        - **Name:** `public`
        - **Address Range:** `10.0.2.0/24`
    - **DMZ Subnet:**
        - **Name:** `dmz-subnet`
        - **Address Range:** `10.0.3.0/24`
    - **Private Subnet:**
        - **Name:** `private`
        - **Address Range:** `10.0.4.0/24`
4. **Review + Create:**  
    Validate the settings and click **“Create”**.
    

![alt text](images/create-vnet.png)

---

### **Step 2. Create the Virtual Machines**
#### **A. Create the Database VM (Private Subnet)**

1. **Create VM from Image:**  
    Search for **“Images”** in the portal and click **"tech501-haashim-sparta-app-db-vm-image"**. Click **“+ Create” → “+ Virtual machine”**.
    
2. **Configure Basics:**
    
    - **Name:** `tech501-haashim-sparta-db-vm`
    - **Region:** UK South
    - **Image:** `tech501-haashim-sparta-app-db-vm-image`
    - **Size:** **Standard B1s**
    - **Availability Zone:** `Zone 3`
    - **Authentication:** SSH public key (username `adminuser`, key `tech-501-haashim-az-key`)
    - **Public Inbound Ports:** `SSH (22)`
3. **Disks and Networking:**

	- **Disks:**
		- **OS Disk Type:** `Standard SSD` 
    - **Networking:**
        - **Virtual Network:** `tech501-haashim-3-subnet-vnet`
        - **Subnet:** `private`
        - **Public IP:** **None**
        - **Delete NIC when VM is deleted:** `Ticked`
1. **Review + Create:**  
    Validate and create the VM.

#### **B. Create the App VM (Public Subnet)**

1. **Navigate to Virtual Machines:**  
    Search for **“Images”** in the portal and click **"tech501-haashim-ready-to-run-app-vm-img"**.  Click **“+ Create” → “+ Virtual machine”**.
    
2. **Configure Basics:**
    
    - **Subscription:** Your subscription
    - **Resource Group:** `tech501`
    - **Name:** `tech501-haashim-in-3-subnet-sparta-app`
    - **Region:** UK South
    - **Image:** `tech501-haashim-ready-to-run-app-vm-img`
    - **Availability Zone:**  `Zone 1`
    - **Image:** Use your custom image (e.g., `tech501-haashim-ready-to-run-app-vm-img - Gen2`) or Ubuntu
    - **Size:** **Standard B1s**
    - **Authentication:** SSH public key with username `adminuser` and key `tech-501-haashim-az-key`
    - **Public Inbound Ports:** Select **SSH, HTTP**
3. **Disks and Networking:**
    
	- **Disks:**
		- **OS Disk Type:** `Standard SSD` 
    - **Networking:**
        - **Virtual Network:** `tech501-haashim-3-subnet-vnet`
        - **Subnet:** `public`
        - **Public IP:** Create a new Public IP (e.g., `tech501-haashim-in-3-subnet-sparta-app-ip`)
        - **Delete NIC when VM is deleted:** `Ticked`
1. **Review + Create:**  
    Validate and click **“Create”**.
4. **Management:**
	- **User data:**
		- **Enable User data:** `Ticked`
		- User data: 
```bash
#!/bin/bash 
cd /repo/app

export DB_HOST=mongodb://<VNET_IP_ADDRESS>:27017/posts

pm2 start app.js
```

![alt text](images/ping.png)

#### **C. Create the DMZ VM (NVA in DMZ Subnet)**

1. **Create New VM:**  
    Click **“+ Create” → “+ Virtual machine”**.
    
2. **Configure Basics:**
    
    - **Name:** `tech501-haashim-in-3-subnet-sparta-app-nva`
    - **Region:** UK South
    - **Availability Zone:** Select Zone **2**
    - **Image:** Ubuntu Server 22.04 LTS - Gen2
    - **Security type:** `Standard`
    - **Size:** **Standard B1s**
    - **Authentication:** SSH public key (username `adminuser`, key `tech-501-haashim-az-key`)
    - **Public Inbound Ports:** Select **SSH**
3. **Disks and Networking:**
    
    - **Networking:**
        - **Virtual Network:** `tech501-haashim-3-subnet-vnet`
        - **Subnet:** `dmz-subnet`
        - **Public IP:** Create a new Public IP (e.g., `tech501-haashim-in-3-subnet-sparta-app-nva-ip`)
        - **Delete public IP and NIC when VM is deleted:** `Ticked`
    - **Disks:**
        - **OS disk type:** `Standard`
1. **Review + Create:**  
    Validate and create the VM.

![alt text](images/create-vnet-summary.png)
---

### **Step 3. Enable IP Forwarding on the DMZ VM NIC**

For the DMZ VM to act as your network virtual appliance (NVA):

1. **Locate the DMZ VM’s NIC:**
    
    - Go to **Virtual Machines**, select the DMZ VM (e.g., `tech501-haashim-in-3-subnet-sparta-app-nva`), then click **Network Settings** and select its NIC (e.g., `tech501-haashim-in-3-subnet-sparta-app-nva731_22`).
2. **Enable IP Forwarding:**
    
    - In the NIC settings, find **IP configurations** and toggle **IP forwarding** to **Enabled**.
    - Click **“Save”**.
3. **Enable IP Forwarding in Linux (Optional but Recommended):**
    
    - SSH into the DMZ VM.
    - Edit `/etc/sysctl.conf` as **sudo** and ensure the line:
        
```bash
net.ipv4.ip_forward=1
```
        
        
        is uncommented.
    - Save the file and run:
        
```bash
sudo sysctl -p
```
        
    - Verify with:
        
```bash
sysctl net.ipv4.ip_forward
```
        
        It should return `net.ipv4.ip_forward = 1`.


![alt text](images/ip-forward.png)
---
### ~~**Step 2. Create and Associate Network Security Groups (NSGs)**~~

#### ~~**A. Create the NSGs**~~

1. ~~**Navigate to NSGs:**~~  
    ~~Search for **“Network security groups”** in the Azure portal.~~
    
2. ~~**Create NSG for Public Subnet:**~~
    
    - ~~Click **“+ Create”**.~~
    - ~~**Basics:**~~
        - ~~**Resource Group:** `tech501`~~
        - ~~**Name:** `tech501-public-nsg`~~
        - ~~**Region:** UK South~~
    - ~~Click **“Review + create”**, then **“Create”**.~~
3. ~~**Repeat for DMZ and Private Subnets:**~~
    
    - ~~Create `tech501-dmz-nsg` for the DMZ subnet.~~
    - ~~Create `tech501-private-nsg` for the private subnet.~~

#### ~~**B. Configure Inbound Security Rules**~~

1. ~~**For the Public NSG (`tech501-public-nsg`):**~~
    
    - ~~**Allow HTTP:**~~
        - ~~**Priority:** 100~~
        - ~~**Source:** Any~~
        - ~~**Destination Port:** 80~~
        - ~~**Protocol:** TCP~~
        - ~~**Action:** Allow~~
    - ~~**Allow SSH:**~~
        - ~~**Priority:** 110~~
        - ~~**Source:** Any (limit this in production)~~
        - ~~**Destination Port:** 22~~
        - ~~**Protocol:** TCP~~
        - ~~**Action:** Allow~~
2. ~~**For the DMZ NSG (`tech501-dmz-nsg`):**~~
    
    - ~~**Allow SSH (Management):**~~
        - ~~**Priority:** 100~~
        - ~~**Source:** A known IP range (or the public subnet’s range)~~
        - ~~**Destination Port:** 22~~
        - ~~**Protocol:** TCP~~
        - ~~**Action:** Allow~~
    - ~~_(Additional rules can be added as needed.)_~~
3. ~~**For the Private NSG (`tech501-private-nsg`):**~~
    
    - ~~**Allow SSH from DMZ Only:**~~
        - ~~**Priority:** 100~~
        - ~~**Source:** `10.0.3.0/24` (DMZ subnet)~~
        - ~~**Destination Port:** 22~~
        - ~~**Protocol:** TCP~~
        - ~~**Action:** Allow~~
    - ~~**Allow MongoDB (or DB Port) from DMZ/App VM:**~~
        - ~~**Priority:** 110~~
        - ~~**Source:** DMZ subnet (or a specific IP range)~~
        - ~~**Destination Port:** 27017~~
        - ~~**Protocol:** TCP~~
        - ~~**Action:** Allow~~

#### ~~**C. Associate NSGs with Subnets**~~

1. ~~**For the Public Subnet:**~~
    
    - ~~Go to **Virtual Networks** → Select `tech501-haashim-3-subnet-vnet` → **Subnets**.~~
    - ~~Click the **public** subnet and associate it with `tech501-public-nsg`.~~
2. ~~**Repeat:**~~
    
    - ~~Associate the **dmz-subnet** with `tech501-dmz-nsg`.~~
    - ~~Associate the **private** subnet with `tech501-private-nsg`.~~

~~_Alternatively, NSGs can be applied directly to the VM NICs for more granular control._~~


---

## 4. Configuring iptables on the NVA VM

Now that the DMZ (NVA) VM is set up and IP forwarding is enabled, configure its firewall using iptables.

### **A. Create the iptables Script**

1. **SSH into the NVA VM.**
    
2. **Create a New Script File:**
    
    
```bash
sudo nano config-ip-tables.sh
```
    
    
3. **Paste the Following Script:**  
    (Each section includes comments explaining its purpose.)
    
    
```bash
#!/bin/bash
echo "Configuring iptables..."

# Allow loopback traffic (lo interface)
sudo iptables -A INPUT -i lo -j ACCEPT
sudo iptables -A OUTPUT -o lo -j ACCEPT

# Allow established and related incoming connections
sudo iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# Allow established outgoing connections
sudo iptables -A OUTPUT -m state --state ESTABLISHED -j ACCEPT

# Drop invalid packets
sudo iptables -A INPUT -m state --state INVALID -j DROP

# Allow incoming SSH (port 22) for management
sudo iptables -A INPUT -p tcp --dport 22 -m state --state NEW,ESTABLISHED -j ACCEPT
sudo iptables -A OUTPUT -p tcp --sport 22 -m state --state ESTABLISHED -j ACCEPT

# Restrict SSH to only come from the public subnet
# sudo iptables -A INPUT -p tcp -s 10.0.2.0/24 --dport 22 -m state --state NEW,ESTABLISHED -j ACCEPT
# sudo iptables -A OUTPUT -p tcp --sport 22 -m state --state ESTABLISHED -j ACCEPT


# Allow forwarding of MongoDB traffic (TCP port 27017) from public subnet to private subnet
sudo iptables -A FORWARD -p tcp -s 10.0.2.0/24 -d 10.0.4.0/24 --dport 27017 -m tcp -j ACCEPT

# Allow ICMP (ping) traffic from public subnet to private subnet
sudo iptables -A FORWARD -p icmp -s 10.0.2.0/24 -d 10.0.4.0/24 -m state --state NEW,ESTABLISHED -j ACCEPT

# Set default policies to DROP for any unmatched traffic
sudo iptables -P INPUT DROP
sudo iptables -P FORWARD DROP

echo "Making iptables rules persistent..."

# Install iptables-persistent to save rules across reboots
sudo DEBIAN_FRONTEND=noninteractive apt install iptables-persistent -y

echo "Done!"
```

    
4. **Save and Exit:**  
    Press **Ctrl+O** to save and **Ctrl+X** to exit.
    
5. **Make the Script Executable:**
    
```bash
sudo chmod +x config-ip-tables.sh
```
    
    
6. **Verify Permissions:**
    
    
```bash
ls -l config-ip-tables.sh
```
    
    
    Ensure it shows executable permissions (e.g., `-rwxr-xr-x`).
    

### **B. Run the iptables Script**

1. **Execute the Script:**
    
    
```bash
sudo ./config-ip-tables.sh
```
    
    
    
2. **Review the Output:**  
    The script will configure iptables to allow:
    
    - Loopback traffic
    - Established connections
    - SSH access
    - Forwarding of MongoDB (TCP port 27017) and ICMP traffic  
        All other traffic is dropped.

---

## 5. Final Summary

- **Route Table and UDR:**  
    You created a route table (`tech501-haashim-to-private-subnet-rt`) with a route sending traffic destined for `10.0.4.0/24` via the DMZ’s IP (e.g., `10.0.3.4`). This table was associated with the Public subnet.
    
- **IP Forwarding:**  
    Enabled on both the DMZ VM’s NIC (in Azure) and in the Linux OS (via sysctl) to allow proper packet forwarding.
    
- **iptables Configuration:**  
    A custom Bash script sets firewall rules on the NVA (DMZ) VM to allow only necessary traffic (SSH, MongoDB, ping) while dropping all other packets.
    
- **Overall Architecture:**  
    A 3‑subnet design that segments the environment into Public (App VM), DMZ (NVA), and Private (DB VM) tiers. This design enforces security by ensuring that only approved traffic can reach the DB VM.


---

## **Step 6. Harden the DB NSG Rules**

Even if you already have an NSG applied to the **private** subnet (or directly to the DB VM NIC), you can further tighten inbound access by **only** allowing MongoDB traffic (and SSH from the DMZ, if needed). Then, deny everything else. Here’s how:

1. **Go to the NSG for Your DB VM**
    
    - In the Azure portal, navigate to **Network security groups** (e.g., `tech501-private-nsg` if you named it that previously).
    - Select the NSG that is associated with your **private** subnet or the DB VM NIC.
2. **Add an Inbound Rule to Allow MongoDB**
    
    - Click **Inbound security rules** → **+ Add**.
    - **Source:**
        - If you want to limit MongoDB access to only the App VM or the DMZ subnet, specify that subnet range (for example, `10.0.3.0/24` for DMZ).
    - **Destination:**
        - Select **Any** or **VirtualNetwork** if your DB VM is the only resource in that private subnet.
    - **Service:** Custom
    - **Destination port ranges:** `27017` (default MongoDB port)
    - **Protocol:** TCP
    - **Action:** **Allow**
    - **Priority:** e.g., `300` (just ensure it’s a lower number than the final “Deny” rule so this Allow rule takes precedence).
    - **Name:** e.g., `Allow-MongoDB`.
3. ~~**(Optional) Ensure SSH Remains Allowed**~~
    
    - ~~If you still need to SSH from the DMZ or a jump box, confirm you have a rule allowing **TCP/22** from the DMZ subnet (`10.0.3.0/24`) to your DB VM.~~
    - ~~That rule should have a priority **lower** (i.e., a smaller number) than the final Deny rule. For example:~~
        - ~~Priority: `200`~~
        - ~~Source: `10.0.3.0/24`~~
        - ~~Destination port ranges: `22`~~
        - ~~Action: **Allow**~~
    - ~~If you do **not** need SSH directly to the DB VM, you can skip this step.~~
4. **Add a Deny-All Rule (Catch-All)**
    
    - Click **Inbound security rules** → **+ Add** again.
    - **Source:** `Any`
    - **Destination:** `Any`
    - **Service:** Custom
    - **Destination port ranges:** `*` (meaning **all** ports)
    - **Protocol:** **Any**
    - **Action:** **Deny**
    - **Priority:** `1000` (must be higher than your allow rules so this becomes the “catch-all” that blocks everything else).
    - **Name:** e.g., `Deny-All-Else`.

### **Result**

With these rules in place:

1. **SSH** is only allowed from the DMZ (if you kept that rule).
2. **MongoDB (27017)** is allowed only from the specific subnet or IP range you specified.
3. **All other inbound traffic** is denied by default.

This approach applies the “least privilege” principle, ensuring your DB VM is **only** reachable on the ports and sources you explicitly allow, and no other traffic can reach it.

<<<<<<< HEAD
=======
---

### **Step 7. Test and Verify Your Setup**

1. **Verify NSG Rules:**  
    Use Azure’s **Network Watcher** tools to test connectivity and ensure that only allowed traffic is flowing.
    
2. **Test Public Access:**  
    From an external network, access the Public IP of the App VM on ports 80 (HTTP) and 22 (SSH).
    
3. **Test the Route:**  
    SSH into the App VM and attempt to connect to the DB VM (e.g., using MongoDB on port 27017). The traffic should be routed via the DMZ.
    
4. **Confirm DB Isolation:**  
    Ensure the DB VM does not have a Public IP and cannot be directly accessed from the Internet.

## 8. Load Testing, Observability, and Alerts for Your Multi‑Tier Architecture

After deploying your architecture—with public-facing application VMs, a DMZ-based NVA that filters and forwards traffic, and a private DB VM—you’ll want to validate system performance under load and continuously monitor key metrics. The following steps detail how to:

- **Simulate traffic** to your public VM (which in turn exercises the NVA and DB VM paths),
- **Monitor performance** (e.g., CPU usage and optionally disk I/O) on each tier,
- **Set up alerts** in Azure Monitor to notify you when thresholds are breached, and
- **Visualize these metrics** on an Azure dashboard for ongoing oversight.

> **Note:**  
> While autoscaling can be configured for the public application VMs, your load tests may reveal that typical CPU usage is lower than common defaults. In such cases, autoscaling thresholds should be adjusted accordingly. For the DMZ and private DB VMs, autoscaling is less common, so monitoring and alerting become even more critical to ensure system health.

---

### A. Performing a Load Test

**1. Choose a Load-Testing Tool**

In this case we are using Apache Bench:

- **Apache Bench (ab):** A simple utility to send many HTTP requests.

**2. Install Apache Bench**

![Pasted image 20250204163918](Pasted%20image%2020250204163918.png)

This can be done using the following command:
```bash
sudo apt-get install apache2-utils
```

**2. Set Up and Run the Test (Example with Apache Bench)**

Since the public VM is your entry point, use its Public IP (or load balancer IP, if one is configured) as the target. For example:

```bash
# This command sends 10,000 requests with a concurrency of 1,000
ab -n 10000 -c 1000 http://<VNET_VM_IP_OF_PUBLIC_VM>/`
```

Replace `<PUBLIC_VM_IP>` with the Public IP address of your application VM.  
_During the test, monitor the CPU (and optionally disk I/O) metrics not only on the public VM but also on the DMZ (NVA) VM and, where applicable, on the private DB VM._

![Pasted image 20250204164121](Pasted%20image%2020250204164121.png)
We should then get a page showing the requests being sent

**3. Observing Performance**

- **Open the Metrics Blade in the Azure Portal:**  
    Select each VM (or their corresponding VM scale set if applicable) to observe the **CPU Percentage** and **Disk I/O**metrics during and after the test.
- **Take Note of the Peak Values:**  
    For example, if you observe a maximum CPU usage of around 3%, these values will guide your alert thresholds and autoscaling configurations.

---

### B. Creating Azure Monitor Alerts

Set up alerts to proactively notify you when key performance metrics deviate from expected values. Although autoscaling is an option on the application tier, alerts ensure you’re aware of issues across all tiers.

**1. Navigate to Azure Monitor**

- In the Azure Portal, search for **Monitor** and select it.

**2. Create a New Alert Rule for a Specific VM**

For each VM (public, DMZ, and optionally the private DB VM), perform these steps:

- **Scope:**  
    Click **“Select resource”** and choose the VM you want to monitor. (Repeat these steps for each target VM.)
    
- **Condition:**
    
    - Choose the signal **“Percentage CPU”** (or **Disk Bytes (I/O)** if desired).
    - Under **Alert logic**, set your threshold.  
        _For example, if heavy load only ever causes CPU usage to spike to around 3%, you might configure the rule to trigger at 3% or even 2%._
    - Set the evaluation period (e.g., every 1 minute) and click **“Done”**.
- **Action Group:**  
    Under **Actions**, click **“Select action group”** → **“Create action group”** (if one does not exist) and configure your preferred notification methods (email, SMS, push, webhook).
    
- **Alert Details:**  
    Provide a descriptive name such as “Public-VM_CPU_Usage_Above_3_Percent” (and similarly for the DMZ or DB VMs).
    
- **Review and Create:**  
    Confirm your settings and create the alert rule.
    

![Pasted image 20250204165756](Pasted%20image%2020250204165756.png)
_Repeat these steps to create additional alerts for disk I/O if needed._

Create an Action Group to send the email:
![Pasted image 20250204170150](Pasted%20image%2020250204170150.png)
![Pasted image 20250204170113](Pasted%20image%2020250204170113.png)
![Pasted image 20250204170256](Pasted%20image%2020250204170256.png)

---

### C. Visualizing Metrics on an Azure Dashboard

Centralizing your metrics and alerts in a single dashboard gives you real‑time insight into the health of each tier.

**1. Pinning Metric Charts**

- **Go to Azure Monitor → Metrics:**
    - Select the resource (e.g., the Public, DMZ, or Private VM).
    - Under **Metric Namespace**, choose the appropriate namespace (often **Virtual Machine Host**).
    - Select the desired metric (e.g., **Percentage CPU** or **Disk Bytes**).
    - Configure the aggregation (Average, Max, etc.) and time range (last 1 hour, 24 hours, etc.).
- **Pin the Chart:**  
    Click **“Pin to dashboard”**, then select an existing dashboard or create a new one, and give the tile a name.

**2. Pinning the Alerts Tile**

- In **Azure Monitor → Alerts**, look for the option to **“Pin”** the alerts summary to the dashboard.
- This tile will update in real time, showing any active or recently triggered alerts.

**3. Arranging Your Dashboard**

- Customize the layout by resizing and rearranging tiles so you can view the CPU usage and disk metrics from your Public, DMZ, and Private VMs side by side.

![Pasted image 20250204170610](Pasted%20image%2020250204170610.png)
![Pasted image 20250204170640](Pasted%20image%2020250204170640.png)



---

### D. Interpreting Your Load Test and Adjusting Configurations

**1. Analyze the Metrics**

- **Observed Peaks:**  
    If your maximum CPU usage under heavy load is only around 3% for your Public VM, confirm that the DMZ (NVA) and DB VM also operate within acceptable performance limits.
    
- **Threshold Adjustments:**  
    Set your alert and (if applicable) autoscaling thresholds close to these observed values. For instance, you might set an alert to trigger if CPU usage exceeds 3% or if disk I/O exceeds normal levels.
    

**2. Considerations for Autoscaling**

- While autoscaling is more common on the Public application tier, if you implement it, ensure that the scale-out rules reflect the low baseline usage.
- Autoscaling for the DMZ or DB VM is less typical; thus, focusing on detailed monitoring and alerting is critical to detect any anomalous behavior in these tiers.

**3. Validate with Ongoing Testing**

- Rerun your load tests periodically to validate that your alerts (and any autoscaling rules) continue to reflect the true performance of your environment.

---

### E. Summary

- **Load Testing:**  
    Use tools like Apache Bench, JMeter, or Locust to simulate traffic against your Public VM, thereby indirectly testing the DMZ and DB VMs.
- **Create Alerts:**  
    Configure Azure Monitor alerts on each VM (or VM scale set) for CPU usage and optionally disk I/O. Set thresholds based on observed values (e.g., around 3% CPU).
- **Dashboards:**  
    Pin metric charts and alerts to an Azure dashboard to gain a centralized, real‑time view of your system’s performance.
- **Autoscaling Consideration:**  
    While autoscaling may be configured on the Public VM, low observed CPU usage suggests that careful threshold tuning is essential. Focus on monitoring all tiers—the public application layer, the NVA in the DMZ, and the private DB—to ensure comprehensive performance and security.


By following these steps, you’ll have a robust observability and alerting setup that complements your secure three‑tier (Public, DMZ/NVA, Private) architecture, ensuring that you can detect and respond to performance issues before they impact your users.

By following these steps, you’ll have a robust observability and alerting setup that complements your secure three‑tier (Public, DMZ/NVA, Private) architecture, ensuring that you can detect and respond to performance issues before they impact your users.
