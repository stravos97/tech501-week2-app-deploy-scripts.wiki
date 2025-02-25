# 🗄️ Building the Database Layer

This guide walks you through setting up the database layer of our 2-tier architecture. We'll create a dedicated VM to host MongoDB, configure networking for security, and set up the database to store your application data.

## 🏗️ Architecture Overview

Here's what we'll build in this section:

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│                 │     │                 │     │                 │
│  Application    │────▶│    Private      │────▶│    MongoDB      │
│     Layer       │     │    Network      │     │    Database     │
│                 │     │                 │     │                 │
└─────────────────┘     └─────────────────┘     └─────────────────┘
   Public Subnet           Private Subnet         Database VM
```

## 📋 What You'll Learn

- Creating a secure database VM
- Setting up networking for database security
- Installing and configuring MongoDB
- Securing your database connections
- Troubleshooting common database issues

## 🔧 Creating the Database VM

A dedicated Database VM ensures that your application has a reliable and scalable data storage solution, separated from your application logic for better security and performance.

### What This Means for Beginners

We're creating a separate server specifically for our database. This is like having a dedicated vault for your valuable data, separate from the storefront (application) where customers interact. This separation provides:

- Better security (your database isn't directly exposed to the internet)
- Improved performance (dedicated resources for database operations)
- Easier scaling (you can upgrade the database independently from the application)
- Better reliability (issues with the application won't affect the database)

### Step-by-Step Instructions

1. **Create a New Virtual Machine:**
    - In the Azure Portal, click on **"Create a resource"** in the upper left corner.
    - Select **"Virtual Machine"**.
    
    - **Configuration Details:**
        
        - **Basics Tab:**
            - **Resource Group:** Use the same resource group as your application VMs.
              - *What this means:* Keeping all related resources in the same group makes them easier to manage.
            - **Virtual Machine Name:** `tech501-haashim-sparta-app-db-vm`
              - *What this means:* This is the name that identifies your database VM in Azure.
            - **Region:** Select the same region as your application VMs.
              - *What this means:* Keeping all VMs in the same region reduces latency between them.
            - **Image:** Choose **Ubuntu Server 22.04 LTS (x64, Gen2)**.
              - *What this means:* We're using the same operating system as our application VMs for consistency.
            - **Size:** Standard B1s
              - *What this means:* This is a cost-effective size suitable for development and testing databases.
            - **Authentication Type:** SSH public key
              - *What this means:* We're using the same secure authentication method as our application VMs.
            - **Username:** `adminuser`
            - **SSH Public Key:** Use the same SSH key as your application VMs.
              - *What this means:* Using the same key simplifies management while maintaining security.
        
        - **Disks Tab:**
            - **OS Disk Type:** Standard SSD
              - *What this means:* This provides a good balance of performance and cost for database operations.
        
        - **Networking Tab:**
            - **Virtual Network:** Use the same virtual network as the app VMs.
              - *What this means:* This allows your application and database to communicate securely.
            - **Subnet:** Select `private-subnet` to restrict direct internet access.
              - *What this means:* The private subnet isn't directly accessible from the internet, adding a layer of security.
            - **Public IP:** **Do not** assign a public IP for enhanced security.
              - *What this means:* Without a public IP, the database can't be directly accessed from the internet.
            - **NSG Rules:** Create a new NSG with rules to allow only SSH (port 22) and MongoDB port (default 27017).
              - *What this means:* These rules control what traffic can reach your database VM.
        
        - **Management, Advanced, and Tags Tabs:**
            - Leave default settings unless specific configurations are required.
    
    - **Review and Create:**
        - Review your configurations.
        - Click **"Create"** to deploy the Database VM.

### Setting Up Network Security Groups (NSGs) for the Database

1. **Create a New NSG:**
    
    - In the Azure Portal, search for "Network security groups"
    - Click "Add" to create a new NSG
    - Name: `tech501-haashim-mongodb-nsg`
    - Resource group: Use the same resource group as your VMs
    - Click "Review + create" and then "Create"

2. **Add Inbound Security Rules:**
    
    - Navigate to your newly created NSG
    - Go to "Inbound security rules" under "Settings"
    - Click "Add" to add each of the following rules:
    
    - **Allow SSH from Application Subnet:**
        - **Priority:** 1000
        - **Name:** AllowSSHFromAppSubnet
        - **Source:** IP Addresses
        - **Source IP addresses:** 10.0.2.0/24 (your application subnet CIDR)
        - **Destination:** Any
        - **Destination Port Range:** 22
        - **Protocol:** TCP
        - **Action:** Allow
        - **Description:** Allows SSH access from application subnet only.
    
    - **Allow MongoDB from Application Subnet:**
        - **Priority:** 1100
        - **Name:** AllowMongoDBFromAppSubnet
        - **Source:** IP Addresses
        - **Source IP addresses:** 10.0.2.0/24 (your application subnet CIDR)
        - **Destination:** Any
        - **Destination Port Range:** 27017
        - **Protocol:** TCP
        - **Action:** Allow
        - **Description:** Allows MongoDB connections from application subnet only.

3. **Associate NSG with Database VM Network Interface:**
    
    - Navigate to your Database VM in the Azure Portal
    - Go to "Networking" under "Settings"
    - Click on the network interface
    - Under "Settings", click "Network security group"
    - Select "Edit" and choose your MongoDB NSG from the dropdown
    - Click "Save"

### Troubleshooting VM Creation

| Issue | Possible Cause | Solution |
|-------|---------------|----------|
| Cannot create VM in private subnet | Subnet doesn't exist | Create the private subnet first |
| Cannot access VM after creation | No public IP and no jump host | Set up a jump host or Azure Bastion for access |
| NSG rules not taking effect | NSG not associated with network interface | Verify the NSG is correctly associated with the VM's network interface |

## 💻 Installing and Configuring MongoDB

MongoDB is a NoSQL database that stores data in flexible, JSON-like documents. It's well-suited for modern web applications due to its flexibility and scalability.

### What This Means for Beginners

We're installing the database software that will store all your application data. Think of MongoDB as a digital filing cabinet where your application can store and retrieve information as needed.

### Step-by-Step Instructions

1. **Access the Database VM via SSH:**
    
    - If you assigned a public IP (not recommended for production):
        
        ```bash
        ssh adminuser@<DB_VM_Public_IP>
        ```
        
    - If you didn't assign a public IP (recommended), access through a jump host:
        
        ```bash
        # First SSH to your application VM (which has a public IP)
        ssh adminuser@<App_VM_Public_IP>
        
        # Then SSH to your database VM using its private IP
        ssh adminuser@<DB_VM_Private_IP>
        ```
        
        - **Note:** You can find the private IP of your database VM in the Azure Portal under the VM's "Networking" section.
        - **Expected Output:** You'll be connected to your database VM's command line.

2. **Update and Upgrade System Packages:**
    
    ```bash
    sudo apt-get update -y
    sudo apt-get upgrade -y
    ```
    
    - **Explanation:**
        - `apt-get update`: Refreshes the list of available packages.
        - `apt-get upgrade`: Installs newer versions of installed packages.
        - `-y`: Automatically answers "yes" to prompts.
    - **Expected Output:** Lists of packages being updated and installed.

3. **Install MongoDB:**
    
    ```bash
    sudo apt-get install -y mongodb
    ```
    
    - **Explanation:** Installs the MongoDB database server from Ubuntu's package repository.
    - **Expected Output:** Progress information as MongoDB and its dependencies are installed.
    
    > **Note for Beginners:** This installs the version of MongoDB available in Ubuntu's repositories. For newer versions, you would need to add MongoDB's official repository first.

4. **Verify MongoDB Installation:**
    
    ```bash
    mongod --version
    ```
    
    - **Explanation:** Displays the installed MongoDB version.
    - **Expected Output:** Version information for the MongoDB server.

5. **Configure MongoDB to Accept Remote Connections:**
    
    - **Edit MongoDB Configuration File:**
        
        ```bash
        sudo nano /etc/mongodb.conf
        ```
        
        - **Explanation:** Opens the MongoDB configuration file in the nano text editor.
        - **Expected Output:** The configuration file opens in the editor.
    
    - **Modify Bind IP:**
        - Locate the line that starts with `bind_ip` and change it from `127.0.0.1` to `0.0.0.0`:
            
            ```
            bind_ip = 0.0.0.0
            ```
            
        - **Explanation:** 
          - `127.0.0.1` means MongoDB only accepts connections from the same machine.
          - `0.0.0.0` means MongoDB accepts connections from any IP address.
          - *What this means for beginners:* This is like changing your store from "appointment only" to "open to the public."
        
        > **Security Note:** This configuration allows connections from any IP address. In a production environment, you should:
        > 1. Use a more restrictive IP range or specific IPs
        > 2. Set up authentication for MongoDB
        > 3. Use SSL/TLS for encrypted connections
        > 4. Rely on your NSG rules to restrict access to trusted sources
    
    - **Save and Exit:**
        - Press `CTRL + X`, then `Y`, and `Enter` to save changes.

6. **Enable and Restart MongoDB:**
    
    ```bash
    sudo systemctl enable mongodb
    sudo systemctl restart mongodb
    sudo systemctl status mongodb
    ```
    
    - **Explanation:**
        - `enable mongodb`: Configures MongoDB to start automatically when the VM boots.
        - `restart mongodb`: Restarts the MongoDB service to apply the configuration changes.
        - `status mongodb`: Checks if MongoDB is running correctly.
    - **Expected Output:** You should see "active (running)" in green text.

7. **Verify MongoDB is Listening for Remote Connections:**
    
    ```bash
    sudo netstat -plntu | grep mongo
    ```
    
    - **Explanation:** Shows network connections and listening ports related to MongoDB.
    - **Expected Output:** You should see MongoDB listening on port 27017 on all interfaces (0.0.0.0).

8. **Create a Test Database (Optional):**
    
    ```bash
    # Connect to MongoDB
    mongo
    
    # Inside the MongoDB shell, create a test database
    use testdb
    
    # Create a test collection with a document
    db.test.insert({name: "Test Document", created: new Date()})
    
    # Verify the document was created
    db.test.find()
    
    # Exit the MongoDB shell
    exit
    ```
    
    - **Explanation:** This creates a simple test database and collection to verify MongoDB is working correctly.
    - **Expected Output:** The inserted document should be displayed when you run the find command.

9. **Freeze MongoDB Version (Optional):**
    
    ```bash
    echo "mongodb hold" | sudo dpkg --set-selections
    echo "mongodb-server hold" | sudo dpkg --set-selections
    echo "mongodb-clients hold" | sudo dpkg --set-selections
    ```
    
    - **Explanation:** This prevents the MongoDB packages from being automatically upgraded, which could potentially cause compatibility issues.
    - **Expected Output:** No output if successful.
    - *What this means for beginners:* This is like telling your system "don't change this software during updates" to prevent unexpected changes.

### Troubleshooting MongoDB Installation

| Issue | Possible Cause | Solution |
|-------|---------------|----------|
| "Failed to start MongoDB" error | Configuration error | Check `/var/log/mongodb/mongodb.log` for specific errors |
| Cannot connect to MongoDB remotely | Bind IP not set correctly | Verify `bind_ip = 0.0.0.0` in the configuration file |
| MongoDB port not open | NSG rules blocking traffic | Verify port 27017 is allowed in your NSG |
| MongoDB service not running | Service failed to start | Run `sudo systemctl start mongodb` and check status |
| "Permission denied" errors | File permission issues | Check ownership of MongoDB data directory with `ls -la /var/lib/mongodb` |

## 🔒 Securing Your MongoDB Database

For a production environment, you should implement additional security measures for your MongoDB database.

### What This Means for Beginners

These steps add extra layers of security to your database, like adding a security guard and alarm system to your data vault.

### Step-by-Step Instructions

1. **Enable MongoDB Authentication:**
    
    - **Create an Admin User:**
        
        ```bash
        # Connect to MongoDB
        mongo
        
        # Switch to the admin database
        use admin
        
        # Create an admin user
        db.createUser({
          user: "adminUser",
          pwd: "securePassword123",
          roles: [ { role: "userAdminAnyDatabase", db: "admin" } ]
        })
        
        # Exit MongoDB shell
        exit
        ```
    
    - **Edit MongoDB Configuration to Enable Authentication:**
        
        ```bash
        sudo nano /etc/mongodb.conf
        ```
        
        - Add or modify the following line:
            
            ```
            auth = true
            ```
        
        - Save and exit (CTRL+X, then Y, then Enter)
    
    - **Restart MongoDB:**
        
        ```bash
        sudo systemctl restart mongodb
        ```

2. **Create a Database User for Your Application:**
    
    ```bash
    # Connect to MongoDB with admin credentials
    mongo -u adminUser -p securePassword123 --authenticationDatabase admin
    
    # Create a database for your application
    use spartaApp
    
    # Create a user for your application
    db.createUser({
      user: "spartaAppUser",
      pwd: "anotherSecurePassword456",
      roles: [ { role: "readWrite", db: "spartaApp" } ]
    })
    
    # Exit MongoDB shell
    exit
    ```

3. **Update Your Application's Connection String:**
    
    - In your application's environment variables or configuration, use a connection string with authentication:
        
        ```
        mongodb://spartaAppUser:anotherSecurePassword456@<DB_VM_Private_IP>:27017/spartaApp
        ```

### Troubleshooting Authentication

| Issue | Possible Cause | Solution |
|-------|---------------|----------|
| "Authentication failed" error | Incorrect credentials | Verify username, password, and authentication database |
| Cannot create users | Not connected as admin | Connect with admin privileges first |
| Application cannot connect | Connection string format incorrect | Verify the connection string format |

## 🎯 Learning Outcomes

By completing this section, you've learned how to:

- Create a dedicated database VM in a private subnet
- Configure network security for database access
- Install and configure MongoDB
- Set up MongoDB to accept connections from your application
- Implement basic security measures for your database

## 🔍 Next Steps

Now that you have your database VM set up, the next step is to [connect your application to the database](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Joining-The-VMs-Together#connecting-the-application-vm-to-the-database-vm).
