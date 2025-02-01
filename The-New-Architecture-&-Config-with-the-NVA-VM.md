The goal is to keep the database (DB) private and secure while still allowing the application tier—and your own SSH connections—to reach it via a secured “middle” tier. In this design, a Network Virtual Appliance (NVA) in a DMZ (bastion) subnet filters and forwards traffic from the publicly accessible application VMs to the private DB VM.

> **Insert Diagram Here**  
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
        
        - **Purpose:** Acts as a secure “middle” layer (or bastion) and houses a Network Virtual Appliance (NVA).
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
        - NSG allows inbound traffic on ports 22 and 80 (and optionally 3000).
        - Has a Public IP for external access.
    - **VM #2 (NVA/Bastion) in the DMZ Subnet:**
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
    
- **DMZ/Bastion Layer:**  
    Routing inbound traffic through a middle layer (the DMZ) allows additional inspection (firewall, logging, intrusion detection) before traffic reaches the private subnet.
    
- **Least Privilege:**  
    NSGs and route tables restrict traffic to only what is necessary for each tier, reducing the attack surface.
    

---

### E. Summary of the Architecture

- **Public Subnet:**  
    Hosts the application VMs with minimal exposure (HTTP and SSH).
- **DMZ Subnet:**  
    Houses the NVA/bastion VM that filters and forwards traffic.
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
    

---

### **Step 2. Create and Associate Network Security Groups (NSGs)**

#### **A. Create the NSGs**

1. **Navigate to NSGs:**  
    Search for **“Network security groups”** in the Azure portal.
    
2. **Create NSG for Public Subnet:**
    
    - Click **“+ Create”**.
    - **Basics:**
        - **Resource Group:** `tech501`
        - **Name:** `tech501-public-nsg`
        - **Region:** UK South
    - Click **“Review + create”**, then **“Create”**.
3. **Repeat for DMZ and Private Subnets:**
    
    - Create `tech501-dmz-nsg` for the DMZ subnet.
    - Create `tech501-private-nsg` for the private subnet.

#### **B. Configure Inbound Security Rules**

1. **For the Public NSG (`tech501-public-nsg`):**
    
    - **Allow HTTP:**
        - **Priority:** 100
        - **Source:** Any
        - **Destination Port:** 80
        - **Protocol:** TCP
        - **Action:** Allow
    - **Allow SSH:**
        - **Priority:** 110
        - **Source:** Any (limit this in production)
        - **Destination Port:** 22
        - **Protocol:** TCP
        - **Action:** Allow
2. **For the DMZ NSG (`tech501-dmz-nsg`):**
    
    - **Allow SSH (Management):**
        - **Priority:** 100
        - **Source:** A known IP range (or the public subnet’s range)
        - **Destination Port:** 22
        - **Protocol:** TCP
        - **Action:** Allow
    - _(Additional rules can be added as needed.)_
3. **For the Private NSG (`tech501-private-nsg`):**
    
    - **Allow SSH from DMZ Only:**
        - **Priority:** 100
        - **Source:** `10.0.3.0/24` (DMZ subnet)
        - **Destination Port:** 22
        - **Protocol:** TCP
        - **Action:** Allow
    - **Allow MongoDB (or DB Port) from DMZ/App VM:**
        - **Priority:** 110
        - **Source:** DMZ subnet (or a specific IP range)
        - **Destination Port:** 27017
        - **Protocol:** TCP
        - **Action:** Allow

#### **C. Associate NSGs with Subnets**

1. **For the Public Subnet:**
    
    - Go to **Virtual Networks** → Select `tech501-haashim-3-subnet-vnet` → **Subnets**.
    - Click the **public** subnet and associate it with `tech501-public-nsg`.
2. **Repeat:**
    
    - Associate the **dmz-subnet** with `tech501-dmz-nsg`.
    - Associate the **private** subnet with `tech501-private-nsg`.

_Alternatively, NSGs can be applied directly to the VM NICs for more granular control._

---

### **Step 3. Create the Virtual Machines**

#### **A. Create the App VM (Public Subnet)**

1. **Navigate to Virtual Machines:**  
    Search for **“Virtual machines”** in the portal and click **“+ Create” → “+ Virtual machine”**.
    
2. **Configure Basics:**
    
    - **Subscription:** Your subscription
    - **Resource Group:** `tech501`
    - **Name:** `tech501-haashim-in-3-subnet-sparta-app`
    - **Region:** UK South
    - **Availability Zone:** Choose Zone **1**
    - **Image:** Use your custom image (e.g., `tech501-haashim-ready-to-run-app-vm-img - Gen2`) or Ubuntu
    - **Size:** **Standard B1s**
    - **Authentication:** SSH public key with username `adminuser` and key `tech-501-haashim-az-key`
    - **Public Inbound Ports:** Select **SSH, HTTP**
