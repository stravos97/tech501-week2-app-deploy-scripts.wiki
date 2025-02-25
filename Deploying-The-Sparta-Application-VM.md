# 🚀 Deploying the Application Layer

This guide walks you through setting up the application layer of our 2-tier architecture. We'll create VMs to host our Node.js application, configure networking, and set up the necessary software.

## 🏗️ Architecture Overview

Here's what we'll build in this section:

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│                 │     │                 │     │                 │
│    Internet     │────▶│     NGINX       │────▶│    Node.js      │
│    (Users)      │     │  (Reverse Proxy)│     │  (Application)  │
│                 │     │                 │     │                 │
└─────────────────┘     └─────────────────┘     └─────────────────┘
                              Port 80               Port 3000
```

![Application Architecture](images/IMG-081247-1.png)

## 📋 What You'll Learn

- Creating and configuring Azure VMs
- Setting up networking and security
- Installing necessary software (NGINX, Node.js, PM2)
- Deploying your application code
- Configuring a reverse proxy
- Managing your application with PM2

## 🔧 Creating the First VM for the Application

This VM will host your application. We'll set it up with Ubuntu Server and necessary configurations.

### What This Means for Beginners

We're creating a virtual computer in the cloud that will run our web application. Think of it like renting a computer in Microsoft's data center that you can access remotely.

### Step-by-Step Instructions

1. **Log in to Azure Portal:**
    
    - Navigate to [Azure Portal](https://portal.azure.com/) and sign in with your credentials.
    
2. **Create a New Virtual Machine:**
    
    - **Steps:**
        - Click on **"Create a resource"** in the upper left corner.
        - Select **"Virtual Machine"**.
        
    - **Configuration Details:**
        - **Basics Tab:**
            - **Resource Group:** Create a new resource group or use an existing one.
              - *What this means:* A resource group is like a folder that keeps all related Azure resources organized together.
            - **Virtual Machine Name:** `tech501-haashim-first-deploy-app-vm`
              - *What this means:* This is the name that identifies your VM in Azure.
            - **Region:** Select a region closest to your users for better performance.
              - *What this means:* Choose a data center location that's geographically close to your users for faster response times.
            - **Image:** Choose **Ubuntu Server 22.04 LTS (x64, Gen2)**.
              - *What this means:* This is the operating system for your VM. Ubuntu is a popular Linux distribution that's stable and secure.
            - **Size:** Select **Standard B1s** for cost-effectiveness.
              - *What this means:* This determines how powerful your VM is (CPU, memory, etc.). B1s is a budget-friendly option good for development and testing.
            - **Authentication Type:** Select **SSH public key** for secure access.
              - *What this means:* This is how you'll securely log into your VM. SSH keys are more secure than passwords.
            - **Username:** `adminuser`
            - **SSH Public Key:** Paste your generated SSH public key.
              - *What this means:* This is like a digital key that only you possess, allowing secure access to your VM.
        
        - **Disks Tab:**
            - **OS Disk Type:** **Standard SSD** offers a balance between performance and cost.
              - *What this means:* This determines the type of storage for your VM. Standard SSD provides good performance at a reasonable price.
        
        - **Networking Tab:**
            - **Virtual Network:** Use an existing virtual network or create a new one.
              - *What this means:* This is the virtual network infrastructure that connects your VMs.
            - **Subnet:** Select your public subnet to allow internet access.
              - *What this means:* A subnet is a segment of your virtual network. The public subnet allows internet access.
            - **Public IP:** Ensure a public IP is assigned for external access.
              - *What this means:* This is the address that allows your VM to be accessed from the internet.
            - **NIC Network Security Group:** Create a new NSG or use an existing one.
              - *What this means:* This acts as a firewall, controlling what traffic can reach your VM.
                - **Inbound Port Rules:** Allow SSH (port 22) and HTTP (port 80).
                  - *What this means:* Port 22 allows you to connect to your VM via SSH. Port 80 allows web traffic.
        
        - **Management, Advanced, and Tags Tabs:**
            - Leave default settings unless specific configurations are required.
    
    - **Review and Create:**
        - Review your configurations.
        - Click **"Create"** to deploy the VM.

### Troubleshooting VM Creation

| Issue | Possible Cause | Solution |
|-------|---------------|----------|
| Deployment fails | Resource quota exceeded | Request a quota increase or use a different region |
| Cannot connect via SSH | NSG rules blocking traffic | Verify port 22 is open in your NSG |
| VM is slow to create | High demand in selected region | Be patient or try a different region |

## 💻 Installing Necessary Software on the VM

After creating the VM, you'll need to install essential software like NGINX, Node.js, and Git.

### What This Means for Beginners

We're installing the software our application needs to run:
- NGINX: Acts as a "front desk" for our application, directing visitors to the right place
- Node.js: The environment that runs our JavaScript application
- Git: Helps us download and manage our application code

### Step-by-Step Instructions

1. **Access the VM via SSH:**
    
    - Open your terminal or command prompt.
    - Connect to your VM using SSH:
        
        ```bash
        ssh adminuser@<VM_Public_IP>
        ```
        
        - **Explanation:** Replace `<VM_Public_IP>` with your VM's public IP address. This command initiates a secure connection to your VM.
        - **Expected Output:** You'll be prompted to confirm the connection, then asked for your SSH key passphrase if you set one.

2. **Update and Upgrade System Packages:**
    
    - Run the following commands to ensure your system is up-to-date:
        
        ```bash
        sudo apt-get update -y
        sudo apt-get upgrade -y
        ```
        
        - **Explanation:**
            - `sudo`: Executes the command with superuser (administrator) privileges.
            - `apt-get update`: Fetches the latest package lists from repositories (like checking what new software versions are available).
            - `apt-get upgrade`: Installs the newest versions of all packages (like installing all available updates).
            - `-y`: Automatically answers "yes" to prompts (so you don't have to confirm each step).
        - **Expected Output:** You'll see a list of packages being updated and installed.

3. **Install NGINX:**
    
    - NGINX will serve as a web server and reverse proxy:
        
        ```bash
        sudo apt-get install nginx -y
        sudo systemctl status nginx
        ```
        
        - **Explanation:**
            - `apt-get install nginx`: Installs the NGINX web server.
            - `systemctl status nginx`: Checks if NGINX is running properly.
        - **Expected Output:** You should see "active (running)" in green text.

4. **Install Node.js and NPM:**
    
    - Node.js is a JavaScript runtime, and NPM is its package manager:
        
        ```bash
        sudo apt-get install nodejs -y
        sudo apt-get install npm -y
        node -v
        npm -v
        ```
        
        - **Explanation:**
            - `apt-get install nodejs npm`: Installs Node.js and NPM.
            - `node -v`: Displays the installed Node.js version.
            - `npm -v`: Displays the installed NPM version.
        - **Expected Output:** Version numbers for Node.js and NPM.

5. **Install Git:**
    
    - Git is needed to clone your application repository:
        
        ```bash
        sudo apt-get install git -y
        git --version
        ```
        
        - **Explanation:**
            - `apt-get install git`: Installs Git version control system.
            - `git --version`: Verifies Git installation by displaying its version.
        - **Expected Output:** Git version number.

### Troubleshooting Software Installation

| Issue | Possible Cause | Solution |
|-------|---------------|----------|
| "Permission denied" errors | Not using sudo | Prefix commands with `sudo` |
| Package installation fails | Network issues or repository problems | Try `sudo apt-get update` again and retry |
| NGINX not starting | Port 80 already in use | Check with `sudo netstat -tuln \| grep 80` and stop the conflicting service |
| Node.js version too old | Default repository has older version | Use a Node.js version manager like NVM or add Node.js official repository |

## 📦 Deploying the App Using Git Clone

Deploying your application code to the VM can be done using Git Clone, which downloads your code directly from GitHub.

### What This Means for Beginners

We're downloading our application code from GitHub to our VM. Think of this like downloading the instruction manual and parts needed to assemble your application.

### Step-by-Step Instructions

1. **Upload Code to GitHub:**
    
    - Ensure your application code is committed and pushed to your GitHub repository `tech501-sparta-app`.
    
2. **Clone Repository on VM:**
    
    - SSH into your VM:
        
        ```bash
        ssh adminuser@<VM_Public_IP>
        ```
        
    - Navigate to the home directory:
        
        ```bash
        cd ~
        ```
        
    - Clone the GitHub repository:
        
        ```bash
        git clone https://github.com/Haashimc123/tech501-sparta-app.git
        ```
        
        - **Explanation:** Downloads the repository from GitHub to your VM.
        - **Expected Output:** Progress information as files are downloaded.
    
    - Navigate into the cloned repository:
        
        ```bash
        cd tech501-sparta-app
        ```
        
3. **Install NPM Dependencies and Start the App:**
    
    - Install the required Node.js packages:
        
        ```bash
        npm install
        ```
        
        - **Explanation:** Reads the `package.json` file and installs all listed dependencies.
        - **Expected Output:** Progress bars as packages are downloaded and installed.
    
    - Start the application:
        
        ```bash
        npm start
        ```
        
        - **Explanation:** Runs the application, typically starting a server that listens on port 3000.
        - **Expected Output:** Messages indicating the server has started successfully.
    
4. **Verify App Deployment:**
    
    - Open a new terminal window (keep the current one running).
    - Obtain the VM's public IP from the Azure Portal.
    - Open a web browser and navigate to `http://<VM_Public_IP>:3000`.
    - You should see your application running.

