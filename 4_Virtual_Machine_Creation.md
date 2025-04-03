4. Virtual Machine Creation

Step 1: Navigate to Virtual Machines

In the left-hand menu, All Services--> Compute--> Infrastructure as a Service (IaaS)-->Virtual machines.

Click on the "Create" button and select "Azure Virtual Machine".

![image](https://github.com/user-attachments/assets/4222eeb3-08d0-4e2c-a1e3-6998c9d7d6d2)

![image](https://github.com/user-attachments/assets/19bec238-8296-404a-a215-672051563ff6)

![image](https://github.com/user-attachments/assets/09de00b9-1ce7-4b54-b73e-5676e2ffecf6)

Step 2: Configure Basic Settings

Basics:

Subscription: Select your subscription.(e.g. Azure subscription 1)

Resource group: Select an existing resource group or create a new one.(e.g., Hub_RG for Bastion server)

Virtual machine name: Enter a name for the VM (e.g., Bastion-Server-HUB-RG).

Region: Select the region where you want to create the VM (e.g., East US).

Availability options: Choose availability options if needed (e.g., Availability Zone).

![image](https://github.com/user-attachments/assets/661aebdf-926a-45dc-b6b2-d3917867b5f0)

Image: Select the operating system image (e.g., Ubuntu Server 24.04 LTS).

Size: Select the VM size (e.g., Standard B2s).

![image](https://github.com/user-attachments/assets/2c6c5d00-4958-44c5-ba8f-6fadf92c3295)


Administrator Account:

Authentication type: Choose SSH public key (for Linux) or Password (for Windows).

Username: Enter a username for the VM.

SSH public key: Paste your SSH public key (for Linux) or enter a password (for Windows).

Inbound Port Rules:

Public inbound ports: Select "Allow selected ports".

Select inbound ports: Choose the ports you want to open (e.g., SSH (22) for Linux, RDP (3389) for Windows).

![image](https://github.com/user-attachments/assets/b871db41-2c4f-4a4b-9790-cd2260e211d7)

Click "Next: Disks".

Step 3: Configure Disks

OS Disk Type: Select the OS disk type (e.g., Standard SSD, Premium SSD).

Data Disks: Add any additional data disks if needed.

![image](https://github.com/user-attachments/assets/b685bee7-1cf0-413b-b451-ac1d379dbabc)


Click "Next: Networking".

Step 4: Configure Networking

Virtual Network: Select an existing virtual network or create a new one.(e.g., HubVNet)

Subnet: Select an existing subnet or create a new one.(e.g., Hub_PUB_Subnet)

Public IP: Select "Create new" to create a new public IP address.

NIC Network Security Group: Select "Basic" and configure inbound rules if needed.

Click "Next: Management".

Step 5: Configure Management Options

Monitoring: Enable or disable monitoring options such as Boot diagnostics, OS guest diagnostics, etc.

Identity: Configure system-assigned or user-assigned managed identities if needed.

Click "Next: Advanced".

Step 6: Configure Advanced Options

Configure any advanced options such as extensions, custom data, etc.

Click "Next: Tags".

Step 7: Configure Tags

Add any tags to organize your resources.

Click "Next: Review + create".

Step 8: Review and Create

Review all the settings and configurations.

Click "Create" to create the VM.

Conclusion

By following these steps, you have successfully created a Virtual Machine in Azure with the necessary configurations, ensuring optimal performance and security. 🚀

