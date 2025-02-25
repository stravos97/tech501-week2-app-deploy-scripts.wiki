# 🔌 Connecting Application and Database Layers

This guide walks you through connecting your application VMs to your database VM, establishing the communication channel that allows your application to store and retrieve data.

## 🏗️ Architecture Overview

Here's what we'll accomplish in this section:

```
┌─────────────────┐                          ┌─────────────────┐
│                 │                          │                 │
│  Application VM │                          │   Database VM   │
│                 │                          │                 │
│  Node.js + NGINX│◄────── DB_HOST ─────────▶│    MongoDB      │
│                 │  Environment Variable    │                 │
│  Public Subnet  │                          │  Private Subnet │
│                 │                          │                 │
└─────────────────┘                          └─────────────────┘
        ▲                                            
        │                                            
        │ HTTP                                       
        │                                            
        ▼                                            
┌─────────────────┐                                  
│                 │                                  
│     Users       │                                  
│                 │                                  
└─────────────────┘                                  
```

## 📋 What You'll Learn

- Configuring environment variables for database connections
- Making environment variables persist across sessions and reboots
- Testing database connectivity
- Seeding a database with initial data
- Troubleshooting common connection issues

## 🔄 Connecting the Application VM to the Database VM

Establishing a secure and reliable connection between your application and database ensures data integrity and performance.

### What This Means for Beginners

We're setting up the communication channel between your application and database. Think of this like giving your application the address and keys to access the data vault (database). This connection:

- Tells your application where to find the database
- Provides the necessary credentials to access it
- Ensures the connection persists even if the server restarts

### Step-by-Step Instructions

1. **Obtain the Private IP of the Database VM:**
    
    - In the Azure Portal, navigate to the **Database VM**.
    - Click on **Networking** under the Settings section.
    - Locate and note the **Private IP address** (it will look something like `10.0.3.4`).
    
    > **Explanation:** The private IP address is an internal address that can only be accessed within your Azure virtual network. It's more secure than using a public IP for database connections.
    
    > **For Beginners:** This is like getting the internal extension number for a department in a company, rather than their public phone number. It's only accessible from within the company network.

2. **Set Connection String as Environment Variable on App VM:**
    
    - SSH into your application VM:
        
        ```bash
        ssh adminuser@<App_VM_Public_IP>
        ```
        
        > **Expected Output:** You'll be connected to your application VM's command line.
    
    - Navigate to your application directory:
        
        ```bash
        cd tech501-sparta-app
        ```
        
        > **Expected Output:** Your current directory will change to the application directory.
    
    - Export the database host environment variable:
        
        ```bash
        export DB_HOST="mongodb://<DB_VM_Private_IP>:27017/yourdatabase"
        ```
        
        > **Explanation:** 
        > - `export` makes the variable available to the current shell session
        > - `DB_HOST` is the environment variable name that your application looks for
        > - The value contains:
        >   - `mongodb://` - The protocol for MongoDB connections
        >   - `<DB_VM_Private_IP>` - Replace with your actual database VM's private IP
        >   - `:27017` - The default port for MongoDB
        >   - `/yourdatabase` - The name of your database
        
        > **For Beginners:** This is like programming your GPS with the exact address of the database so your application knows where to find it.
    
    - Verify the environment variable was set correctly:
        
        ```bash
        echo $DB_HOST
        ```
        
        > **Expected Output:** The MongoDB connection string you just set.

3. **Persist the Environment Variable:**
    
    - To ensure the variable persists across sessions and server reboots, add it to the `.bashrc` file:
        
        ```bash
        echo 'export DB_HOST="mongodb://<DB_VM_Private_IP>:27017/yourdatabase"' >> ~/.bashrc
        ```
        
        > **Explanation:** This appends the export command to your `.bashrc` file, which is executed every time you start a new shell session.
        
        > **For Beginners:** This is like adding a permanent entry to your address book, so you don't have to remember the address each time.
    
    - Apply the changes to your current session:
        
        ```bash
        source ~/.bashrc
        ```
        
        > **Explanation:** This reloads the `.bashrc` file, applying any changes immediately to your current session.
        
        > **Expected Output:** No output if successful.

