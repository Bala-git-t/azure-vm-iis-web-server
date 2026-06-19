# Azure VM IIS Web Server Project

## Project Overview

This project demonstrates how to deploy and host a custom website on a Microsoft Azure Windows Virtual Machine using Internet Information Services (IIS). The project includes configuring networking, security rules, remote access, and web server installation.

## Architecture

Internet

↓

Public IP Address

↓

Network Security Group (NSG)

↓

Windows Virtual Machine

↓

IIS Web Server

↓

Custom Website

## Azure Services Used

* Azure Resource Group
* Azure Virtual Network (VNet)
* Azure Subnet
* Azure Network Security Group (NSG)
* Azure Public IP Address
* Azure Windows Virtual Machine
* Internet Information Services (IIS)

## Project Steps

1. Created an Azure Resource Group.
2. Created a Virtual Network and Subnet.
3. Deployed a Windows Virtual Machine.
4. Configured NSG inbound rules:

   * RDP (Port 3389)
   * HTTP (Port 80)
5. Connected to the VM using Remote Desktop Protocol (RDP).
6. Installed IIS Web Server.
7. Modified the default IIS web page.
8. Verified website accessibility through the VM Public IP.

## Screenshots

### Resource Group

<img width="1263" height="657" alt="image" src="https://github.com/user-attachments/assets/dba72629-4e73-432b-bc01-8b07bb3d3847" />


### Virtual Machine Overview

<img width="1267" height="573" alt="image" src="https://github.com/user-attachments/assets/2409540d-64de-47c9-b6e3-cf0a8625622f" />



### Virtual Network

<img width="1263" height="613" alt="image" src="https://github.com/user-attachments/assets/33e6255f-93ff-4520-8208-25b0b3b09319" />



### NSG Rules

<img width="1251" height="612" alt="image" src="https://github.com/user-attachments/assets/1de7d459-237a-4d96-a68d-51e956771099" />


### IIS Installation

<img width="1138" height="777" alt="image" src="https://github.com/user-attachments/assets/f5d30f43-1de8-4ca5-8bba-70a631a1bd86" />


### IIS Welcome Page

<img width="1265" height="707" alt="image" src="https://github.com/user-attachments/assets/ac4ef1a9-cab4-4f61-a454-5e3c97c7ca08" />



## Learning Outcomes

* Azure Virtual Machine Administration
* Azure Networking Fundamentals
* Network Security Group Configuration
* Remote Desktop Management
* IIS Web Server Installation and Configuration
* Website Hosting on Azure

## Technologies Used

* Microsoft Azure
* Windows Server
* IIS (Internet Information Services)
* RDP (Remote Desktop Protocol)