### Troubleshooting App Deployment

| Issue | Possible Cause | Solution |
|-------|---------------|----------|
| Git clone fails | Repository URL incorrect | Verify the URL is correct |
| npm install fails | Node.js version incompatibility | Check if your app requires a specific Node.js version |
| App won't start | Port 3000 already in use | Check with `sudo netstat -tuln \| grep 3000` and stop the conflicting service |
| Cannot access app in browser | NSG not allowing port 3000 | Verify port 3000 is open in your NSG |
| "Cannot find module" errors | Missing dependencies | Check package.json and run npm install again |

## 🔄 Setting Up a Reverse Proxy with NGINX

A reverse proxy like NGINX can manage incoming traffic, improve security, and enhance performance by directing requests to the appropriate backend services.

### What This Means for Beginners

We're setting up NGINX to act as a "front desk" for our application. When visitors come to our website on the standard web port (80), NGINX will forward their requests to our Node.js application running on port 3000. This provides:

- Better security (our application isn't directly exposed to the internet)
- The ability to use standard web ports (so users don't need to type `:3000` in the URL)
- The potential to serve multiple applications from the same server

```
Before:
User → http://your-vm-ip:3000 → Node.js App

After:
User → http://your-vm-ip → NGINX → Node.js App
       (Port 80)           (Reverse Proxy)  (Port 3000)
```

### Step-by-Step Instructions

1. **Backup the Existing NGINX Configuration:**
    
    ```bash
    sudo cp /etc/nginx/sites-available/default /etc/nginx/sites-available/default.backup
    ```
    
    - **Explanation:** Creates a backup of the default NGINX configuration file in case we need to revert changes.
    - **Expected Output:** No output if successful.

2. **Edit the NGINX Configuration File:**
    
    ```bash
    sudo nano /etc/nginx/sites-available/default
    ```
    
    - **Explanation:** Opens the NGINX configuration file for editing using the nano text editor.
    - **Expected Output:** The configuration file opens in the editor.

3. **Modify the `location` Block:**
    
    - **Original Configuration:**
        
        ```nginx
        location / {
            try_files $uri $uri/ =404;
        }
        ```
        
    - **Updated Configuration:**
        
        ```nginx
        location / {
            proxy_pass http://127.0.0.1:3000;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection 'upgrade';
            proxy_set_header Host $host;
            proxy_cache_bypass $http_upgrade;
        }
        ```
        
        - **Line-by-Line Explanation:**
            - `proxy_pass http://127.0.0.1:3000;`: Forwards incoming requests to the application running on port 3000.
              - *What this means:* This tells NGINX to send all web requests to your Node.js application.
            - `proxy_http_version 1.1;`: Uses HTTP/1.1 protocol for proxy connections.
              - *What this means:* This specifies the version of HTTP to use for communication.
            - `proxy_set_header Upgrade $http_upgrade;`: Allows WebSocket connections.
              - *What this means:* This enables real-time features like chat or live updates.
            - `proxy_set_header Connection 'upgrade';`: Works with the above line for WebSockets.
              - *What this means:* This works with the previous line to support WebSockets.
            - `proxy_set_header Host $host;`: Passes the original host header to the application.
              - *What this means:* This tells your application what domain name was used to access it.
            - `proxy_cache_bypass $http_upgrade;`: Prevents caching for WebSocket connections.
              - *What this means:* This ensures real-time data isn't cached (stored temporarily).
    
    - **To Save:** Press `CTRL + X`, then `Y`, then `Enter`.

4. **Test the NGINX Configuration:**
    
    ```bash
    sudo nginx -t
    ```
    
    - **Explanation:** Checks the syntax of the NGINX configuration file to ensure there are no errors.
    - **Expected Output:** "syntax is ok" and "test is successful" messages.

5. **Reload NGINX to Apply Changes:**
    
    ```bash
    sudo systemctl reload nginx
    ```
    
    - **Explanation:** Reloads the NGINX service, applying the new configuration without downtime.
    - **Expected Output:** No output if successful.

6. **Verify Reverse Proxy Setup:**
    
    - Open a web browser and navigate to `http://<VM_Public_IP>/`.
    - The application should load without needing to specify port `3000`.

### Troubleshooting NGINX Configuration

| Issue | Possible Cause | Solution |
|-------|---------------|----------|
| "nginx -t" shows errors | Syntax error in configuration | Check the error message and fix the syntax issue |
| Cannot access app via port 80 | NGINX not running | Run `sudo systemctl start nginx` |
| "502 Bad Gateway" error | Node.js app not running | Start your Node.js app with `npm start` |
| "Connection refused" error | Wrong port in proxy_pass | Verify your app is running on port 3000 |
| Original NGINX page shows instead of app | Location block not configured correctly | Double-check the location block in your NGINX config |

## 🔄 Managing the Application with PM2

Running your application with PM2 ensures it remains active, even after system reboots or crashes, and provides easy management of multiple instances.

### What This Means for Beginners

PM2 is like a supervisor for your Node.js application:
- It keeps your application running 24/7
- If your application crashes, PM2 automatically restarts it
- It can start your application when the server boots up
- It provides tools to monitor your application's health and performance

### Step-by-Step Instructions

1. **Install PM2 Globally:**
    
    ```bash
    sudo npm install -g pm2
    pm2 --version
    ```
    
    - **Explanation:**
        - `npm install -g pm2`: Installs PM2 globally, making it accessible from any directory.
        - `pm2 --version`: Checks the installed PM2 version to verify successful installation.
    - **Expected Output:** PM2 version number.

2. **Start the Application with PM2:**
    
    ```bash
    cd ~/tech501-sparta-app
    pm2 start app.js
    ```
    
    - **Explanation:**
        - `cd ~/tech501-sparta-app`: Navigates to your application directory.
        - `pm2 start app.js`: Launches the application using PM2, managing it as a background process.
    - **Expected Output:** A table showing your running application.

3. **Manage the Application:**
    
    - **Check Status:**
        
        ```bash
        pm2 status
        ```
        
        - **Explanation:** Displays the status of all applications managed by PM2.
        - **Expected Output:** A table showing all running applications.
    
    - **Stop the Application:**
        
        ```bash
        pm2 stop app.js
        ```
        
        - **Explanation:** Stops the specified application.
        - **Expected Output:** Confirmation that the app was stopped.
    
    - **Restart the Application:**
        
        ```bash
        pm2 restart app.js
        ```
        
        - **Explanation:** Restarts the specified application.
        - **Expected Output:** Confirmation that the app was restarted.
    
    - **View Logs:**
        
        ```bash
        pm2 logs app.js
        ```
        
        - **Explanation:** Displays real-time logs for the specified application.
        - **Expected Output:** Application logs as they occur.

4. **Ensure PM2 Restarts on System Reboot:**
    
    ```bash
    pm2 startup systemd
    ```
    
    - **Explanation:** Generates and configures a startup script to launch PM2 and managed applications on boot.
    - **Expected Output:** A command that you need to copy and run.
    
    - Copy and run the generated command, then save the current process list:
    
    ```bash
    pm2 save
    ```
    
    - **Explanation:** Saves the current process list, ensuring PM2 restores them after a reboot.
    - **Expected Output:** Confirmation that the process list was saved.

### Troubleshooting PM2

| Issue | Possible Cause | Solution |
|-------|---------------|----------|
| "Command not found" error | PM2 not installed correctly | Try reinstalling with `sudo npm install -g pm2` |
| App crashes immediately | Application error | Check logs with `pm2 logs` to identify the issue |
| App doesn't restart after reboot | Startup script not configured correctly | Run `pm2 unstartup systemd` and then `pm2 startup systemd` again |
| Cannot see logs | Log file permissions | Try running `pm2 logs` with sudo |
| High memory usage | Memory leak in application | Restart the application and monitor with `pm2 monit` |

## 🔄 Creating the Second VM

The second VM will serve as an additional instance for your application, enhancing scalability and reliability.

### What This Means for Beginners

We're creating a second server to run another copy of our application. This provides:
- Redundancy (if one server fails, the other keeps running)
- Increased capacity to handle more users
- The ability to update one server while the other continues serving users

### Step-by-Step Instructions

1. **Create a New Virtual Machine:**
    - Follow the same steps as creating the first VM with these modifications:
        
    - **Configuration Details:**
        
        - **Virtual Machine Name:** `tech501-haashim-second-deploy-app-vm`
        - **Networking:**
            - **Subnet:** Ensure it's in the same virtual network as the first VM.
            - **Public IP:** Assign a new public IP address.
            - **NSG Rules:** Allow SSH (port 22), HTTP (port 80), and custom port **3000** for application traffic.
    
    - **Review and Create:**
        
        - After configuring, click **"Create"** to deploy the second VM.

2. **Repeat Software Installation and Configuration:**
    - Follow the same steps as for the first VM:
        1. Install necessary software (NGINX, Node.js, Git, PM2)
        2. Clone the application repository
        3. Configure NGINX as a reverse proxy
        4. Set up PM2 to manage the application

### Troubleshooting Second VM Setup

| Issue | Possible Cause | Solution |
|-------|---------------|----------|
| Cannot connect VMs | Different virtual networks | Ensure both VMs are in the same virtual network |
| Second VM can't access internet | NSG rules too restrictive | Verify outbound internet access is allowed |
| Application behaves differently on second VM | Environment variables not set | Ensure all necessary environment variables are configured |

## 🔒 Setting Up Network Security Groups (NSGs)

NSGs control inbound and outbound traffic to your VMs. Proper configuration ensures security and accessibility.

### What This Means for Beginners

Network Security Groups are like firewalls for your VMs. They control what types of network traffic can reach your servers. Think of them as security guards who check IDs before allowing visitors into a building.

### Step-by-Step Instructions

1. **Create a New NSG:**
    
    - In the Azure Portal, search for "Network security groups"
    - Click "Add" to create a new NSG
    - Name: `tech501-haashim-sparta-app-allow-HTTP-SSH-3000`
    - Resource group: Use the same resource group as your VMs
    - Click "Review + create" and then "Create"

2. **Add Inbound Security Rules:**
    
    - Navigate to your newly created NSG
    - Go to "Inbound security rules" under "Settings"
    - Click "Add" to add each of the following rules:
    
    - **Allow SSH:**
        - **Priority:** 1000
        - **Name:** AllowSSH
        - **Port:** 22
        - **Protocol:** TCP
        - **Action:** Allow
        - **Description:** Allows SSH access.
    
    - **Allow HTTP:**
        - **Priority:** 1100
        - **Name:** AllowHTTP
        - **Port:** 80
        - **Protocol:** TCP
        - **Action:** Allow
        - **Description:** Allows HTTP traffic.
    
    - **Allow Custom Port 3000:**
        - **Priority:** 1200
        - **Name:** AllowNodeJS
        - **Port:** 3000
        - **Protocol:** TCP
        - **Action:** Allow
        - **Description:** Allows application traffic on port 3000.

3. **Associate NSG with VM Network Interface:**
    
    - Navigate to your VM in the Azure Portal
    - Go to "Networking" under "Settings"
    - Click on the network interface
    - Under "Settings", click "Network security group"
    - Select "Edit" and choose your NSG from the dropdown
    - Click "Save"
    - Repeat for both VMs

### Troubleshooting NSG Configuration

| Issue | Possible Cause | Solution |
|-------|---------------|----------|
| Cannot connect to VM after NSG change | Rule blocking SSH traffic | Add or fix the SSH rule (port 22) |
| Web application not accessible | HTTP rule missing or incorrect | Verify port 80 and 3000 rules are correctly configured |
| Rules not taking effect | NSG not associated with network interface | Check NSG association with the VM's network interface |
| Some services work, others don't | Rule priority order incorrect | Check rule priorities and ensure they're in the correct order |

## 🎯 Learning Outcomes

By completing this section, you've learned how to:

- Create and configure Azure VMs for hosting web applications
- Install and configure essential software (NGINX, Node.js, Git, PM2)
- Deploy application code using Git
- Set up a reverse proxy with NGINX
- Manage application processes with PM2
- Configure network security for your VMs

## 🔍 Next Steps

Now that you have your application VMs set up, the next step is to [set up the database VM](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Deploying-The-Database-VM#setting-up-the-database-vm) to store your application data.
