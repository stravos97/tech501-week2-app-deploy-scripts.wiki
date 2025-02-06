# Automating Deployment with User Data Scripts

Automation scripts streamline the deployment process by reducing manual intervention and potential errors. They run commands automatically during VM provisioning—setting environment variables, starting services, and performing other setup tasks without manual SSH access.

---

## 1. User Data Scripts: Purpose & Benefits

### **Purpose**

- **Automatic Setup:** Executes commands during VM provisioning.
- **Environment Configuration:** Sets environment variables, installs software, and starts services.
- **Hands-Off Deployment:** Eliminates the need for manual SSH access to complete initial setup tasks.

### **Benefits**

- **Efficiency:** Reduces manual setup and configuration time.
- **Consistency:** Ensures every deployment follows the same steps.
- **Scalability:** Easily replicate the configuration across multiple VMs.

---

## 2. Creating the sparta-app-first-deploy.sh Script

### **Script Content**

bash

Copy

```bash
`#!/bin/bash 
# Navigate to the app directory 
cd /home/adminuser/tech501-sparta-app  
# Export environment variable with the DB VMs private IP export DB_HOST="mongodb://10.x.x.x:27017/yourdatabase"  
# Start the app using PM2 pm2 start app.js`
```

### **Explanation**

- **`#!/bin/bash`:**  
    Instructs the system to execute the script using the Bash shell.
- **`cd /home/adminuser/tech501-sparta-app`:**  
    Changes to the application directory.
- **`export DB_HOST=...`:**  
    Sets the `DB_HOST` environment variable to point to your MongoDB instance.
- **`pm2 start app.js`:**  
    Launches the application using PM2, a process manager for Node.js.

### **Implementing the Script During VM Creation**

1. **During VM Creation:**  
    In the **Advanced** tab, locate the **User Data** option.
2. **Paste the Script:**  
    Copy and paste the contents of `sparta-app-first-deploy.sh` into the User Data field.
3. **Outcome:**  
    The script runs automatically during provisioning, configuring the environment and starting your application without any manual intervention.