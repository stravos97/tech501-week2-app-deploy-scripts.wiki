# 🤖 Automating Deployment with User Data Scripts

This guide explains how to automate your application deployment using user data scripts in Azure. These scripts run automatically when a VM is created, eliminating the need for manual configuration and ensuring consistent deployments.

## 🏗️ Automation Workflow

Here's how the automation process works:

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│                 │     │                 │     │                 │
│   Create VM     │────▶│  VM Provisions  │────▶│ User Data Script│
│                 │     │                 │     │     Executes    │
└─────────────────┘     └─────────────────┘     └────────┬────────┘
                                                         │
                                                         ▼
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│                 │     │                 │     │                 │
│ Application     │◄────│ Environment     │◄────│ Software        │
│ Starts          │     │ Configured      │     │ Installed       │
│                 │     │                 │     │                 │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

## 📋 What You'll Learn

- Understanding user data scripts and their benefits
- Creating effective automation scripts
- Implementing scripts during VM creation
- Troubleshooting common automation issues
- Best practices for deployment automation

## 🧠 Understanding User Data Scripts

### What This Means for Beginners

User data scripts are like instruction manuals that tell a new VM exactly what to do when it's first created. Think of it as hiring a robot assistant who:

- Sets up your workspace exactly the way you need it
- Installs all the necessary tools
- Configures all the settings
- Starts your application
- Does all of this automatically without you having to tell it what to do each time

### Purpose & Benefits

#### Purpose

- **Automatic Setup:** Executes commands during VM provisioning.
  - *Real-world analogy:* Like having a new employee follow a detailed onboarding checklist without supervision.
  
- **Environment Configuration:** Sets environment variables, installs software, and starts services.
  - *Real-world analogy:* Like having your computer automatically configure all your preferences and install your favorite apps when you first turn it on.
  
- **Hands-Off Deployment:** Eliminates the need for manual SSH access to complete initial setup tasks.
  - *Real-world analogy:* Like having a car that automatically adjusts the seat, mirrors, and temperature to your preferences as soon as you get in.

#### Benefits

- **Efficiency:** Reduces manual setup and configuration time.
  - *What this means:* What might take you 30 minutes to set up manually can happen automatically in minutes.
  
- **Consistency:** Ensures every deployment follows the same steps.
  - *What this means:* Every server is set up exactly the same way, eliminating "it works on my machine" problems.
  
- **Scalability:** Easily replicate the configuration across multiple VMs.
  - *What this means:* Whether you're setting up 1 server or 100, they'll all be configured identically with minimal effort.
  
- **Reproducibility:** Makes it easy to recreate environments from scratch.
  - *What this means:* If something goes wrong, you can easily tear down and rebuild your infrastructure.
  
- **Documentation as Code:** The script itself serves as documentation of your setup process.
  - *What this means:* New team members can understand how the system is set up by reading the script.

## 🛠️ Creating Effective Automation Scripts

### Creating the sparta-app-first-deploy.sh Script

Let's create a script that will automatically set up our Node.js application when a new VM is provisioned.

#### Script Content

```bash
#!/bin/bash

# Update system packages
sudo apt-get update -y
sudo apt-get upgrade -y

# Install required software
sudo apt-get install -y nginx nodejs npm git
sudo npm install -g pm2

# Clone the application repository
git clone https://github.com/Haashimc123/tech501-sparta-app.git /home/adminuser/tech501-sparta-app
cd /home/adminuser/tech501-sparta-app

# Install application dependencies
npm install

# Configure NGINX as a reverse proxy
sudo bash -c 'cat > /etc/nginx/sites-available/default << EOF
server {
    listen 80;
    server_name _;
    
    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade \$http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host \$host;
        proxy_cache_bypass \$http_upgrade;
    }
}
EOF'

# Test and reload NGINX configuration
sudo nginx -t
sudo systemctl reload nginx

# Set environment variables
export DB_HOST="mongodb://10.0.3.4:27017/yourdatabase"
echo 'export DB_HOST="mongodb://10.0.3.4:27017/yourdatabase"' >> /home/adminuser/.bashrc

# Start the application with PM2
pm2 start app.js

# Configure PM2 to start on boot
pm2 startup systemd
sudo env PATH=$PATH:/usr/bin pm2 startup systemd -u adminuser --hp /home/adminuser
pm2 save
```

#### Line-by-Line Explanation

