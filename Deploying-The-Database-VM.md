## Configuring the Second VM

The second VM will serve as an additional instance for your application, enhancing scalability and reliability.

### Creating the Second VM

1. **Create a New Virtual Machine:**
    - Follow the same steps as creating the first VM with slight modifications.
        
    - **Configuration Details:**
        
        - **Virtual Machine Name:** `tech501-haashim-second-deploy-app-vm`
        - **Networking:**
            - **Subnet:** Ensure it’s in the same virtual network as the first VM.
            - **Public IP:** Assign a new public IP address.
            - **NSG Rules:** Allow SSH (port 22), HTTP (port 80), and custom port **3000** for application traffic.
    - **Review and Create:**
        
        - After configuring, click **"Create"** to deploy the second VM.

### Setting Up Network Security Groups (NSGs)

NSGs control inbound and outbound traffic to your VMs. Proper configuration ensures security and accessibility.

1. **Create a New NSG:**
    
    - Name: `tech501-haashim-sparta-app-allow-HTTP-SSH-3000`
2. **Add Inbound Security Rules:**
    
    - **Allow SSH:**
        - **Priority:** 1000
        - **Source:** Any
        - **Source Port Range:** *
        - **Destination:** Any
        - **Destination Port Range:** 22
        - **Protocol:** TCP
        - **Action:** Allow
        - **Description:** Allows SSH access.
    - **Allow HTTP:**
        - **Priority:** 1100
        - **Source:** Any
        - **Source Port Range:** *
        - **Destination:** Any
        - **Destination Port Range:** 80
        - **Protocol:** TCP
        - **Action:** Allow
        - **Description:** Allows HTTP traffic.
    - **Allow Custom Port 3000:**
        - **Priority:** 1200
        - **Source:** Any
        - **Source Port Range:** *
        - **Destination:** Any
        - **Destination Port Range:** 3000
        - **Protocol:** TCP
        - **Action:** Allow
        - **Description:** Allows application traffic on port 3000.
3. **Associate NSG with VM Network Interface:**
    
    - Navigate to the **Network Interface** of your second VM.
    - Associate the newly created NSG `tech501-haashim-sparta-app-allow-HTTP-SSH-3000` with the NIC.

## Setting Up the Database VM

A dedicated Database VM ensures that your application has a reliable and scalable data storage solution.

### Creating the Database VM

1. **Create a New Virtual Machine:**
    - Follow the steps similar to creating the first and second VMs.
        
    - **Configuration Details:**
        
        - **Virtual Machine Name:** `tech501-haashim-sparta-app-db-vm`
        - **OS:** Ubuntu Server 22.04 LTS (x64, Gen2)
        - **Size:** Standard B1s
        - **Authentication Type:** SSH public key
        - **SSH Key:** Use the existing SSH key.
    - **Networking:**
        
        - **Virtual Network:** Use the same virtual network as the app VMs.
        - **Subnet:** Select `private-subnet` to restrict direct internet access.
        - **Public IP:** **Do not** assign a public IP for enhanced security.
        - **NSG Rules:** Allow only SSH (port 22) and MongoDB port (default 27017).
    - **Review and Create:**
        
        - After configuring, click **"Create"** to deploy the Database VM.

### Installing and Configuring MongoDB

1. **Access the Database VM via SSH:**
    
    - Open your terminal and connect:
        
        
        `ssh adminuser@<DB_VM_Public_IP>`
        
        - **Note:** If you didn't assign a public IP, access the VM through a jump host or Azure Bastion.
2. **Update and Upgrade System Packages:**
    
    
    `sudo apt-get update -y` 
    `sudo apt-get upgrade -y`
    
3. **Install MongoDB:**
    
    
    `sudo apt-get install -y mongodb`
    
    - **Explanation:** Installs the MongoDB database server.
4. **Configure MongoDB to Accept Remote Connections:**
    
    - **Edit MongoDB Configuration File:**
        
        
        `sudo nano /etc/mongodb.conf`
        
    - **Modify Bind IP:**
        - Locate the line that starts with `bind_ip` and change it from `127.0.0.1` to `0.0.0.0`:
            
            
            `bind_ip = 0.0.0.0`
            
        - **Explanation:** Allows MongoDB to accept connections from any IP address. **Security Note:** This configuration is suitable for testing but should be secured for production environments.
    - **Save and Exit:**
        - Press `CTRL + X`, then `Y`, and `Enter` to save changes.
5. **Enable and Restart MongoDB:**
    
    
    `sudo systemctl enable mongod` 
    `sudo systemctl restart mongod` 
    `sudo systemctl status mongod`
    
    - **Explanation:**
        - `enable mongod`: Ensures MongoDB starts on system boot.
        - `restart mongod`: Restarts the MongoDB service to apply configuration changes.
        - `status mongod`: Checks if MongoDB is running correctly.
6. **Freeze MongoDB Version (Optional):**
    
    - Prevents MongoDB from being updated automatically:
        
        
        `echo "mongodb-org hold" | sudo dpkg --set-selections echo "mongodb-org-database hold" | sudo dpkg --set-selections echo "mongodb-org-server hold" | sudo dpkg --set-selections echo "mongodb-mongosh hold" | sudo dpkg --set-selections echo "mongodb-org-mongos hold" | sudo dpkg --set-selections echo "mongodb-org-tools hold" | sudo dpkg --set-selections`
        
        - **Explanation:** Locks the MongoDB packages to prevent unintended upgrades.
