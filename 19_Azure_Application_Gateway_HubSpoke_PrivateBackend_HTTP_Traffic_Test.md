19_1: Introduction

This lab demonstrates how to deploy an Azure Application Gateway in a hub-and-spoke network topology, where the frontend is public-facing and the backend is hosted in a private subnet. We will use Azure Virtual Network peering to route HTTP traffic securely from the Application Gateway to a private virtual machine running a web server.

19_2: Architecture Overview

We are using a common enterprise architecture pattern:

Hub VNet: Hosts shared resources such as the Application Gateway.

Spoke VNet: Hosts private application servers (VMs).

VNet Peering: Enables private communication between Hub and Spoke.

The Application Gateway in the hub will serve as a layer 7 load balancer, routing external traffic to the private VM in the spoke.

Internet --> Public IP --> Application Gateway --> VNet Peering --> Private Web VM

19_3: Create Resource Group

Create a new resource group to contain all resources for this lab.

📸 Screenshot: Resource Group creation

19_4: Create Virtual Networks (Hub & Spoke)

Hub VNet (e.g., 10.0.0.0/16) with subnet AppGatewaySubnet

Spoke VNet (e.g., 10.1.0.0/16) with subnet AppSubnet

📸 Screenshot: Hub and Spoke VNets with subnets

19_5: Peer Hub and Spoke VNets

Create VNet Peering between Hub and Spoke to allow traffic flow.

Allow traffic in both directions.

📸 Screenshot: VNet peering settings

19_6: Deploy Application Gateway in Hub

Use Standard v2 SKU.

Assign a Public IP.

Place in AppGatewaySubnet.

📸 Screenshot: Application Gateway deployment

19_7: Deploy Web Server VM in Spoke

Create a VM in the AppSubnet of the Spoke VNet.

Install HTTP server (e.g., Apache or IIS).

Create /var/www/html/index.html or equivalent.

Ensure port 80 is open in NSG.

📸 Screenshot: VM deployment and web server config

19_8: Configure Application Gateway Backend

Frontend: Public IP.

Backend Pool: Add the private IP of the VM.

Routing Rule: Configure HTTP listener and backend settings.

Health Probe: Target /index.html.

📸 Screenshot: Backend pool and routing rule

19_9: Test the Setup

Open a browser and navigate to:

http://<Application-Gateway-Public-IP>/index.html

You should see the content of the web page hosted on the private VM.

📸 Screenshot: Successful page load

19_10: Summary and Learnings

Demonstrated hub-and-spoke topology in Azure.

Configured secure routing of public traffic to a private backend.

Used Application Gateway for load balancing and frontend exposure.

This setup improves network security, scalability, and follows cloud best practices for hybrid and enterprise-grade architectures.