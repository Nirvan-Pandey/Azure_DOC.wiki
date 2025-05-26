# 19_1: Introduction

This lab demonstrates how to deploy an Azure Application Gateway in a hub-and-spoke network topology, where the frontend is public-facing and the backend is hosted in a private subnet. We will use Azure Virtual Network peering to route HTTP traffic securely from the Application Gateway to a private virtual machine running a web server. It also includes a NAT Gateway to enable secure, controlled outbound internet access from the private subnet.

This lab simulates a secure enterprise deployment using Azure services:

* Application Gateway handles incoming public HTTP traffic.

* Web VM in Spoke VNet receives traffic through private IP.

* Hub-and-Spoke architecture enables centralized control.

* NAT Gateway provides secure outbound access from private subnets.

# 19_2: Architecture Overview

![image](https://github.com/user-attachments/assets/83f00056-1bb1-4a66-b9e5-19aaa3e2e920)

The **Application Gateway** in the hub will serve as a **layer 7 load balancer**, routing external traffic to the private VM in the spoke.

# 19_3: Create Resource Group

Create two resource groups:ab.

* Hub_RG → For shared services like Application Gateway.

* Spoke_RG → For application server and NAT Gateway.

![image](https://github.com/user-attachments/assets/c0b75ae6-1d68-4814-a44b-d16e1a27534f)

# 19_4: Create Virtual Networks (Hub & Spoke)

In this step, we will create the virtual networks that define the core of our network topology:

🔹 Hub VNet
* Address space: 10.0.0.0/24
* Subnet: AppGatewaySubnet with address range like 10.0.0.128/25 & Hub_Public_Subnet to host public VMs.
* Purpose: This virtual network will host shared services. The AppGatewaySubnet is a dedicated subnet required by Azure to deploy the Application Gateway. No other services should be deployed into this subnet.

![image](https://github.com/user-attachments/assets/4453aef3-5de0-447b-9be9-be11c8868f4e)

🔹 Spoke VNet
* Address space: 10.1.0.0/24
* Subnet: Application_Subnet with address range like 10.1.1.0/24
* Purpose: This network will host the private virtual machine that runs the web server. It is isolated from public access and reachable only via the Application Gateway. We have made it Application_Subnet as private. 

![image](https://github.com/user-attachments/assets/0a99f5da-75e6-4f47-b51a-25d7782eeed3)

This setup allows us to simulate real-world enterprise architectures, where traffic must flow securely through shared gateways and firewalls

# 19_5: Peer Hub and Spoke VNets

Create VNet Peering between Hub and Spoke to allow traffic flow.

Allow traffic in both directions.

Hub_VNet Side:

![image](https://github.com/user-attachments/assets/cb6be87b-fc49-4ad6-acec-2cc2c00542ce)

Spoke_VNet Side:

![image](https://github.com/user-attachments/assets/12aefa5b-ab06-48c3-be02-04886951c7d9)

# 19_6: Deploy Jump Server VM in Hub

Deploy a VM in Hub_Public_Subnet to manage internal resources.

![image](https://github.com/user-attachments/assets/68f7c4e9-9191-468d-beca-d6c3a6de0f47)

# 19_7: Deploy Application Server VM in Spoke

Create a Linux VM (Ubuntu) in Application_Subnet with no public IP

![image](https://github.com/user-attachments/assets/1fb9d208-7d5f-486e-9835-3e90f2f52080)

# 19_8: Install and Configure Apache Web Server

## 19_8_1: SSH into the Jump VM → then SSH into AppVM:

```
ssh Username@<Application_Private_IP>
```
```
ssh Application_Server@10.1.0.0/24
```
![image](https://github.com/user-attachments/assets/d328f33a-7af0-4c04-9c68-cb7004eb4ca5)

## 19_8_2: Install Apache

Install HTTP server (e.g., Apache or IIS).Since we are using Ubuntu Linux, the Apache HTTP server package is called apache2, not httpd (which is typical for CentOS/RHEL).

* Update your package list

```
sudo apt update
```
![image](https://github.com/user-attachments/assets/0c8bd662-80c2-4ff5-9b85-f7dba0baa061)

![image](https://github.com/user-attachments/assets/2d3128b6-c6c4-410c-acd8-de88f3cbe71b)

* Install Apache:

```
sudo apt install -y apache2
```
![image](https://github.com/user-attachments/assets/3a274365-25e4-4463-b24b-dd217a69ce9c)

![image](https://github.com/user-attachments/assets/b4d7886a-28d1-417b-ab27-7f4d538c9b19)

* Verify Apache Is Running

```
sudo systemctl status apache2
```
![image](https://github.com/user-attachments/assets/1127bc81-1293-425c-a3e5-1daea408bcfe)

* Installing net-tools package

The net-tools package installs legacy networking utilities like ifconfig, netstat, and route for managing and troubleshooting network configurations on Linux systems.

```
apt install net-tools
```
![image](https://github.com/user-attachments/assets/06c9c057-c361-4bf5-9a7e-4d0955c96764)

* Checking Status
```
netstat -plan | grep -i 80
```
![image](https://github.com/user-attachments/assets/71e01a94-b11b-4711-9136-db52db1b0864)

## 19_8_3: Create a simple index.html

* Navigate to  /var/www/html/

```
cd /var/www/html
```

![image](https://github.com/user-attachments/assets/bb2c1ac1-5737-4a43-955d-b6b1542fcfc6)


* Creating a index file

```
vi index.html
```
* Paste the below content

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Welcome</title>
  <style>
    body {
      background-color: #D8DBE2;
      font-family: Ubuntu, Verdana, sans-serif;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
      color: #333;
      font-size: 2em;
    }
  </style>
</head>
<body>
  Welcome to Application Server
</body>
</html>
```
```
cat index.html
```

![image](https://github.com/user-attachments/assets/b10c037a-5899-4798-80ee-0314bbf6697b)

## 19_8_4: Allow port 80 with firewall

* Installing Firewall 

```
sudo apt install -y firewalld
```

![image](https://github.com/user-attachments/assets/d3c9274b-58aa-4471-895a-befcb1f412c7)

* After install, start and enable firewalld

```
sudo systemctl enable firewalld
```
```
sudo systemctl start firewalld
```
![image](https://github.com/user-attachments/assets/8a71cc2d-3c34-487f-ba3b-b3fee2547f09)

```
sudo firewall-cmd --state
```
```
sudo firewall-cmd --zone=public --add-port=80/tcp --permanent
```
```
sudo firewall-cmd --reload
```
```
sudo firewall-cmd --zone=public --list-ports
```
![image](https://github.com/user-attachments/assets/209eaa29-477c-4d05-ac0f-fcf8915db7b7)

# 19_9: Configure NAT Gateway (Spoke)

To allow outbound internet access from AppVM without a public IP.
Step 1: Create Public IP for NAT

Step 2: Create NAT Gateway

Step 3: Associate with Subnet

![image](https://github.com/user-attachments/assets/d310aeaa-663e-4bfe-9cef-bbc067b23b19)

![image](https://github.com/user-attachments/assets/f91032ef-6627-4feb-a6b5-fab6e568add4)

![image](https://github.com/user-attachments/assets/1760d756-03f3-4d2e-9667-1e2a18d444d1)

![image](https://github.com/user-attachments/assets/6780e838-0386-4530-b468-281b090d0bb2)

![image](https://github.com/user-attachments/assets/dc5bb089-c8f0-4eff-9f7a-0072cff9f38e)

![image](https://github.com/user-attachments/assets/afdfc7ba-e5b4-43bd-a9a1-035ff2f28889)

![image](https://github.com/user-attachments/assets/892ecaf8-8ca4-4dd4-9558-47a1dfddce47)

# 19_10: Create a Public IP Address

In Azure Portal, search for Public IP addresses.

* Choose the same Resource Group as your VNet.

* Enter a Name (e.g., AppGatewayPublicIP).

* SKU: Standard

* IP assignment: Static

* Leave other options default.

* Click Review + create, then Create.

![image](https://github.com/user-attachments/assets/2b8c46e7-a19a-4e1e-96c6-ed2940ec8315)

# 19_11: Deploy Application Gateway in Hub

## 19_11_1: Application Gateway

![image](https://github.com/user-attachments/assets/1436d325-c2ea-4da4-8358-39338a24d6f7)

* Select your Resource Group.

* Give your Application Gateway a Name (e.g., AppGateway).

* Region: Select the same region as your VNet.

* SKU tier: Standard V2 (make sure to select Standard_v2 SKU).

* Instance count: Select based on your need (minimum 2 recommended).

* Enable autoscaling if desired

![image](https://github.com/user-attachments/assets/725ad86a-e04f-4055-8035-db2b19c1b6e1)

## 19_11_2: Frontend: Public IP

![image](https://github.com/user-attachments/assets/592009e6-a4d4-40c7-9ad9-0ea2c39c4c44)

## 19_11_3:Backend Pool

Add the private IP of the VM.

![image](https://github.com/user-attachments/assets/5c0af0d9-4b66-4819-804f-b8288ddbbfee)

![image](https://github.com/user-attachments/assets/23bb9aba-7ddc-4c53-8fc2-20214b256742)

Now we can see the backend pool is Added.

![image](https://github.com/user-attachments/assets/fa811a43-edeb-426f-8885-70fde05e2bd0)

## 19_11_4: Routing Rule

Configure HTTP listener and backend settings.

![image](https://github.com/user-attachments/assets/e6d98799-be02-4d76-bf1c-2a85646fe866)

![image](https://github.com/user-attachments/assets/388e1a80-ac03-4be7-88b6-a84fae46628b)

## 19_11_5: Backend Targets:

![image](https://github.com/user-attachments/assets/91cba992-c88f-43d0-b2ee-c960d5407f80)

* Add Backend setting

![image](https://github.com/user-attachments/assets/fbfa4a8e-4895-484b-8cc2-a2dd9dba300a)

* Now we have added both the Listener and Backend Targets, Click on Add.

![image](https://github.com/user-attachments/assets/f451ed33-889c-4f51-9019-e506b19b2aa1)

![image](https://github.com/user-attachments/assets/0a4bc7bb-68f2-457f-90e1-03f0f7bbd7d6)

![image](https://github.com/user-attachments/assets/22a0df6a-021d-40ba-9b51-82971cda3f22)

Review and Create


## 19_11_6: Health Probe:

Target /index.html.

![image](https://github.com/user-attachments/assets/3f327d4d-9272-4437-a331-a5b2755724c4)

# 19_12: Test the Setup

* Copy the Public IP of Application Gateway:

![image](https://github.com/user-attachments/assets/25933225-94b6-413d-9e2b-9ae84cb81478)

* Open a browser and navigate to:

```
http://<Application-Gateway-Public-IP>
```
You should see the content of the web page hosted on the private VM.

![image](https://github.com/user-attachments/assets/2fa33def-15b0-4a55-adf4-f057763a997e)


# 19_13: Summary and Learnings

✅ Deployed hub-and-spoke Azure topology

✅ Application Gateway enabled secure access to private backend

✅ NAT Gateway provided secure outbound internet access

✅ Followed Azure best practices for enterprise architecture

This setup improves network security, scalability, and follows cloud best practices for hybrid and enterprise-grade architectures.