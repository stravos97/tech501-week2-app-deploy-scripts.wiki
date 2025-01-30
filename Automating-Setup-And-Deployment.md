## Automating Deployment with User Data Scripts

Automation scripts streamline the deployment process, reducing manual intervention and potential errors.

### Purpose

User Data scripts execute commands automatically during the VM provisioning process. They can set environment variables, start services, and perform other setup tasks without manual SSH access.

### Creating the `sparta-app-first-deploy.sh` Script

1. **Script Content:**
    
    
    `#!/bin/bash # Navigate to the app directory cd /home/adminuser/tech501-sparta-app  # Export environment variable with the DB VM's private IP export DB_HOST="mongodb://10.x.x.x:27017/yourdatabase"  # Start the app using PM2 pm2 start app.js`
    
    - **Explanation:**
        - `#!/bin/bash`: Specifies the script should run in the Bash shell.
        - `cd /home/adminuser/tech501-sparta-app`: Navigates to the application directory.
        - `export DB_HOST=...`: Sets the `DB_HOST` environment variable to the MongoDB connection string.
        - `pm2 start app.js`: Launches the application using PM2.
2. **Implementing the Script During VM Creation:**
    
    - **Steps:**
        - When creating a new VM from an image, navigate to the **Advanced** tab.
        - Enable the **User Data** option.
        - Paste the contents of `sparta-app-first-deploy.sh` into the **User Data** field.
    - **Explanation:** The script runs automatically when the VM is provisioned, setting up the necessary environment and starting the application without manual intervention.

### Benefits of Automation Scripts

- **Efficiency:** Reduces the need for manual setup steps.
- **Consistency:** Ensures all deployments follow the same configuration.
- **Scalability:** Easily deploy multiple instances with identical setups.
