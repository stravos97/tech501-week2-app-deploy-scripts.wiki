# Tech501 Haashim Deployment Guide

Welcome to the **Tech501 Haashim Deployment Guide** Wiki! This repository contains comprehensive documentation to help you deploy, manage, and scale applications and databases using Azure Virtual Machines (VMs). 

## Table of Contents

- [Comprehensive Guide to Deploying Applications and Databases on Azure Virtual Machines](#comprehensive-guide-to-deploying-applications-and-databases-on-azure-virtual-machines)
  - [Introduction](#introduction)
  - [Table of Contents](#table-of-contents)
  - [Prerequisites](#prerequisites)
  - [Understanding Key Concepts](#understanding-key-concepts)
    - [Azure Virtual Machines](#azure-virtual-machines)
    - [Git and GitHub](#git-and-github)
    - [NGINX](#nginx)
    - [MongoDB](#mongodb)
    - [PM2](#pm2)
  - [Initial Setup](#initial-setup)
    - [Creating and Syncing a Git Repository](#creating-and-syncing-a-git-repository)
  - [Deploying the Application](#deploying-the-application)
    - [Creating the First VM for the Application](#creating-the-first-vm-for-the-application)
    - [Installing Necessary Software on the VM](#installing-necessary-software-on-the-vm)
  - [Configuring the Second VM](#configuring-the-second-vm)
    - [Creating the Second VM](#creating-the-second-vm)
    - [Setting Up Network Security Groups (NSGs)](#setting-up-network-security-groups-nsgs)
  - [Deploying the App Using SCP or Git Clone](#deploying-the-app-using-scp-or-git-clone)
    - [Git Clone Method](#git-clone-method)
  - [Setting Up the Database VM](#setting-up-the-database-vm)
    - [Creating the Database VM](#creating-the-database-vm)
    - [Installing and Configuring MongoDB](#installing-and-configuring-mongodb)
  - [Connecting the Application VM to the Database VM](#connecting-the-application-vm-to-the-database-vm)
  - [Setting Up a Reverse Proxy with NGINX](#setting-up-a-reverse-proxy-with-nginx)
  - [Managing the Application with PM2](#managing-the-application-with-pm2)
  - [Creating and Using VM Images](#creating-and-using-vm-images)
  - [Creating a Virtual Machine Scale Set](#creating-a-virtual-machine-scale-set)
    - [Why Use a Virtual Machine Scale Set?](#why-use-a-virtual-machine-scale-set)
    - [Parameters File Overview](#parameters-file-overview)
    - [Step-by-Step Guide to Creating the VM Scale Set](#step-by-step-guide-to-creating-the-vm-scale-set)
      - [Prerequisites](#prerequisites-1)
      - [1. Orchestration](#1-orchestration)
      - [2. Create a New Load Balancer](#2-create-a-new-load-balancer)
      - [3. Configure Network Interface Settings for the NIC](#3-configure-network-interface-settings-for-the-nic)
      - [4. Instance Details](#4-instance-details)
      - [5. Scaling Policy](#5-scaling-policy)
      - [6. Health](#6-health)
      - [7. Reimaging VM Scale Set Instances](#7-reimaging-vm-scale-set-instances)
      - [8. SSHing into the Load Balancer](#8-sshing-into-the-load-balancer)
      - [9. Deallocating and Reimaging Unhealthy Instances](#9-deallocating-and-reimaging-unhealthy-instances)
      - [10. How to Delete the VM Scale Set](#10-how-to-delete-the-vm-scale-set)
      - [11. How to Delete the Load Balancer](#11-how-to-delete-the-load-balancer)
    - [Verifying the VM Scale Set Deployment](#verifying-the-vm-scale-set-deployment)
    - [Summary of Key Configurations](#summary-of-key-configurations)
  - [Automating Deployment with User Data Scripts](#automating-deployment-with-user-data-scripts)
    - [Purpose](#purpose)
    - [Creating the `sparta-app-first-deploy.sh` Script](#creating-thesparta-app-first-deployshscript)
    - [Benefits of Automation Scripts](#benefits-of-automation-scripts)
  - [Best Practices for Deleting VMs](#best-practices-for-deleting-vms)
    - [Deletion Steps](#deletion-steps)
    - [Additional Tips](#additional-tips)
  - [Conclusion](#conclusion)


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