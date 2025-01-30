# Tech501 Haashim Deployment Guide

Welcome to the **Tech501 Haashim Deployment Guide** Wiki! This repository contains comprehensive documentation to help you deploy, manage, and scale applications and databases using Azure Virtual Machines (VMs). 

1. [**Prerequisites**](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Prerequisites)
2. [**Understanding Key Concepts**](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Understanding-Key-Concepts)
    - [Azure Virtual Machines](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Understanding-Key-Concepts#azure-virtual-machines)
    - [Git and GitHub](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Understanding-Key-Concepts#git-and-github)
    - [NGINX](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Understanding-Key-Concepts#nginx)
        - [Key Features](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Understanding-Key-Concepts#key-features)
        - [Use Cases](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Understanding-Key-Concepts#use-cases)
    - [MongoDB](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Understanding-Key-Concepts#mongodb)
    - [PM2](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Understanding-Key-Concepts#pm2)
3. [**Initial Setup**](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Initial-Setup)
    - [Creating and Syncing a Git Repository](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Initial-Setup#creating-and-syncing-a-git-repository)
4. [**Deploying the Application**](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Deploying-The-Sparta-Application-VM#deploying-the-application)
    - [Creating the First VM for the Application](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Deploying-The-Sparta-Application-VM#creating-the-first-vm-for-the-application)
    - [Installing Necessary Software on the VM](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Deploying-The-Sparta-Application-VM#installing-necessary-software-on-the-vm)
    - [Deploying the App Using SCP or Git Clone](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Deploying-The-Sparta-Application-VM#deploying-the-app-using-scp-or-git-clone)
        - [Git Clone Method](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Deploying-The-Sparta-Application-VM#git-clone-method)
    - [Setting Up a Reverse Proxy with NGINX](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Deploying-The-Sparta-Application-VM#setting-up-a-reverse-proxy-with-nginx)
    - [Managing the Application with PM2](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Deploying-The-Sparta-Application-VM#managing-the-application-with-pm2)
5. [**Configuring the Second VM**](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Deploying-The-Sparta-Application-VM#configuring-the-second-vm)
    - [Creating the Second VM](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Deploying-The-Sparta-Application-VM#creating-the-second-vm)
    - [Setting Up Network Security Groups (NSGs)](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Deploying-The-Sparta-Application-VM#setting-up-network-security-groups-nsgs)
6. [**Setting Up the Database VM**](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Deploying-The-Database-VM#setting-up-the-database-vm)
    - [Creating the Database VM](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Deploying-The-Database-VM#creating-the-database-vm)
    - [Installing and Configuring MongoDB](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Deploying-The-Database-VM#installing-and-configuring-mongodb)
7. [**Creating a Virtual Machine Scale Set**](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Auto-Scaling-The-VMs#creating-a-virtual-machine-scale-set)
    - [Why Use a Virtual Machine Scale Set?](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Auto-Scaling-The-VMs#why-use-a-virtual-machine-scale-set)
    - [Parameters File Overview](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Auto-Scaling-The-VMs#parameters-file-overview)
    - [Step-by-Step Guide to Creating the VM Scale Set](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Auto-Scaling-The-VMs#step-by-step-guide-to-creating-the-vm-scale-set)
        - [Prerequisites](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Auto-Scaling-The-VMs#prerequisites)
        - [1. Orchestration](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Auto-Scaling-The-VMs#1-orchestration)
        - [2. Create a New Load Balancer](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Auto-Scaling-The-VMs#2-create-a-new-load-balancer)
        - [3. Configure Network Interface Settings for the NIC](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Auto-Scaling-The-VMs#3-configure-network-interface-settings-for-the-nic)
        - [4. Instance Details](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Auto-Scaling-The-VMs#4-instance-details)
        - [5. Scaling Policy](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Auto-Scaling-The-VMs#5-scaling-policy)
        - [6. Health](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Auto-Scaling-The-VMs#6-health)
        - [7. Reimaging VM Scale Set Instances](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Auto-Scaling-The-VMs#7-reimaging-vm-scale-set-instances)
        - [8. SSHing into the Load Balancer](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Auto-Scaling-The-VMs#8-sshing-into-the-load-balancer)
        - [9. Deallocating and Reimaging Unhealthy Instances](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Auto-Scaling-The-VMs#9-deallocating-and-reimaging-unhealthy-instances)
        - [10. How to Delete the VM Scale Set](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Auto-Scaling-The-VMs#10-how-to-delete-the-vm-scale-set)
        - [11. How to Delete the Load Balancer](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Auto-Scaling-The-VMs#11-how-to-delete-the-load-balancer)
    - [Verifying the VM Scale Set Deployment](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Auto-Scaling-The-VMs#verifying-the-vm-scale-set-deployment)
    - [Summary of Key Configurations](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Auto-Scaling-The-VMs#summary-of-key-configurations)
8. [**Automating Deployment with User Data Scripts**](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Automating-Setup-And-Deployment#automating-deployment-with-user-data-scripts)
    - [Purpose](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Automating-Setup-And-Deployment#purpose)
    - [Creating the sparta-app-first-deploy.sh Script](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Automating-Setup-And-Deployment#creating-thesparta-app-first-deployshscript)
    - [Benefits of Automation Scripts](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Automating-Setup-And-Deployment#benefits-of-automation-scripts)
9. [**Creating and Using VM Images**](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Backup-The-VMs#creating-and-using-vm-images)
10. [**Connecting the Application VM to the Database VM**](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Joining-The-VMs-Together#connecting-the-application-vm-to-the-database-vm)
11. [**Best Practices for Deleting VMs**](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Maintanence#best-practices-for-deleting-vms)
    - [Deletion Steps](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Maintanence#deletion-steps)
    - [Additional Tips](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Maintanence#additional-tips)


##  Getting Started

To begin using this guide, navigate through the Table of Contents above. Each section is designed to build upon the previous one, ensuring a logical and comprehensive learning path.

###  How to Use This Wiki

1. **Start with Prerequisites:** Ensure you have all the necessary accounts, access rights, and tools installed.
2. **Understand Key Concepts:** Familiarize yourself with the fundamental technologies and services involved.
3. **Follow Step-by-Step Instructions:** Deploy VMs, configure networking, set up databases, and more with detailed guidance.
4. **Implement Best Practices:** Learn recommended strategies for security, scalability, and maintenance.
5. **Troubleshoot and Optimize:** Utilize the sections on health monitoring and auto-repairs to maintain a robust deployment.

##  Tools and Technologies

- **Azure Virtual Machines:** Scalable computing resources in the cloud.
- **Git & GitHub:** Version control and collaboration platform.
- **NGINX:** High-performance web server and reverse proxy.
- **MongoDB:** NoSQL database for flexible data storage.
- **PM2:** Production-grade process manager for Node.js applications.