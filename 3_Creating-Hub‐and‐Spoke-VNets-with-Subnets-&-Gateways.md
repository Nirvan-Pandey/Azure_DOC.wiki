# 3_1: Overview

The Hub-and-Spoke network topology in Azure is a commonly used architecture for managing and securing network resources efficiently. The Hub acts as a central connectivity point, while the Spokes are virtual networks (VNets) connected to the Hub via VNet peering.

This guide outlines how to create:

* Hub VNet

* Spoke VNets

* Subnets (Including Gateway Subnet)

# 3_2: Architechture

Below is the network diagram  of planned Azure Architecture.

![image](https://github.com/user-attachments/assets/1fb3fb90-dc16-44c5-86cc-15047d6bb163)


# 3_3: Steps to Create a Hub-and-Spoke Network

## 1. Create the Hub VNet

### 1. Go to All Services -->Networking --> Virtual Networks → Click Create

![image](https://github.com/user-attachments/assets/95cc3fa1-75fb-44b9-bc87-a17ccd02e435)

* Region: Select your preferred region(East_US)

* Subscription & Resource Group: Choose existing(Hub_RG) or create a new one

* Creating Subnet for Hub.(Hub_VNet)

![image](https://github.com/user-attachments/assets/4890d897-3f89-4898-b149-552150a6d9a4)

Click Next

### 2. Security

Keeping all default and click Next

![image](https://github.com/user-attachments/assets/048db916-809e-447f-a150-872b8aab253f)


### 3. IP Addresses

* Choose IP Range.

![image](https://github.com/user-attachments/assets/579e54c1-6a93-4fb9-8619-def52a3c7dd7)

 * Add a Subnet, Click on edit option

![image](https://github.com/user-attachments/assets/2ea3c280-a426-45d4-8bc3-961ed0a3d732)

* Editing the subnet.

Making space for Gateway subnets to be used. (10.0.0.0/24 has 256 IPs, I have used for Hub subnet 10.0.0.0/25 - Only 128 IP addresses are used)

![image](https://github.com/user-attachments/assets/fc305c3f-6410-4c98-88ad-d8c7bd67fde3)

* Making it Public

By default, the subnet is public. To make it a private subnet, you have to enable the private subnet. Click Save.

![image](https://github.com/user-attachments/assets/792d88ea-36e2-426f-9277-11651b70d49e)

![image](https://github.com/user-attachments/assets/c7c1f97c-2c0c-4989-be6c-2851a910faa6)

![image](https://github.com/user-attachments/assets/040f8328-db58-41a6-be2c-6e1c1dfddddd)

### 4. Tags

Keeping it default and click next.

![image](https://github.com/user-attachments/assets/9b396489-1c53-4fe4-a234-dd4013f22be3)

### 5. Review and create.

![image](https://github.com/user-attachments/assets/430fea69-1cce-4878-8469-2a4bbe383c65)

![image](https://github.com/user-attachments/assets/1212c0b6-e15c-46b0-9a31-d6a3c535c80a)

![image](https://github.com/user-attachments/assets/f8340d3b-5e71-43a1-b1ff-88c961c5f8cd)


### 6. Hub Vnet and subnet is created.

![image](https://github.com/user-attachments/assets/c1f3721a-b85e-4897-8948-798312a0239f)

![image](https://github.com/user-attachments/assets/9dbfafaa-c924-4e51-a360-8a56c05eef96)


### 7. Creating Gateway Subnet in HUB Vnet.

![image](https://github.com/user-attachments/assets/cd1e7dde-ab45-4cf7-b611-af8f6f80056a)

![image](https://github.com/user-attachments/assets/8f9e1eed-afe9-4c38-a47b-77afba47edfa)

Now Hub Vnet has Hub public subnet and Gateway subnet.

![image](https://github.com/user-attachments/assets/583e1312-85fc-4d8e-ab34-88068c9b3ae1)

## 2. Create the Spoke VNet

Similarly, we will create Spoke Vnet and its subnets. 

### 1. Creating Spoke VNet

![image](https://github.com/user-attachments/assets/cda80eac-7d15-4a41-96ae-991ca9fb2f87)

![image](https://github.com/user-attachments/assets/2b69e2f4-04bd-41fb-9001-136fe84bec45)

![image](https://github.com/user-attachments/assets/7bac071c-1a64-44de-884b-1cc373665424)

![image](https://github.com/user-attachments/assets/2931b09b-c63a-4fc2-b672-9cfb7e837d5e)

![image](https://github.com/user-attachments/assets/f156ed80-9aac-4789-9a37-cbc94f21137b)

![image](https://github.com/user-attachments/assets/d5824f67-4d6e-434a-942b-ee890de9ae44)

![image](https://github.com/user-attachments/assets/03dea197-1011-4581-920e-ee3a5009ba0b)

![image](https://github.com/user-attachments/assets/8a3480c7-9a9a-4c6b-a316-3a6f868807b3)

![image](https://github.com/user-attachments/assets/693add08-6924-4841-b644-eb9c564aa9e2)

![image](https://github.com/user-attachments/assets/a8b528ad-2082-49bd-a7f9-b56d5e544fc8)


### 2. Creating Subnets

* Application Subnet

While creating VNet, it gives one default subnet which we will delete to make subnets.

![image](https://github.com/user-attachments/assets/9c66ed5d-4b74-4b34-98d7-767481f4fe7d)

Alloting 128 IPs for this and making it private.

![image](https://github.com/user-attachments/assets/027ef133-32a8-428a-872d-66c42113a2b2)

* Database Subnet

Alloting 64 IPs for this and making it private.

![image](https://github.com/user-attachments/assets/0f90140d-1661-47a2-85b9-d4c347709283)


* Web Subnet

Keeping it Public for internet access.

![image](https://github.com/user-attachments/assets/e1bbcb76-4f57-4a39-81f7-b2ceac523176)

* All Subnets are created.

![image](https://github.com/user-attachments/assets/9613645e-460d-4814-be3c-82ccd8fcc923)


# 3_4: Conclusion

In this guide, we successfully designed and deployed a Hub-and-Spoke network topology in Azure, ensuring efficient network segmentation and secure connectivity.

* Hub VNet was created to act as the central point for network traffic, hosting a Gateway Subnet to facilitate secure communication between on-premises and cloud resources.
* Spoke VNets were established with dedicated subnets for applications, databases, and web services, ensuring controlled access and optimized performance.
* Private and public subnets were configured based on security needs, restricting or allowing internet access where required.

This architecture enables better traffic management, improved security, and seamless scalability for cloud-based workloads, making it a best-practice approach for enterprise network infrastructure in Azure. 🚀










