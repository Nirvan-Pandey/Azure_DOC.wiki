# 20_1 Internet Gateway Control in Azure

This GitHub lab demonstrates how to control outbound internet access and inbound VM access using Azure Network Security Group (NSG) rules. This hands-on guide focuses on two main use cases:

Restricting internet access for a VM to a specific IP address (e.g., a known Google IP)

Allowing VM access (SSH/RDP) from only your personal device

# 20_2: Introduction

In many enterprise or secure personal environments, it's important to restrict open internet access from cloud VMs. By default, any VM deployed with a public IP in Azure can reach any address on the internet. In this lab, we configure the NSG to:

* Block all internet traffic

* Allow only specific trusted IPs

* Limit who can access the VM from outside

# 20_3: Default Network Setup

* Virtual Network (VNet): Created with one public subnet

![image](https://github.com/user-attachments/assets/5a0a6b3a-c681-423d-892f-beb74985e2be)

* Virtual Machine (VM): Deployed in this public subnet

![image](https://github.com/user-attachments/assets/24bbc29a-3f7e-4195-a982-20229ecaa714)

* Network Security Group (NSG): Associated with the VM NIC or subnet

![image](https://github.com/user-attachments/assets/d52dc99f-ac24-457f-bca4-d84905037669)

# 20_4: Test Initial Internet Access

* Login to the VM and run:

ping google.com

✅ You should get successful replies.

![image](https://github.com/user-attachments/assets/55637d74-6ffc-48e0-959d-4bc6d13741af)

# ❌ 20_5: Deny All Outbound Access

Add an NSG rule to deny all outbound traffic:

Priority: 310

Source/Destination: Any

Port: *

Action: Deny

![image](https://github.com/user-attachments/assets/610b5e13-40b4-4bc8-bea1-9b31b167ec19)

* Now try pinging again:

ping google.com

🚫 Ping should fail.

![image](https://github.com/user-attachments/assets/f15f1b34-6251-4725-862f-56ed84c04bff)

# ✅ 20_6: Allow Specific IP Only

* Add a new NSG rule before the deny rule:

* Priority: 304

* Destination: e.g., 8.8.8.8 (Google DNS)

* Port: *

* Action: Allow

![image](https://github.com/user-attachments/assets/d5074baa-d057-4f40-8ca3-ee3b027ac8f3)

* Test it:

ping 8.8.8.8

✅ This should succeed.

![image](https://github.com/user-attachments/assets/7ff981a4-d6e6-47c2-923e-e451ac8e5db5)

# 🔐 20_7: Restrict Inbound Access to Your Personal IP

* To restrict RDP/SSH access:

* Find your public IP (use https://whatismyip.com/)

![image](https://github.com/user-attachments/assets/eb644236-fff2-4e01-852b-9e8de7c5aeac)

* Add an inbound rule with:

* Priority: 100

* Source: Your IP

* Port: 22 (SSH) or 3389 (RDP)

* Action: Allow

![image](https://github.com/user-attachments/assets/cb55eb85-8dc5-49d1-a70e-fac9158dc9bf)

We are able to open VM from my Laptop IP and able to ping google. 

![image](https://github.com/user-attachments/assets/12f94ef4-70b4-4bad-8c1c-2fdbee9f431a)


# 🧪 20_8: Final Verification

VM can access only the allowed IP (e.g., 8.8.8.8)

SSH or RDP access is restricted to your device

All other outbound access is blocked

# 📘 20_9: Conclusion

This lab helps you simulate a secure environment by creating granular egress and ingress control using Azure NSG rules. Ideal for scenarios where controlled internet access and limited administrative entry is required.