3. **Disks and Networking:**
    
    - **Networking:**
        - **Virtual Network:** `tech501-haashim-3-subnet-vnet`
        - **Subnet:** `public`
        - **Public IP:** Create a new Public IP (e.g., `tech501-haashim-in-3-subnet-sparta-app-ip`)
4. **Review + Create:**  
    Validate and click **“Create”**.
    

#### **B. Create the DMZ VM (Bastion/NVA in DMZ Subnet)**

1. **Create New VM:**  
    Click **“+ Create” → “+ Virtual machine”**.
    
2. **Configure Basics:**
    
    - **Name:** `tech501-haashim-in-3-subnet-sparta-app-nva`
    - **Region:** UK South
    - **Availability Zone:** Select Zone **2**
    - **Image:** Ubuntu Server 22.04 LTS - Gen2
    - **Size:** **Standard B1s**
    - **Authentication:** SSH public key (username `adminuser`, key `tech-501-haashim-az-key`)
    - **Public Inbound Ports:** Select **SSH**
3. **Disks and Networking:**
    
    - **Networking:**
        - **Virtual Network:** `tech501-haashim-3-subnet-vnet`
        - **Subnet:** `dmz-subnet`
        - **Public IP:** Create a new Public IP (e.g., `tech501-haashim-in-3-subnet-sparta-app-nva-ip`)
4. **Review + Create:**  
    Validate and create the VM.
    

#### **C. (Optional) Create the Database VM (Private Subnet)**

1. **Create New VM:**  
    Click **“+ Create” → “+ Virtual machine”**.
    
2. **Configure Basics:**
    
    - **Name:** `tech501-haashim-db-vm`
    - **Region:** UK South
    - **Image:** Ubuntu Server (or your MongoDB image)
    - **Size:** **Standard B1s**
    - **Authentication:** SSH public key (username `adminuser`, key `tech-501-haashim-az-key`)
    - **Public Inbound Ports:** **None**
3. **Disks and Networking:**
    
    - **Networking:**
        - **Virtual Network:** `tech501-haashim-3-subnet-vnet`
        - **Subnet:** `private`
        - **Public IP:** **None**
4. **Review + Create:**  
    Validate and create the VM.
    

---

### **Step 4. Enable IP Forwarding on the DMZ VM NIC**

For the DMZ VM to act as your network virtual appliance (NVA):

1. **Locate the DMZ VM’s NIC:**
    
    - Go to **Virtual Machines**, select the DMZ VM (e.g., `tech501-haashim-in-3-subnet-sparta-app-nva`), then click **Networking** and select its NIC (e.g., `tech501-haashim-in-3-subnet-sparta-app-nva731_22`).
2. **Enable IP Forwarding:**
    
    - In the NIC settings, find **IP configurations** and toggle **IP forwarding** to **Enabled**.
    - Click **“Save”**.
3. **Enable IP Forwarding in Linux (Optional but Recommended):**
    
    - SSH into the DMZ VM.
    - Edit `/etc/sysctl.conf` and ensure the line:
        
        bash
        
        Copy
        
        `net.ipv4.ip_forward=1`
        
        is uncommented.
    - Save the file and run:
        
        bash
        
        Copy
        
        `sudo sysctl -p`
        
    - Verify with:
        
        bash
        
        Copy
        
        `sysctl net.ipv4.ip_forward`
        
        It should return `net.ipv4.ip_forward = 1`.

---

### **Step 5. Create a Route Table (UDR) to Force Traffic via the DMZ**

This UDR forces any traffic from the public subnet destined for the private subnet to be routed via the DMZ VM.

#### **A. Create the Route Table**

1. **Navigate to Route Tables:**  
    In the Azure portal, search for **“Route tables”**.
    
2. **Create a New Route Table:**
    
    - Click **“+ Create”**.
    - **Basics:**
        - **Subscription:** Your subscription
        - **Resource Group:** `tech501`
        - **Name:** `tech501-haashim-to-private-subnet-rt`
        - **Region:** UK South
    - Click **“Review + create”** and then **“Create”**.

#### **B. Add a Route to the Route Table**

1. **Open the Route Table:**
    
    - Select `tech501-haashim-to-private-subnet-rt` from the list.
2. **Add a Route:**
    
    - Under **Settings**, click **“Routes”** then **“+ Add”**.
        - **Route Name:** `tech501-naashim-to-private-subnet-route`
        - **Destination Type:** IP Addresses
        - **Destination IP/CIDR:** `10.0.4.0/24`
        - **Next Hop Type:** Virtual appliance
        - **Next Hop Address:** `10.0.3.4`  
            _(This should be the DMZ VM’s private IP in the `dmz-subnet`.)_
    - Click **“OK”** or **“Save”**.

#### **C. Associate the Route Table with the Public Subnet**

1. **Associate the Route Table:**
    - In the route table’s settings, click **“Subnets”** then **“Associate”**.
    - **Virtual Network:** Select `tech501-haashim-3-subnet-vnet`
    - **Subnet:** Choose the **public** subnet (10.0.2.0/24).
    - Click **“OK”**.

