# 6_1: Introduction

Managing port rules in Azure Network Security Groups (NSGs) is crucial for securing virtual machines and resources. NSGs control inbound and outbound 

traffic based on rules, ensuring only authorized communication occurs within the network.

# 6_2: Understanding NSG Rules

**Inbound Rules** - Define allowed traffic into Azure resources.

**Outbound Rules** - Define allowed traffic leaving Azure resources.

**Priority** - Rules are evaluated based on priority, where lower numbers have higher precedence.

**Default Rules** - Azure provides default security rules that deny all inbound and allow all outbound traffic unless overridden.

# 6_3: Creating and Configuring NSG Rules

## Step 1: Navigation

Here we are going to create rules for Application Server. 

Go to Application Server-->Networking-->Rules-->Create Port Rules.

![image](https://github.com/user-attachments/assets/27b47896-6b05-4fd5-9fd1-82fd111c42ce)

## Step 2: Add Inbound Rules

![image](https://github.com/user-attachments/assets/cfd5e313-e968-4321-a3ae-c9424d0619e8)

Available Subnets

![image](https://github.com/user-attachments/assets/7afeb59e-c70c-4718-98fe-2e69e177049a)

* Allow HTTP traffic (port 80) from a Load Balancer, API Gateway, or specific trusted sources (not from the Bastion).

* If HTTPS is used, allow port 443 instead.

* If the App Server connects to a Database, allow DB traffic (e.g., MySQL 3306, SQL Server 1433, Oracle 1521) only from the App Server subnet.

![image](https://github.com/user-attachments/assets/bca882b7-22a7-4006-97ef-983cf5ea44c3)

![image](https://github.com/user-attachments/assets/5ca417a6-5003-4d38-bf07-19a657503d40)

## Step 3: Add Outbound Rules

1. Rule 1: For accessing to Database Subnet. Allowing TCP on 1521.

![image](https://github.com/user-attachments/assets/376a7370-aae1-4c20-ab4a-7b677268fe54)

![image](https://github.com/user-attachments/assets/c6fa2712-45be-4e29-bbb5-cc535110ead2)

2. Rule 2: For accessing to Web Subnet. Allowing TCP on 80.

![image](https://github.com/user-attachments/assets/2f2aa3d7-617a-41da-8385-8e867504d62e)

![image](https://github.com/user-attachments/assets/bff501f7-995f-4ac8-a2d9-8fe04c99299d)

# 6_4: Final Configuration for the Application Server

✅ Inbound Rules (Allowing Traffic to the App Server)
Allow HTTP/HTTPS (TCP 80/443) traffic from Web Subnet (Load Balancers, API Gateway, or trusted sources).

Reason: This allows external users to reach your application via the Load Balancer.

✅ Outbound Rules (Allowing the App Server to Communicate)
Allow outbound TCP 80/443 traffic from App Subnet to Web Subnet (if needed).

Reason: If the app server needs to communicate with a front-end service or make API calls, this is necessary.

Allow outbound TCP 1521 traffic from App Subnet to DB Subnet.

Reason: The app server needs to connect to the database for application logic and data processing.

![image](https://github.com/user-attachments/assets/a57d3574-c89d-4539-8200-d8b2741a312c)