4. **Install Dependencies and Start the Application:**
    
    - Ensure all dependencies are installed:
        
        ```bash
        npm install
        ```
        
        > **Explanation:** This installs all the Node.js packages required by your application, including the MongoDB driver.
        
        > **Expected Output:** Progress information as packages are installed.
    
    - Start the application with PM2 (if you've set it up):
        
        ```bash
        pm2 start app.js
        ```
        
        > **Explanation:** This starts your application using PM2, which will keep it running and restart it if it crashes.
        
        > **Expected Output:** Information about the running process.
    
    - Alternatively, start it directly with Node.js:
        
        ```bash
        npm start
        ```
        
        > **Explanation:** This runs the start script defined in your package.json file.
        
        > **Expected Output:** Messages indicating the server has started.

5. **Seed the Database (If Necessary):**
    
    - If the database is empty and your application includes a seed script, run it:
        
        ```bash
        node seeds/seed.js
        ```
        
        > **Explanation:** This runs a script that populates the database with initial data, like sample users or products.
        
        > **For Beginners:** This is like stocking a new store with initial inventory before opening day.
        
        > **Expected Output:** Messages indicating data was successfully added to the database.

6. **Verify Connection:**
    
    - Open a web browser and navigate to:
        
        ```
        http://<App_VM_Public_IP>:3000/posts
        ```
        
        > **Explanation:** This accesses a route in your application that requires database access.
        
        > **Expected Output:** You should see data from the database displayed on the page, or a message indicating successful connection.
    
    - Alternatively, check the application logs:
        
        ```bash
        pm2 logs
        ```
        
        > **Expected Output:** Look for messages indicating successful database connection.

### Configuring the Connection for All Application VMs

If you have multiple application VMs (like in a scale set), you'll need to configure the database connection on each one:

1. **For Manual VM Setup:**
    - Repeat steps 2-5 above for each application VM.

2. **For VM Scale Sets:**
    - Include the environment variable in your custom data script:
        
        ```bash
        #!/bin/bash
        cd /home/adminuser/tech501-sparta-app
        export DB_HOST="mongodb://<DB_VM_Private_IP>:27017/yourdatabase"
        echo 'export DB_HOST="mongodb://<DB_VM_Private_IP>:27017/yourdatabase"' >> ~/.bashrc
        pm2 start app.js
        ```

## 🔧 Troubleshooting Connection Issues

| Issue | Possible Cause | Solution |
|-------|---------------|----------|
| "Connection refused" error | MongoDB not running | Verify MongoDB is running with `sudo systemctl status mongodb` on the database VM |
| "Connection refused" error | Network connectivity issue | Check NSG rules to ensure port 27017 is open between subnets |
| "Authentication failed" error | Incorrect credentials | If using authentication, verify username and password in connection string |
| "Cannot find module 'mongodb'" error | Missing dependency | Run `npm install mongodb` in your application directory |
| Database connection works but data doesn't appear | Database not seeded | Run the seed script to populate the database |
| Connection works in SSH session but not after reboot | Environment variable not persisting | Verify the export command is in `.bashrc` and PM2 is set to start on boot |

### Advanced Troubleshooting

1. **Test Network Connectivity:**
    
    ```bash
    # From the application VM, test connection to MongoDB port
    nc -zv <DB_VM_Private_IP> 27017
    ```
    
    > **Expected Output:** Connection successful message.

2. **Check MongoDB Logs:**
    
    ```bash
    # On the database VM
    sudo tail -f /var/log/mongodb/mongodb.log
    ```
    
    > **Expected Output:** Look for connection attempts and any error messages.

3. **Verify MongoDB Binding:**
    
    ```bash
    # On the database VM
    sudo netstat -plntu | grep mongo
    ```
    
    > **Expected Output:** MongoDB should be listening on 0.0.0.0:27017 (all interfaces).

## 🔒 Security Considerations

While our setup works for development and testing, for production environments you should consider:

1. **Using Authentication:**
    - Update your connection string to include credentials:
        
        ```
        mongodb://username:password@<DB_VM_Private_IP>:27017/yourdatabase
        ```

2. **Restricting IP Access:**
    - Configure MongoDB to only accept connections from your application subnet.
    - Ensure NSG rules only allow traffic from your application subnet to the database.

3. **Using SSL/TLS:**
    - Configure MongoDB with SSL/TLS certificates.
    - Update your connection string to use SSL:
        
        ```
        mongodb://username:password@<DB_VM_Private_IP>:27017/yourdatabase?ssl=true
        ```

4. **Storing Secrets Securely:**
    - Consider using Azure Key Vault to store database credentials.
    - Use a service like Azure App Configuration to manage environment variables.

## 🎯 Learning Outcomes

By completing this section, you've learned how to:

- Configure environment variables for database connections
- Make environment variables persist across sessions
- Test database connectivity
- Seed a database with initial data
- Troubleshoot common connection issues

## 🔍 Next Steps

Now that your application and database are connected, you can:

1. [Implement auto-scaling](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Auto-Scaling-The-VMs#creating-a-virtual-machine-scale-set) for your application tier
2. [Automate deployment](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Automating-Setup-And-Deployment#automating-deployment-with-user-data-scripts) with user data scripts
3. [Create VM images](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Backup-The-VMs#creating-and-using-vm-images) for faster deployment
