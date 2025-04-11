# 10_1: Introduction
In this section, we will walk through the process of establishing private connectivity between Oracle Cloud Infrastructure (OCI) and Microsoft Azure using 

FastConnect and ExpressRoute. The goal is to enable secure, low-latency communication between resources in both cloud environments.

# 10_2: Proposed Architecture

![image](https://github.com/user-attachments/assets/f5abe4ef-d6bf-437e-bb6b-1b37b800d959)

# 10_3: Create a Compartment / Resource Group

In OCI:
Navigate to Identity & Security → Compartments.

Click on Create Compartment, provide a name and description.

Submit to create.

![image](https://github.com/user-attachments/assets/17c97900-935f-49c8-b041-2408ec942cba)

In Azure:

Go to Resource Groups → Create.

Enter the Resource Group Name and choose the correct Region.

Click Review + Create.

![image](https://github.com/user-attachments/assets/86d5a464-5082-46ac-9118-ef93a824ded1)

![image](https://github.com/user-attachments/assets/ddb49ad2-a809-4dcf-b756-b0836ec914a2)

# 10_4: Create Virtual Network

In OCI:

Go to Networking → Virtual Cloud Networks (VCN)-> Choose FastConnect2ExpressRouteCompartment-> Create VCN

Click on Create VCN, enter the details and CIDR block.

Proceed with default options and finish setup.

![image](https://github.com/user-attachments/assets/febfafdf-474e-49fe-b17f-39c1ba7617ab)

![image](https://github.com/user-attachments/assets/3d11648a-0d5e-4d99-b955-45d29714b0ff)


In Azure:

In Azure we call it as Virtual Network, Click on create and select resource group which we created above. and enter virtual network name and next.

Navigate to Virtual Networks → Create.

Select the previously created Resource Group.

Enter VNet Name and configure the IP address space.

![image](https://github.com/user-attachments/assets/cee407b5-04c1-4416-b395-42a328e04663)

![image](https://github.com/user-attachments/assets/761efafa-1b5c-475c-b116-21504fffbb8a)

![image](https://github.com/user-attachments/assets/03cdbcad-44a3-4cff-97be-a9576adaf346)


Under Subnets, create:

Here we can see one subnet is created but in the above diagram we can see that we have to create a Virtual Network Gateway in Azure to setup the network, 

we require one more subnet. So we have to create one more dedicated subnet here

One Gateway subnet for the Virtual Network Gateway.

![image](https://github.com/user-attachments/assets/717e4b35-a674-4338-9bd0-ceaa96e1954a)

![image](https://github.com/user-attachments/assets/1e24936a-f8b7-4f61-86ba-ac190f2dab97)

Now we can see both subnets are added, click on review and create.

![image](https://github.com/user-attachments/assets/5d7b4ca4-5e37-4391-847b-62551d7698e0)


# 10_5: Create Compute Instances

In OCI:

Go to Compute → Instances.

Click on Create Instance, choose image and shape.

Configure networking and storage, then create the instance.

![image](https://github.com/user-attachments/assets/911ece25-5362-4564-8c4c-b5affc7cd7b0)

![image](https://github.com/user-attachments/assets/e480807f-25a0-4a51-b35f-494916793f19)

![image](https://github.com/user-attachments/assets/27f19f12-1e5d-4ab1-b552-b3d9028eb26b)

![image](https://github.com/user-attachments/assets/ba07e334-91a7-4ffb-bbee-438a7a972ecd)

![image](https://github.com/user-attachments/assets/664c555e-77a7-411b-82c7-c64e4b2a5401)

![image](https://github.com/user-attachments/assets/c32ceadf-9ee7-452a-89ab-929cacbf680b)

In Azure:

In Azure we call it as Virtual Machine, click on create

We have to select the resource group which we created above and select other details

Navigate to Virtual Machines → Create.

![image](https://github.com/user-attachments/assets/fb3b2004-e6c3-447f-80ac-196c3309d613)

Select the Resource Group and choose an image (e.g., Ubuntu/Windows).

![image](https://github.com/user-attachments/assets/063f9f91-114e-45bf-96b7-5616e9af940f)

![image](https://github.com/user-attachments/assets/caa664ae-f244-4421-aa98-b24a172a74d4)

For authentication, select Password, and provide credentials.

![image](https://github.com/user-attachments/assets/c0d274bf-228f-4ab3-af07-b0cd750f028a)

![image](https://github.com/user-attachments/assets/ff8401d0-684f-46ab-96e5-c7beac118194)

Complete disk and networking configuration, then Review + Create.

![image](https://github.com/user-attachments/assets/5726dece-a88e-4801-be1b-d8494fd09ebf)

![image](https://github.com/user-attachments/assets/0cfd6b5e-c6b7-4d44-8c83-b0a0e426712f)

![image](https://github.com/user-attachments/assets/f54d89f9-4d10-425f-b3d2-7d8a20ca69ba)

![image](https://github.com/user-attachments/assets/4cb3eeab-fc02-4b91-946d-7bc5a9a70060)

# 10_6: Enable ICMP (Ping)

Note : In the last we have to test the connection between OCI and Azure by pinging them , but in security list , ping is disabled by default so we have to enable it now.

In OCI:

Go to the subnet on which the instance in hosted in OCI and go to its security list.

![image](https://github.com/user-attachments/assets/d04c1fa7-676a-4f8d-a196-8ca451975895)

![image](https://github.com/user-attachments/assets/63712249-f3b2-40dd-9b74-5623cb65fe2b)

![image](https://github.com/user-attachments/assets/aa85bdf2-eca1-494d-b253-9e47f94f0f09)

![image](https://github.com/user-attachments/assets/15ba6d17-3b6a-4a5c-ab11-1a076334a4e4)


In the ingress rule, we have to add type as 8 , change the IP Protocol to ICMP and enter the CIDR of Virtual network of Azure, It will be created and show as echo which means ping is enabled.
Go to the Subnet used by the instance.

Open the Security List attached to the subnet.

Add an Ingress Rule:

Protocol: ICMP (Type 8)

Source CIDR: Azure Virtual Network range

![image](https://github.com/user-attachments/assets/54c1b6c1-e8c1-418e-bbae-b2d79c5eae7b)

![image](https://github.com/user-attachments/assets/381d9213-29f1-43bd-b35a-74bde0fec846)

# 10_7: Create Dynamic Routing Gateway (DRG) – OCI

Navigate to VCN → Dynamic Routing Gateway.

Click Create DRG and attach to your VCN.

After creation, go to DRG → VCN Attachments and attach the required VCN.

![image](https://github.com/user-attachments/assets/b4d7928a-5972-4739-bd60-d816174da4e4)

![image](https://github.com/user-attachments/assets/26d69f7d-e4ca-48c3-8789-b741b59787cb)

![image](https://github.com/user-attachments/assets/8b60fb7d-e2b1-4d6e-804b-cd2f3d57a29b)

The source to this Dynamic Routing Gateway(DRG) is the VCN so we have to attach the VCN from where we have to send the network. 

Inside DRG-->VCN Attachment-->Create Virtual Cloud Network Attachment

![image](https://github.com/user-attachments/assets/6141b1b0-451f-498d-89e2-77ca21e98305)

![image](https://github.com/user-attachments/assets/77c0c5f3-32e2-4b77-b8c2-5f8936cc7f16)

![image](https://github.com/user-attachments/assets/b1b3dacf-de2d-48a9-8db9-e275e8bf0e71)


# 10_8: Create Virtual Network Gateway – Azure

Go to Virtual Network Gateway → Create.

![image](https://github.com/user-attachments/assets/8a3c782c-6ef8-4d13-beeb-4b3bff86fe92)

![image](https://github.com/user-attachments/assets/99c0df63-6995-40c7-8db7-b75d530bc051)

Select the Gateway subnet and other required fields.

Choose VPN or ExpressRoute as the gateway type.

Click Review + Create.

![image](https://github.com/user-attachments/assets/0c5a743e-7d7d-4bb6-8ee8-51d0af38b8af)

![image](https://github.com/user-attachments/assets/4b1ef3c6-c8a9-4035-85e6-1e1106b7a25a)

**Note: This may take up to 45 minutes to deploy.**

# 10_8: Configure Route Tables

Now we have to go into OCI VCN’s Subnet-->Route table

Here we have to add DRG in the route rules

In OCI:
Navigate to the Subnet Route Table.

Add a route rule:

Destination CIDR: Azure VNet CIDR

Target: DRG

![image](https://github.com/user-attachments/assets/1483aac8-0493-404f-90fa-fadfb7a02b3e)

![image](https://github.com/user-attachments/assets/f83ae418-0bd2-474d-8267-d1e727a637ac)

![image](https://github.com/user-attachments/assets/290057a3-ddb7-4161-aff2-6f7ce4ea05fc)

![image](https://github.com/user-attachments/assets/534723b4-e052-4afe-a76b-d4f3b2d276ae)

# 10_9: Create ExpressRoute – Azure

![image](https://github.com/user-attachments/assets/7c99d0df-163a-4038-b9ec-2d8810304293)

Go to ExpressRoute → Create.

![image](https://github.com/user-attachments/assets/63d11309-7769-410e-975a-a9cfe6c1be48)

Enter necessary details and create the resource.

![image](https://github.com/user-attachments/assets/d2882324-fb94-4617-a526-961f7ed863cc)

![image](https://github.com/user-attachments/assets/4592aef4-b42c-493f-9482-c74b1f3bf81a)

![image](https://github.com/user-attachments/assets/cc9550c3-b9c1-446d-9706-9f66b188bbff)

After creation, copy the Service Key from the ExpressRoute resource.

![image](https://github.com/user-attachments/assets/0db781ec-f29a-466a-af0e-389708dd5183)

![image](https://github.com/user-attachments/assets/e0aae661-f18b-4cda-a633-7081dc21b673)

# 10_10: Create FastConnect – OCI

The destination of this DRG is FastConnect, so we have to go Inside DRG-->VCN Attachment-->Virtual circuit attachments. Click on Go to FastConnect. 

![image](https://github.com/user-attachments/assets/df84594a-6600-4077-8a6e-c4498722302b)

Navigate to FastConnect → Create Connection.

![image](https://github.com/user-attachments/assets/ee27262e-96e0-40b5-ba5d-3ce63d338577)

Create FastConnect, select connection type as FastConnect Partner and Partner as Ms Azure Express Route.

![image](https://github.com/user-attachments/assets/daaf7f0b-85a3-489f-abc9-30a5223df863)

![image](https://github.com/user-attachments/assets/8ce0e497-4b5c-4266-8dd5-b865197f6d54)

![image](https://github.com/user-attachments/assets/cea81cc8-29b7-4926-993f-4ce1bbf1d867)

Paste the Service Key copied from Azure.

![image](https://github.com/user-attachments/assets/61f26574-6ce9-4402-9ff6-5ed1e4a11e9d)

Complete and create the connection.

![image](https://github.com/user-attachments/assets/2b194641-2052-40d6-a879-20aad4f985f1)

![image](https://github.com/user-attachments/assets/74c963d9-de92-433c-9edf-d0be6456eb6d)

# 10_11: Observation

So the DRG will send the network from source(OCI VCN) to FastConnect. 

FastConnect will send the network to ExpressRoute.

ExpressRoute will send the network to azure Virtual Network

Virtual Network gateway will send the network to its subnet  Subnet will send the network to the azure server.

Now we will check in Azure ExpressRoute Details , we can see the primary and secondary IP will also be created,

![image](https://github.com/user-attachments/assets/52e8f70c-9f6d-4a5c-92ea-2801641eb829)

# 10_12: Attach FastConnect to DRG

Go to DRG → Virtual Circuit Attachments.

Confirm that the FastConnect is attached and in active state.

![image](https://github.com/user-attachments/assets/5e3e108a-ce24-40df-8039-b3888971a82f)

# 10_13: Create Connection in Azure

Here we have to add the route in Azure also for the end to end flow of traffic.

Navigate to All Services-->Virtual Network Gateway-->Select the Gateway → Create Connection.

![image](https://github.com/user-attachments/assets/41a897cc-7c5e-49a4-a74c-1b00c64fac30)

![image](https://github.com/user-attachments/assets/45806969-8333-4611-adb9-1f69b5700006)

![image](https://github.com/user-attachments/assets/d1a8a513-5a16-44a7-9faa-8cdffefe224f)

![image](https://github.com/user-attachments/assets/239e22c2-efc6-4c50-9ba0-1e86ae5ab1fa)
![image](https://github.com/user-attachments/assets/57f9b00f-9ceb-4834-a3cc-1c64165509f4)

![image](https://github.com/user-attachments/assets/e8cde247-9c50-496f-bd4d-e0970e9f0ffd)

Review & Create

![image](https://github.com/user-attachments/assets/839c83cd-c485-47e5-8118-5e17415d33d3)

We can see that the connection is created and status is succeeded.

# 10_14: Verify the Connection

From OCI VM, ping the private IP of Azure VM.

From Azure VM, ping the private IP of OCI VM.

![image](https://github.com/user-attachments/assets/4e3650fd-af12-445b-b454-5d1088c64af4)

If pings fail, double-check route tables and security rules.


# 10_15:Conclusion

✅ Expected Network Flow:
OCI VCN → DRG → FastConnect

FastConnect → Azure ExpressRoute

ExpressRoute → Azure Virtual Network Gateway

Gateway → Azure Subnet → Azure VM


