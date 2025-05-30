# 23_1: 📘 Overview

This document demonstrates how to set up VNet Peering for a Hub-and-Spoke network topology in Microsoft Azure. In this model:

1 Hub VNet facilitates centralized communication.

2 Spoke VNets communicate only via the Hub.

There is no direct peering between spokes.

# 23_2: 🏗️ Create the VNets

Using Terraform or Azure Portal, define the following address spaces:

* HubVNet    : 10.0.0.0/24
* SpokeVNet1 : 10.0.0.0/27
* SpokeVNet2 : 10.0.0.32/27

![image](https://github.com/user-attachments/assets/baf8bdd7-b2bf-48b7-a1e6-b61128a83354)

# 23_3 🔁 Configure VNet Peering

## 🔹 Step 1: Peer Hub VNet with SpokeVNet1

1. Go to: HubVNet > Peerings > + Add

2. Configuration:

 * Name: HubToSpoke1

 * Peering Link Name (Hub to Spoke): HubToSpoke1

 * Peering Link Name (Spoke to Hub): Spoke1ToHub

 * Virtual Network: SpokeVNet1

 * ✅ Allow forwarded traffic

 * ✅ Allow gateway transit

* ❌ Disable "Allow virtual network access" from Spoke to Hub

##🔹 Step 2: Peer Hub VNet with SpokeVNet2

1. Go to: HubVNet > Peerings > + Add

2. Configuration:

 * Name: HubToSpoke2

 * Peering Link Name (Hub to Spoke): HubToSpoke2

 * Peering Link Name (Spoke to Hub): Spoke2ToHub

 * Virtual Network: SpokeVNet2

 * ✅ Allow forwarded traffic

 * ✅ Allow gateway transit

 * ❌ Disable "Allow virtual network access" from Spoke to Hub

## ❌ Step 3: No Direct Spoke Peering

Do not peer SpokeVNet1 and SpokeVNet2 directly.

This enforces routing only through the Hub, enabling centralized control.

# 23_4: 🛣️ Configure Route Tables

##🔹 Step 1: Route Table for Spokes

* Go to Route Tables > + Create

* Name: SpokeRouteTable

* Region: Same as VNets

## ➕ Add Route

* Route Name: DefaultRoute

* Address Prefix: 0.0.0.0/0 (or specific spoke address range)

* Next Hop Type:

* Virtual Network Gateway (if gateway used), or

* Virtual Appliance (e.g., Azure Firewall in Hub)

📌 Associate this route table with subnets in both SpokeVNet1 and SpokeVNet2.

## 🔹 Step 2: Configure Hub for Routing

* If using a Firewall or NVA in Hub:

* Ensure it’s configured to forward traffic between spokes.

* Enable IP forwarding on the VM/NVA NIC and subnet.

# 23_5: 🧪 Test Connectivity

Deploy VMs:

HubVNet: VM-Hub

SpokeVNet1: VM-Spoke1

SpokeVNet2: VM-Spoke2

Test:

* ✅ Ping VM-Spoke2 from VM-Spoke1.
* 🔄 Traffic should route through the Hub.

❌ Ping should fail if Hub is removed or direct peering is attempted without proper routing.

# 23_6: 🧭 Network Topology Diagram

           +--------------------+
                |      Hub VNet      |
                |  10.0.0.0/24       |
                +--------------------+
                         |
         +---------------+---------------+
         |                               |
+--------------------+         +--------------------+
|    Spoke VNet 1    |         |    Spoke VNet 2    |
|   10.0.0.0/27       |         |   10.0.0.32/27     |
+--------------------+         +--------------------+

# 23_7: 🗝️ Key Points

* The Hub VNet is the central communication point.

* Spoke VNets do not communicate directly.

* Route Tables and Peering Rules enforce path control.

* Ensures centralized security, logging, and network control via the Hub.