# 4. Virtual Machine Creation

## Step 1: Navigate to Virtual Machines

In the left-hand menu, All Services--> Compute--> Infrastructure as a Service (IaaS)-->Virtual machines.

Click on the "Create" button and select "Azure Virtual Machine".

![image](https://github.com/user-attachments/assets/4222eeb3-08d0-4e2c-a1e3-6998c9d7d6d2)

![image](https://github.com/user-attachments/assets/19bec238-8296-404a-a215-672051563ff6)

![image](https://github.com/user-attachments/assets/09de00b9-1ce7-4b54-b73e-5676e2ffecf6)

## Step 2: Configure Basic Settings

Basics:

**Subscription**: Select your subscription.(e.g. Azure subscription 1)

**Resource group**: Select an existing resource group or create a new one.(e.g., Hub_RG for Bastion server)

**Virtual machine name**: Enter a name for the VM (e.g., Bastion-Server-HUB-RG).

**Region**: Select the region where you want to create the VM (e.g., East US).

**Availability options**: Choose availability options if needed (e.g., Availability Zone).

![image](https://github.com/user-attachments/assets/661aebdf-926a-45dc-b6b2-d3917867b5f0)

**Image**: Select the operating system image (e.g., Ubuntu Server 24.04 LTS).

**Size**: Select the VM size (e.g., Standard B2s).

![image](https://github.com/user-attachments/assets/2c6c5d00-4958-44c5-ba8f-6fadf92c3295)

**Authentication type**: Choose SSH public key (for Linux) or Password (for Windows).

**Username**: Enter a username for the VM.

**SSH public key**: Paste your SSH public key (for Linux) or enter a password (for Windows).

**Public inbound ports**: Select "Allow selected ports".

**Select inbound ports**: Choose the ports you want to open (e.g., SSH (22) for Linux, RDP (3389) for Windows).

![image](https://github.com/user-attachments/assets/b871db41-2c4f-4a4b-9790-cd2260e211d7)

Click "Next: Disks".

## Step 3: Configure Disks

**OS Disk Size**: Add any additional data disks if needed.

**OS Disk Type**: Select the OS disk type (e.g., Standard SSD, Premium SSD).

![image](https://github.com/user-attachments/assets/b685bee7-1cf0-413b-b451-ac1d379dbabc)

Click "Next: Networking".

## Step 4: Configure Networking

**Virtual Network**: Select an existing virtual network or create a new one.(e.g., HubVNet)

**Subnet**: Select an existing subnet or create a new one.(e.g., Hub_PUB_Subnet)

**Public IP**: Select "Create new" to create a new public IP address.

**NIC Network Security Group**: Select "Basic" and configure inbound rules if needed.

![image](https://github.com/user-attachments/assets/85bbb1e5-ce71-4574-bf7e-fe83409c0aa0)

![image](https://github.com/user-attachments/assets/7fc03a76-e5f3-4f1e-956c-2f0f2a9deb8e)

Click "Next: Management".

## Step 5: Configure Management Options

Monitoring: Enable or disable monitoring options such as Boot diagnostics, OS guest diagnostics, etc.

Identity: Configure system-assigned or user-assigned managed identities if needed.

![image](https://github.com/user-attachments/assets/38d44576-6a8a-4b95-b2f6-65ce111ca461)

Click "Next: Monitoring"

## Step 6: Monitoring

Enable or disable monitoring options such as Boot diagnostics, OS guest diagnostics, etc

![image](https://github.com/user-attachments/assets/8d6fc02f-8a8e-42ff-b297-0cbec1a532f4)

Click "Next: Advanced".

## Step 7: Configure Advanced Options

Configure any advanced options such as extensions, custom data, etc.

![image](https://github.com/user-attachments/assets/0d1d5553-a8ba-45b0-ae8b-05b4f1ba625c)

![image](https://github.com/user-attachments/assets/f6e0aa52-d75b-48a7-bf09-72d4df5d1286)

Click "Next: Tags".

## Step 8: Configure Tags

Add any tags to organize your resources.

![image](https://github.com/user-attachments/assets/1dcfd2ca-bdde-459a-9733-58ef6a9e2f0b)

Click "Next: Review + create".

Step 8: Review and Create

Review all the settings and configurations.

![image](https://github.com/user-attachments/assets/2d3eddc3-bb9f-4159-a74a-8790947eeba4)
![image](https://github.com/user-attachments/assets/ad17586c-f89d-4914-a2cc-e845d2de127c)
![image](https://github.com/user-attachments/assets/09bf504b-9939-4047-bcb3-d7de0970e9b4)
![image](https://github.com/user-attachments/assets/b0479f5f-3a91-4a72-b516-808fdbdb34f9)

Click "Create" to create the VM.

![image](https://github.com/user-attachments/assets/7fde64f0-2867-46dd-be37-c786ed6cd5ea)

![image](https://github.com/user-attachments/assets/61affa59-e5ea-49d3-83e8-3c1d8cacd939)

![image](https://github.com/user-attachments/assets/c95cbafe-cd02-4feb-b537-802f4f291524)

Bastion Server VM is created in Hub Subnet. 

## Step 9: Application Server Creation

Similarly we will create another VM in private subnet and will disable public ip while creation.

![image](https://github.com/user-attachments/assets/eac549fc-57d6-47cf-8968-e0f27791dccc)


## Conclusion

By following these steps, you have successfully created a Virtual Machine in Azure with the necessary configurations, ensuring optimal performance and security. 🚀

