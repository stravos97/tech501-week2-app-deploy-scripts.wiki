## Connecting the Application VM to the Database VM

Establishing a secure and reliable connection between your application and database ensures data integrity and performance.

1. **Obtain the Private IP of the Database VM:**
    
    - In the Azure Portal, navigate to the **Database VM**.
    - Locate the **Private IP address** under the **Networking** section.
2. **Set Connection String as Environment Variable on App VM:**
    
    - SSH into your **second app VM**:
        
        
        `ssh adminuser@<Second_VM_Public_IP>`
        
    - Navigate to your application directory:
        
        
        `cd tech501-sparta-app`
        
    - Export the database host environment variable:
        
        
        `export DB_HOST="mongodb://<DB_VM_Private_IP>:27017/yourdatabase"`
        
        - **Explanation:** Sets the `DB_HOST` environment variable to the MongoDB connection string, pointing to the Database VM's private IP.
3. **Persist the Environment Variable:**
    
    - To ensure the variable persists across sessions, add it to the `.bashrc` or `.profile` file:
        
        
        `echo 'export DB_HOST="mongodb://<DB_VM_Private_IP>:27017/yourdatabase"' >> ~/.bashrc source ~/.bashrc`
        
4. **Install Dependencies and Start the Application:**
    
    - Ensure all dependencies are installed:
        
        
        `npm install`
        
    - Start the application:
        
        
        `npm start`
        
5. **Seed the Database (If Necessary):**
    
    - If the database is empty, seed it with initial data:
        
        
        `node seeds/seed.js`
        
        - **Explanation:** Runs a script to populate the database with dummy records.
6. **Verify Connection:**
    
    - Open a web browser and navigate to `http://<Second_VM_Public_IP>:3000/posts`.
    - You should see a message indicating that the database is seeded and connected.
