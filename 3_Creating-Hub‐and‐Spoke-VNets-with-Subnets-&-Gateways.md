# 3_1: Overview

The Hub-and-Spoke network topology in Azure is a commonly used architecture for managing and securing network resources efficiently. The Hub acts as a central connectivity point, while the Spokes are virtual networks (VNets) connected to the Hub via VNet peering.

This guide outlines how to create:

* Hub VNet

* Spoke VNets

* Subnets (Including Gateway Subnet)

* VPN Gateway / ExpressRoute Gateway

# 3_2: Steps to Create a Hub-and-Spoke Network

## 1. Create the Hub VNet

1. Go to Virtual Networks → Click Create

2. Provide details:

* Name: Hub-VNet

* Address Space: 10.0.0.0/16

* Region: Select your preferred region

* Subscription & Resource Group: Choose existing or create a new one

3. Click Next: IP Addresses → Add a Subnet:

* Subnet Name: GatewaySubnet

* Subnet Address Range: 10.0.1.0/24 (Required for VPN Gateway)

* Click Review + Create, then Create