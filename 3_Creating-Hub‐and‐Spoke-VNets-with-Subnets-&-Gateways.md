# 3_1: Overview

The Hub-and-Spoke network topology in Azure is a commonly used architecture for managing and securing network resources efficiently. The Hub acts as a central connectivity point, while the Spokes are virtual networks (VNets) connected to the Hub via VNet peering.

This guide outlines how to create:

* Hub VNet

* Spoke VNets

* Subnets (Including Gateway Subnet)

# 3_2: Architechture

Below is the network diagram  of planned Azure Architecture.

![image](https://github.com/user-attachments/assets/e5854cd7-f234-402d-9fa4-4d23390e0557)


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

![image](https://github.com/user-attachments/assets/4f7728ff-e4a1-429d-a8ba-5c01d42c936f)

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

![image](https://github.com/user-attachments/assets/41ae1414-2948-4483-a1e2-6321ab68605d)

![image](https://github.com/user-attachments/assets/40741dcb-8178-4690-876d-3558208834bb)


### 7. Creating Gateway Subnet in HUB Vnet.

![image](https://github.com/user-attachments/assets/30d3f846-7c92-4f1a-8c37-13a4f8f1324b)

![image](https://github.com/user-attachments/assets/c692c3ec-fce0-480d-afed-0bf345061d5d)

![image](https://github.com/user-attachments/assets/e379f6d9-fcdf-453a-87fc-c72cdf1791bf)

Now Hub Vnet has Hub public subnet and Gateway subnet.

![image](https://github.com/user-attachments/assets/682b6dd3-ee4d-4fe4-a78c-97befcd0e506)

## 2. Create the Spoke VNet

Similarly, we will create Spoke Vnet and its subnets. 

### 1. Creating Spoke VNet

![image](https://github.com/user-attachments/assets/a745e95e-1375-412f-9067-16842e6e0448)

![image](https://github.com/user-attachments/assets/4157bed3-fe96-4afa-a1a3-8e1cce630d49)

![image](https://github.com/user-attachments/assets/a92b803d-3425-4715-958f-6eb5157900ed)

![image](https://github.com/user-attachments/assets/2e6d3530-e89f-4490-9e98-4557c3faf733)

![image](https://github.com/user-attachments/assets/c877e0c4-b7e1-4559-83f3-3d78e6c50320)

![image](https://github.com/user-attachments/assets/1afcee8f-244d-41c9-8ae9-d2b448ae5312)

![image](https://github.com/user-attachments/assets/f376bf0d-fcc1-4565-91c9-cd5b2f5221e2)

![image](https://github.com/user-attachments/assets/879597da-c958-40e0-9979-77121c492299)

### 2. Creating Subnets

* Application Subnet

While creating VNet, it gives one default subnet which we will delete to make subnets.

![image](https://github.com/user-attachments/assets/2e48cadc-1137-460a-b05b-18b4eb384c8c)

Alloting 128 IPs for this and making it private.

![image](https://github.com/user-attachments/assets/fccacf84-2221-497a-b705-6a83b00a8fad)

* Database Subnet

Alloting 64 IPs for this and making it private.

![image](https://github.com/user-attachments/assets/97b4a028-8309-4197-bd3f-63ad5ff0294b)

* Web Subnet

Keeping it Public for internet access.

![image](https://github.com/user-attachments/assets/055109fd-dc90-4493-8c1d-6b15bea850b6)

* All Subnets are created.

![image](https://github.com/user-attachments/assets/654428ef-271f-44ee-b00e-ed9e6dda763d)


# 3_4: Conclusion

In this guide, we successfully designed and deployed a Hub-and-Spoke network topology in Azure, ensuring efficient network segmentation and secure connectivity.

* Hub VNet was created to act as the central point for network traffic, hosting a Gateway Subnet to facilitate secure communication between on-premises and cloud resources.
* Spoke VNets were established with dedicated subnets for applications, databases, and web services, ensuring controlled access and optimized performance.
* Private and public subnets were configured based on security needs, restricting or allowing internet access where required.

This architecture enables better traffic management, improved security, and seamless scalability for cloud-based workloads, making it a best-practice approach for enterprise network infrastructure in Azure. 🚀