Let's break down what each section of the script does:

1. **Script Header:**
   ```bash
   #!/bin/bash
   ```
   - **Explanation:** This is called a "shebang" line. It tells the system to use the Bash shell to execute this script.
   - **For Beginners:** This is like specifying which language the script is written in so the computer knows how to interpret it.

2. **Update System Packages:**
   ```bash
   sudo apt-get update -y
   sudo apt-get upgrade -y
   ```
   - **Explanation:** Updates the package lists and upgrades installed packages to their latest versions.
   - **For Beginners:** This is like making sure your computer has the latest updates before installing new software.

3. **Install Required Software:**
   ```bash
   sudo apt-get install -y nginx nodejs npm git
   sudo npm install -g pm2
   ```
   - **Explanation:** Installs NGINX (web server), Node.js (JavaScript runtime), npm (package manager), Git (version control), and PM2 (process manager).
   - **For Beginners:** This is like installing all the tools you need to run your application.

4. **Clone the Application Repository:**
   ```bash
   git clone https://github.com/Haashimc123/tech501-sparta-app.git /home/adminuser/tech501-sparta-app
   cd /home/adminuser/tech501-sparta-app
   ```
   - **Explanation:** Downloads your application code from GitHub and navigates to the application directory.
   - **For Beginners:** This is like downloading the blueprint and materials for your application.

5. **Install Application Dependencies:**
   ```bash
   npm install
   ```
   - **Explanation:** Installs all the Node.js packages required by your application.
   - **For Beginners:** This is like gathering all the components needed to assemble your application.

6. **Configure NGINX as a Reverse Proxy:**
   ```bash
   sudo bash -c 'cat > /etc/nginx/sites-available/default << EOF
   server {
       listen 80;
       server_name _;
       
       location / {
           proxy_pass http://127.0.0.1:3000;
           proxy_http_version 1.1;
           proxy_set_header Upgrade \$http_upgrade;
           proxy_set_header Connection "upgrade";
           proxy_set_header Host \$host;
           proxy_cache_bypass \$http_upgrade;
       }
   }
   EOF'
   ```
   - **Explanation:** Creates an NGINX configuration file that forwards web traffic to your Node.js application.
   - **For Beginners:** This is like setting up a receptionist to direct visitors to the right department.

7. **Test and Reload NGINX Configuration:**
   ```bash
   sudo nginx -t
   sudo systemctl reload nginx
   ```
   - **Explanation:** Checks the NGINX configuration for errors and applies the changes.
   - **For Beginners:** This is like proofreading your work and then putting it into action.

8. **Set Environment Variables:**
   ```bash
   export DB_HOST="mongodb://10.0.3.4:27017/yourdatabase"
   echo 'export DB_HOST="mongodb://10.0.3.4:27017/yourdatabase"' >> /home/adminuser/.bashrc
   ```
   - **Explanation:** Sets up the database connection information and makes it persistent across reboots.
   - **For Beginners:** This is like programming your GPS with the address of your database.

9. **Start the Application with PM2:**
   ```bash
   pm2 start app.js
   ```
   - **Explanation:** Launches your application using PM2, which keeps it running and restarts it if it crashes.
   - **For Beginners:** This is like hiring a supervisor to make sure your application is always running.

10. **Configure PM2 to Start on Boot:**
    ```bash
    pm2 startup systemd
    sudo env PATH=$PATH:/usr/bin pm2 startup systemd -u adminuser --hp /home/adminuser
    pm2 save
    ```
    - **Explanation:** Ensures that PM2 and your application start automatically if the VM is rebooted.
    - **For Beginners:** This is like setting an alarm clock to make sure everything starts up on time, even after a power outage.

### Customizing the Script for Your Environment

Before using this script, you'll need to customize it for your specific environment:

1. **Update the Repository URL:**
   - Replace `https://github.com/Haashimc123/tech501-sparta-app.git` with your actual repository URL.

2. **Update the Database Connection String:**
   - Replace `mongodb://10.0.3.4:27017/yourdatabase` with your actual database VM's private IP and database name.

3. **Adjust Application-Specific Settings:**
   - If your application uses a different main file than `app.js`, update the PM2 start command.
   - If your application runs on a port other than 3000, update the NGINX configuration.

## 🚀 Implementing the Script During VM Creation

### What This Means for Beginners

