# 19_1: Introduction

This lab demonstrates how to deploy an Azure Application Gateway in a hub-and-spoke network topology, where the frontend is public-facing and the backend is hosted in a private subnet. We will use Azure Virtual Network peering to route HTTP traffic securely from the Application Gateway to a private virtual machine running a web server.

# 19_2: Architecture Overview

We are using a common enterprise architecture pattern:

* Hub VNet: Hosts shared resources such as the Application Gateway.

* Spoke VNet: Hosts private application servers (VMs).

* VNet Peering: Enables private communication between Hub and Spoke.

The **Application Gateway** in the hub will serve as a **layer 7 load balancer**, routing external traffic to the private VM in the spoke.

Internet --> Public IP --> Application Gateway --> VNet Peering --> Private Web VM

# 19_3: Create Resource Group

Create a new resource group to contain all resources for this lab.

Hub_RG and Spoke_RG in this case.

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

![image](https://github.com/user-attachments/assets/68f7c4e9-9191-468d-beca-d6c3a6de0f47)

# 19_7: Deploy Application Server VM in Spoke

* Create a VM in the AppSubnet of the Spoke VNet.

![image](https://github.com/user-attachments/assets/1fb9d208-7d5f-486e-9835-3e90f2f52080)

* Login to Hub_VM here(eg Jump_Server in our case)

* Then ssh to application server.
```
ssh Username@<Application_Private_IP>
```
```
ssh Application_Server@10.1.0.0/24
```
![image](https://github.com/user-attachments/assets/d328f33a-7af0-4c04-9c68-cb7004eb4ca5)

* Install HTTP server (e.g., Apache or IIS).Since we are using Ubuntu Linux, the Apache HTTP server package is called apache2, not httpd (which is typical for CentOS/RHEL).

Update your package list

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

Create /var/www/html/index.html or equivalent.

Ensure port 80 is open in NSG.

# 19_6: Deploy Application Gateway in Hub

Use Standard v2 SKU.

Assign a Public IP.

Place in AppGatewaySubnet.

📸 Screenshot: Application Gateway deployment



📸 Screenshot: VM deployment and web server config

# 19_8: Configure Application Gateway Backend

Frontend: Public IP.

Backend Pool: Add the private IP of the VM.

Routing Rule: Configure HTTP listener and backend settings.

Health Probe: Target /index.html.

📸 Screenshot: Backend pool and routing rule

19_9: Test the Setup

Open a browser and navigate to:
```
http://<Application-Gateway-Public-IP>/index.html
```
```
http:// 
```
You should see the content of the web page hosted on the private VM.

📸 Screenshot: Successful page load

# 19_10: Summary and Learnings

* Demonstrated hub-and-spoke topology in Azure.

* Configured secure routing of public traffic to a private backend.

* Used Application Gateway for load balancing and frontend exposure.

This setup improves network security, scalability, and follows cloud best practices for hybrid and enterprise-grade architectures.