> **Note:** With this configuration active, any traffic from the public subnet to `10.0.4.0/24` (the private subnet) is routed via the DMZ at IP `10.0.3.4`.

---

### **Step 6. Test and Verify Your Setup**

1. **Verify NSG Rules:**  
    Use Azure’s **Network Watcher** tools to test connectivity and ensure that only allowed traffic is flowing.
    
2. **Test Public Access:**  
    From an external network, access the Public IP of the App VM on ports 80 (HTTP) and 22 (SSH).
    
3. **Test the Route:**  
    SSH into the App VM and attempt to connect to the DB VM (e.g., using MongoDB on port 27017). The traffic should be routed via the DMZ.
    
4. **Confirm DB Isolation:**  
    Ensure the DB VM does not have a Public IP and cannot be directly accessed from the Internet.
    

---

## 3. Configuring iptables on the NVA VM

Now that the DMZ (NVA) VM is set up and IP forwarding is enabled, configure its firewall using iptables.

### **A. Create the iptables Script**

1. **SSH into the NVA VM.**
    
2. **Create a New Script File:**
    
    bash
    
    Copy
    
    `sudo nano config-ip-tables.sh`
    
3. **Paste the Following Script:**  
    (Each section includes comments explaining its purpose.)
    
    bash
    
    Copy
    
    `#!/bin/bash  echo "Configuring iptables..."  # Allow loopback traffic (lo interface) sudo iptables -A INPUT -i lo -j ACCEPT sudo iptables -A OUTPUT -o lo -j ACCEPT  # Allow established and related incoming connections sudo iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT  # Allow established outgoing connections sudo iptables -A OUTPUT -m state --state ESTABLISHED -j ACCEPT  # Drop invalid packets sudo iptables -A INPUT -m state --state INVALID -j DROP  # Allow incoming SSH (port 22) for management sudo iptables -A INPUT -p tcp --dport 22 -m state --state NEW,ESTABLISHED -j ACCEPT sudo iptables -A OUTPUT -p tcp --sport 22 -m state --state ESTABLISHED -j ACCEPT  # (Optional) Restrict SSH to only come from the public subnet: # sudo iptables -A INPUT -p tcp -s 10.0.2.0/24 --dport 22 -m state --state NEW,ESTABLISHED -j ACCEPT # sudo iptables -A OUTPUT -p tcp --sport 22 -m state --state ESTABLISHED -j ACCEPT  # Allow forwarding of MongoDB traffic (TCP port 27017) from public subnet to private subnet sudo iptables -A FORWARD -p tcp -s 10.0.2.0/24 -d 10.0.4.0/24 --dport 27017 -m tcp -j ACCEPT  # Allow ICMP (ping) traffic from public subnet to private subnet sudo iptables -A FORWARD -p icmp -s 10.0.2.0/24 -d 10.0.4.0/24 -m state --state NEW,ESTABLISHED -j ACCEPT  # Set default policies to DROP for any unmatched traffic sudo iptables -P INPUT DROP sudo iptables -P FORWARD DROP  echo "Done!" echo ""  # Make iptables rules persistent (survive reboot) echo "Making iptables rules persistent..." sudo DEBIAN_FRONTEND=noninteractive apt install iptables-persistent -y echo "Done!" echo ""`
    
4. **Save and Exit:**  
    Press **Ctrl+O** to save and **Ctrl+X** to exit.
    
5. **Make the Script Executable:**
    
    bash
    
    Copy
    
    `sudo chmod +x config-ip-tables.sh`
    
6. **Verify Permissions:**
    
    bash
    
    Copy
    
    `ls -l config-ip-tables.sh`
    
    Ensure it shows executable permissions (e.g., `-rwxr-xr-x`).
    

### **B. Run the iptables Script**

1. **Execute the Script:**
    
    bash
    
    Copy
    
    `sudo ./config-ip-tables.sh`
    
2. **Review the Output:**  
    The script will configure iptables to allow:
    
    - Loopback traffic
    - Established connections
    - SSH access
    - Forwarding of MongoDB (TCP port 27017) and ICMP traffic  
        All other traffic is dropped.

---

## 4. Final Summary

- **Route Table and UDR:**  
    You created a route table (`tech501-haashim-to-private-subnet-rt`) with a route sending traffic destined for `10.0.4.0/24` via the DMZ’s IP (e.g., `10.0.3.4`). This table was associated with the Public subnet.
    
- **IP Forwarding:**  
    Enabled on both the DMZ VM’s NIC (in Azure) and in the Linux OS (via sysctl) to allow proper packet forwarding.
    
- **iptables Configuration:**  
    A custom Bash script sets firewall rules on the NVA (DMZ) VM to allow only necessary traffic (SSH, MongoDB, ping) while dropping all other packets.
    
- **Overall Architecture:**  
    A 3‑subnet design that segments the environment into Public (App VM), DMZ (NVA/bastion), and Private (DB VM) tiers. This design enforces security by ensuring that only approved traffic can reach the DB VM.