![](images/IMG-081248.png)


![](images/IMG-081247-1.png)

## Deploying the Application

### Creating the First VM for the Application

This VM will host your application. We'll set it up with Ubuntu Server and necessary configurations. We will then create an image of this VM and recreate it as second deployment vm

1. **Log in to Azure Portal:**
    
    - Navigate to [Azure Portal](https://portal.azure.com/) and sign in with your credentials.
2. **Create a New Virtual Machine:**
    
    - **Steps:**
        - Click on **"Create a resource"** in the upper left corner.
        - Select **"Virtual Machine"**.
    - **Configuration Details:**
        - **Basics Tab:**
            - **Resource Group:** Create a new resource group or use an existing one. A resource group is a container that holds related resources for an Azure solution.
            - **Virtual Machine Name:** `tech501-haashim-first-deploy-app-vm`
            - **Region:** Select a region closest to your users for better performance.
            - **Image:** Choose **Ubuntu Server 22.04 LTS (x64, Gen2)**. Ubuntu is a popular Linux distribution known for its stability and security.
            - **Size:** Select **Standard B1s** for cost-effectiveness, suitable for small applications.
            - **Authentication Type:** Select **SSH public key** for secure access.
            - **Username:** `adminuser`
            - **SSH Public Key:** Paste your generated SSH public key.
        - **Disks Tab:**
            - **OS Disk Type:** **Standard SSD** offers a balance between performance and cost.
        - **Networking Tab:**
            - **Virtual Network:** Use an existing virtual network or create a new one.
            - **Subnet:** Select your public subnet to allow internet access.
            - **Public IP:** Ensure a public IP is assigned for external access.
            - **NIC Network Security Group:** Create a new NSG or use an existing one.
                - **Inbound Port Rules:** Allow SSH (port 22) and HTTP (port 80).
        - **Management, Advanced, and Tags Tabs:**
            - Leave default settings unless specific configurations are required.
    - **Review and Create:**
        - Review your configurations.
        - Click **"Create"** to deploy the VM.
3. **Understanding the Configuration:**
    
    - **Ubuntu Server 22.04 LTS:** A long-term support version ensuring stability and security updates.
    - **Standard B1s:** A cost-effective VM size suitable for small workloads.
    - **SSH Authentication:** Securely access your VM without passwords.
    - **NSG Rules:** Define which traffic is allowed to reach your VM.

### Installing Necessary Software on the VM

After creating the VM, you'll need to install essential software like NGINX, Node.js, and Git.

1. **Access the VM via SSH:**
    
    - Open your terminal or command prompt.
    - Connect to your VM using SSH:
        
        
        `ssh adminuser@<VM_Public_IP>`
        
        - **Explanation:** Replace `<VM_Public_IP>` with your VM's public IP address. This command initiates a secure connection to your VM.
2. **Update and Upgrade System Packages:**
    
    - Run the following commands to ensure your system is up-to-date:
        
        
        `sudo apt-get update -y` 
        `sudo apt-get upgrade -y`
        
        - **Explanation:**
            - `sudo`: Executes the command with superuser privileges.
            - `apt-get update`: Fetches the latest package lists from repositories.
            - `apt-get upgrade`: Installs the newest versions of all packages.
            - `-y`: Automatically answers "yes" to prompts.
3. **Install NGINX:**
    
    - NGINX will serve as a web server and reverse proxy.
        
        
        `sudo apt-get install nginx -y` 
        `sudo systemctl status nginx`
        
        - **Explanation:**
            - `apt-get install nginx`: Installs the NGINX web server.
            - `systemctl status nginx`: Checks the status of the NGINX service to ensure it's running.
4. **Install Node.js and NPM:**
    
    - Node.js is a JavaScript runtime, and NPM is its package manager.
        
        
```bash
        sudo apt-get install nodejs
        sudo apt-get install npm
        npm -y 
        node -v 
        npm -v
```
        
        - **Explanation:**
            - `apt-get install nodejs npm`: Installs Node.js and NPM.
            - `node -v`: Displays the installed Node.js version.
            - `npm -v`: Displays the installed NPM version.

---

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


## Deploying the App Using SCP or Git Clone

Deploying your application code to the VM can be done using either **SCP** (Secure Copy Protocol) or **Git Clone**. We'll focus on the Git Clone method for its efficiency and version control benefits.

### Git Clone Method

1. **Upload Code to GitHub:**
    
    - Ensure your application code is committed and pushed to your GitHub repository `tech501-sparta-app`.
2. **Clone Repository on VM:**
    
    - SSH into your second VM:
        
        
        `ssh adminuser@<Second_VM_Public_IP>`
        
    - Navigate to the home directory or your desired project directory:
        
        
        `cd ~`
        
    - Clone the GitHub repository:
        
        
        `git clone https://github.com/Haashimc123/tech501-sparta-app.git`
        
        - **Explanation:** Downloads the repository from GitHub to your VM.
    - Navigate into the cloned repository:
        
        
        `cd tech501-sparta-app`
        
3. **Install NPM Dependencies and Start the App:**
    
    - Install the required Node.js packages:
        
        
        `npm install`
        
        - **Explanation:** Reads the `package.json` file and installs all listed dependencies.
    - Start the application:
        
        
        `npm start`
        
        - **Explanation:** Runs the application, typically starting a server that listens on a specified port (e.g., port 3000).
4. **Verify App Deployment:**
    
    - Obtain the VM's public IP from the Azure Portal.
    - Open a web browser and navigate to `http://<Second_VM_Public_IP>:3000`.
    - You should see your application running.


## Setting Up a Reverse Proxy with NGINX

A reverse proxy like NGINX can manage incoming traffic, improve security, and enhance performance by directing requests to the appropriate backend services.

1. **Backup the Existing NGINX Configuration:**
    
    
    `sudo cp /etc/nginx/sites-available/default /etc/nginx/sites-available/default.backup`
    
    - **Explanation:** Creates a backup of the default NGINX configuration file.
2. **Edit the NGINX Configuration File:**
    
    
    `sudo nano /etc/nginx/sites-available/default`
    
    - **Explanation:** Opens the NGINX configuration file for editing.
3. **Modify the `location` Block:**
    
    - **Original Configuration:**
        
        
        `location / {     try_files $uri $uri/ =404; }`
        
    - **Updated Configuration:**
        
        
```bash
        location / {     
        proxy_pass http://127.0.0.1:3000;     
        proxy_http_version 1.1;    
        proxy_set_header Upgrade $http_upgrade;     
        proxy_set_header Connection 'upgrade';     
        proxy_set_header Host $host;     
        proxy_cache_bypass $http_upgrade; }
```
        
        - **Explanation:**
            - `proxy_pass`: Forwards incoming requests to the application running on port 3000.
            - `proxy_set_header`: Sets necessary headers for proper communication between NGINX and the application.
            - `proxy_http_version`: Specifies the HTTP version to use.
4. **Test the NGINX Configuration:**
    
    
    `sudo nginx -t`
    
    - **Explanation:** Checks the syntax of the NGINX configuration file to ensure there are no errors.
5. **Reload NGINX to Apply Changes:**
    
    
    `sudo systemctl reload nginx`
    
    - **Explanation:** Reloads the NGINX service, applying the new configuration without downtime.
6. **Verify Reverse Proxy Setup:**
    
    - Open a web browser and navigate to `http://<App_VM_Public_IP>/`.
    - The application should load without needing to specify port `3000`.

---

## Managing the Application with PM2

Running your application with PM2 ensures it remains active, even after system reboots or crashes, and provides easy management of multiple instances.

1. **Install PM2 Globally:**
    
    
    `sudo npm install -g pm2 pm2 --version`
    
    - **Explanation:**
        - `npm install -g pm2`: Installs PM2 globally, making it accessible from any directory.
        - `pm2 --version`: Checks the installed PM2 version to verify successful installation.
2. **Start the Application with PM2:**
    
    
    `cd tech501-sparta-app pm2 start app.js`
    
    - **Explanation:**
        - `pm2 start app.js`: Launches the application using PM2, managing it as a background process.
3. **Manage the Application:**
    
    - **Check Status:**
        
        
        `pm2 status`
        
        - **Explanation:** Displays the status of all applications managed by PM2.
    - **Stop the Application:**
        
        
        `pm2 stop app.js`
        
        - **Explanation:** Stops the specified application.
    - **Restart the Application:**
        
        
        `pm2 restart app.js`
        
        - **Explanation:** Restarts the specified application.
    - **View Logs:**
        
        
        `pm2 logs app.js`
        
        - **Explanation:** Displays real-time logs for the specified application.
4. **Ensure PM2 Restarts on System Reboot:**
    
    
    `pm2 startup systemd pm2 save`
    
    - **Explanation:**
        - `pm2 startup systemd`: Generates and configures a startup script to launch PM2 and managed applications on boot.
        - `pm2 save`: Saves the current process list, ensuring PM2 restores them after a reboot.

