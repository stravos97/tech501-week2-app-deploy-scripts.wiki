# 🚀 Tech501 Haashim Deployment Guide

Welcome to the **Tech501 Haashim Deployment Guide** Wiki! This comprehensive guide will walk you through deploying, managing, and scaling a professional 2-tier application using Azure Virtual Machines (VMs).

![Architecture Overview](images/IMG-081247-1.png)

## 📋 What You'll Learn

This guide will teach you how to build a robust, scalable application infrastructure in Azure, including:

- Setting up application and database servers
- Configuring networking and security
- Implementing auto-scaling for handling traffic spikes
- Automating deployment processes
- Maintaining and monitoring your infrastructure

## 📚 Table of Contents

1. [**Prerequisites**](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Prerequisites)
2. [**Understanding Key Concepts**](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Understanding-Key-Concepts)
    - [Azure Virtual Machines](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Understanding-Key-Concepts#azure-virtual-machines)
    - [Git and GitHub](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Understanding-Key-Concepts#git-and-github)
    - [NGINX](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Understanding-Key-Concepts#nginx)
    - [MongoDB](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Understanding-Key-Concepts#mongodb)
    - [PM2](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Understanding-Key-Concepts#pm2)
3. [**Initial Setup**](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Initial-Setup)
    - [Creating and Syncing a Git Repository](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Initial-Setup#creating-and-syncing-a-git-repository)
4. [**Building the Application Layer**](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Deploying-The-Sparta-Application-VM#deploying-the-application)
    - [Creating the First VM for the Application](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Deploying-The-Sparta-Application-VM#creating-the-first-vm-for-the-application)
    - [Installing Necessary Software on the VM](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Deploying-The-Sparta-Application-VM#installing-necessary-software-on-the-vm)
    - [Deploying the App Using Git Clone](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Deploying-The-Sparta-Application-VM#deploying-the-app-using-scp-or-git-clone)
    - [Setting Up a Reverse Proxy with NGINX](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Deploying-The-Sparta-Application-VM#setting-up-a-reverse-proxy-with-nginx)
    - [Managing the Application with PM2](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Deploying-The-Sparta-Application-VM#managing-the-application-with-pm2)
    - [Creating the Second VM](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Deploying-The-Sparta-Application-VM#creating-the-second-vm)
    - [Setting Up Network Security Groups (NSGs)](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Deploying-The-Sparta-Application-VM#setting-up-network-security-groups-nsgs)
5. [**Building the Database Layer**](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Deploying-The-Database-VM#setting-up-the-database-vm)
    - [Creating the Database VM](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Deploying-The-Database-VM#creating-the-database-vm)
    - [Installing and Configuring MongoDB](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Deploying-The-Database-VM#installing-and-configuring-mongodb)
6. [**Connecting Application and Database Layers**](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Joining-The-VMs-Together#connecting-the-application-vm-to-the-database-vm)
7. [**Implementing Auto-Scaling**](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Auto-Scaling-The-VMs#creating-a-virtual-machine-scale-set)
    - [Why Use a Virtual Machine Scale Set?](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Auto-Scaling-The-VMs#why-use-a-virtual-machine-scale-set)
    - [Parameters File Overview](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Auto-Scaling-The-VMs#parameters-file-overview)
    - [Step-by-Step Guide to Creating the VM Scale Set](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Auto-Scaling-The-VMs#step-by-step-guide-to-creating-the-vm-scale-set)
    - [Verifying the VM Scale Set Deployment](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Auto-Scaling-The-VMs#verifying-the-vm-scale-set-deployment)
8. [**Automating Deployment**](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Automating-Setup-And-Deployment#automating-deployment-with-user-data-scripts)
    - [Purpose and Benefits](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Automating-Setup-And-Deployment#purpose)
    - [Creating Deployment Scripts](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Automating-Setup-And-Deployment#creating-thesparta-app-first-deployshscript)
9. [**Backup and Recovery**](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Backup-The-VMs#creating-and-using-vm-images)
10. [**Maintenance and Best Practices**](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Maintanence#best-practices-for-deleting-vms)
    - [Deletion Steps](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Maintanence#deletion-steps)
    - [Additional Tips](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Maintanence#additional-tips)

## 🏗️ Architecture Overview

This project implements a classic 2-tier architecture:

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│                 │     │                 │     │                 │
│    Internet     │────▶│  Application    │────▶│    Database     │
│                 │     │     Layer       │     │     Layer       │
│                 │     │                 │     │                 │
└─────────────────┘     └─────────────────┘     └─────────────────┘
                        (Node.js + NGINX)        (MongoDB)
```

- **Application Layer**: Handles HTTP requests, runs business logic, and serves the user interface
- **Database Layer**: Stores and manages application data securely

When we implement auto-scaling, the architecture expands to:

```
                          ┌─────────────────┐
                          │                 │
                          │  Load Balancer  │
                          │                 │
                          └────────┬────────┘
                                   │
                                   ▼
           ┌───────────────────────────────────────────┐
           │                                           │
           │          Virtual Machine Scale Set        │
           │                                           │
┌──────────┴──────────┐ ┌──────────┬──────────┐ ┌─────┴──────────────┐
│                     │ │                     │ │                     │
│   Application VM 1  │ │   Application VM 2  │ │   Application VM 3  │
│                     │ │                     │ │                     │
└──────────┬──────────┘ └──────────┬──────────┘ └──────────┬──────────┘
           │                       │                       │
           └───────────────────────┼───────────────────────┘
                                   │
                                   ▼
                          ┌─────────────────┐
                          │                 │
                          │   Database VM   │
                          │                 │
                          └─────────────────┘
```

## 🚶‍♂️ How to Use This Guide

### For Beginners

If you're new to cloud deployment or Azure:

1. **Start with the Basics**: Read through the [Understanding Key Concepts](https://github.com/stravos97/tech501-week2-app-deploy-scripts/wiki/Understanding-Key-Concepts) section first to familiarize yourself with the technologies.
2. **Follow in Order**: Work through each section in sequence - the guide builds concepts progressively.
3. **Take Your Time**: Don't rush through the steps. Make sure you understand what each command does before moving on.
4. **Look for Beginner Notes**: Throughout the guide, you'll find "What This Means for Beginners" sections that explain concepts in simpler terms.
5. **Troubleshooting**: If something doesn't work as expected, check the troubleshooting tips included in each section.

### For Experienced Users

If you're familiar with cloud deployments:

1. **Use as Reference**: Jump directly to the sections you need.
2. **Focus on Azure-Specific Details**: Pay special attention to Azure-specific configurations and best practices.
3. **Automation**: Consider the automation sections to streamline your deployment process.

## 🛠️ Tools and Technologies

| Technology | Purpose | What You'll Learn |
|------------|---------|------------------|
| **Azure Virtual Machines** | Scalable computing resources in the cloud | Creating, configuring, and managing VMs |
| **Git & GitHub** | Version control and collaboration | Cloning repositories and managing code |
| **NGINX** | High-performance web server and reverse proxy | Setting up a reverse proxy for your application |
| **MongoDB** | NoSQL database for flexible data storage | Installing and configuring a database server |
| **PM2** | Production-grade process manager for Node.js | Ensuring your application runs continuously |
| **Virtual Machine Scale Sets** | Auto-scaling solution for VMs | Implementing scalability for handling traffic spikes |

## 🎯 Learning Outcomes

By completing this guide, you'll be able to:

- Deploy a complete 2-tier application in Azure
- Configure networking and security for your application
- Implement auto-scaling to handle varying loads
- Automate deployment processes
- Perform basic maintenance and troubleshooting

Let's get started with your cloud deployment journey!