This is where the magic happens! Instead of manually setting up each VM after it's created, you provide the script during VM creation, and Azure will run it automatically as the VM is being set up.

### Step-by-Step Instructions

1. **Prepare Your Script:**
   - Create the script in a text editor on your local machine.
   - Customize it for your environment as described above.

2. **During VM Creation:**
   - In the Azure Portal, start the process of creating a new VM.
   - Fill in the basic details (name, region, image, size, etc.).
   - Continue through the wizard until you reach the **Advanced** tab.
   - Locate the **User Data** option (you may need to expand "Advanced details" or a similar section).

3. **Paste the Script:**
   - Copy and paste the entire contents of your script into the User Data field.
   - Note: There's usually a size limit (typically around 64KB), but our script is well within this limit.

4. **Complete VM Creation:**
   - Continue through the wizard and create the VM.
   - The script will run automatically during the VM's first boot.

5. **Verify Deployment:**
   - Once the VM is created and running, you can access your application at `http://<VM_Public_IP>/`.
   - You should see your application running without having to manually SSH into the VM and set it up.

### Using User Data with VM Scale Sets

User data scripts are especially powerful when used with VM Scale Sets:

1. **During Scale Set Creation:**
   - In the **Advanced** tab, paste your script into the **User Data** field.

2. **Benefits for Scale Sets:**
   - Every new instance created by the scale set will automatically run the script.
   - When the scale set scales out (adds more instances), each new instance is automatically configured.
   - Ensures consistent configuration across all instances.

## 🔧 Troubleshooting Automation Issues

### Common Issues and Solutions

| Issue | Possible Cause | Solution |
|-------|---------------|----------|
| Script doesn't run | User data not properly configured | Verify the script was correctly entered in the User Data field |
| Script runs but fails | Syntax errors in the script | Check the script for typos or missing characters |
| Software installation fails | Network connectivity issues | Ensure the VM has internet access |
| Git clone fails | Repository URL incorrect or private | Verify the URL and add SSH keys if needed |
| Environment variables not set | Script error in the export commands | Check the syntax of the export commands |
| Application doesn't start | Missing dependencies or configuration | Verify all prerequisites are installed and configured |
| NGINX configuration fails | Syntax error in the NGINX config | Test the NGINX configuration separately |

### Debugging User Data Scripts

To debug issues with your user data script:

1. **Check the Cloud-Init Logs:**
   ```bash
   sudo cat /var/log/cloud-init-output.log
   ```
   This shows the output of your script during execution.

2. **Check if the Script Ran:**
   ```bash
   sudo cat /var/lib/cloud/instance/user-data.txt
   ```
   This shows the script that was provided as user data.

3. **Manually Run the Script:**
   If the script didn't run or failed, you can try running it manually to see where it fails:
   ```bash
   sudo bash /var/lib/cloud/instance/user-data.txt
   ```

## 🌟 Best Practices for Deployment Automation

1. **Keep Scripts Idempotent:**
   - Scripts should be safe to run multiple times without causing issues.
   - Use conditionals to check if actions have already been performed.

2. **Include Error Handling:**
   - Add error checking to detect and handle failures.
   - Use `set -e` to make the script exit on any error.

3. **Log Important Information:**
   - Add echo statements to log progress and important information.
   - This helps with debugging if something goes wrong.

4. **Secure Sensitive Information:**
   - Don't hardcode passwords or sensitive information in the script.
   - Use Azure Key Vault or environment variables set through the Azure Portal.

5. **Test Scripts Thoroughly:**
   - Test your scripts in a non-production environment first.
   - Verify that all components are correctly installed and configured.

6. **Version Control Your Scripts:**
   - Keep your scripts in a version control system like Git.
   - This allows you to track changes and roll back if needed.

7. **Break Down Complex Scripts:**
   - For very complex setups, consider breaking the script into smaller, focused scripts.
   - Use a main script to call the others in sequence.

## 🎯 Learning Outcomes

By completing this section, you've learned how to:

- Create comprehensive automation scripts for VM deployment
- Implement scripts during VM creation using user data
- Troubleshoot common automation issues
- Apply best practices for deployment automation

## 🔍 Next Steps

Now that you've automated your deployment process, consider:

1. [Creating VM images](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Backup-The-VMs#creating-and-using-vm-images) for even faster deployment
2. Implementing a CI/CD pipeline to automate code deployment
3. Setting up monitoring and alerting for your infrastructure
