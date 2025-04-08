# 9_1: Introduction

Azure Recovery Services provide reliable and cost-effective solutions for backup and disaster recovery. Using the Recovery Services Vault, you can manage

backups of your virtual machines (VMs), ensuring business continuity in case of data loss or VM failure.

# 9_2: Create a Recovery Services Vault

Search for Recovery Services Vault in the Azure Portal.

![image](https://github.com/user-attachments/assets/913f543d-3a6e-45c2-9b7c-d8fd4a7aa057)

Click on Create.

![image](https://github.com/user-attachments/assets/1d1d47cd-e340-4458-bd75-d8d77327db16)


Fill in the required details:

Subscription

Resource Group

Vault Name

Region

Click Review + Create, then Create.

![image](https://github.com/user-attachments/assets/a367bc2a-e36a-412e-b4fb-4513f416f525)

![image](https://github.com/user-attachments/assets/b5cf0bd8-92f6-4b24-a460-74c1172893b4)

![image](https://github.com/user-attachments/assets/f94ddac7-e27e-4042-8a27-5975a4bb5d6d)

# 9_3: Configure Backup

Navigate to the newly created Recovery Services Vault.

Click on Backup from the left panel.

![image](https://github.com/user-attachments/assets/27131380-8cae-4313-8f39-be10fc3cca7e)

In the Backup Goal section, set the following:

Where is your workload running? → Azure

What do you want to back up? → Virtual Machine

Click Backup to proceed.

![image](https://github.com/user-attachments/assets/2563de87-e93f-445d-a300-261db8e1fd6c)


# 9_4: Select the VM to Backup

Under Policy Sub-Type, select the appropriate backup policy (Default/Custom).

In the Virtual Machines section, select the VM you want to back up.

Click OK.

![image](https://github.com/user-attachments/assets/efa888d7-30b8-4528-9e6c-6c00ba6a5b1d)

![image](https://github.com/user-attachments/assets/c128c681-34f2-4fc4-86a1-3fc201b8ff49)

![image](https://github.com/user-attachments/assets/7f088727-bea4-450d-a55f-73e59016ee62)

**Note: You can't use the Standard backup policy for Azure VMs with Trusted Launch enabled; you must use the Enhanced backup policy instead.**

# 9_5: Enable Backup

After selecting the VM, click on Enable Backup to finalize the configuration.

![image](https://github.com/user-attachments/assets/8b455ad1-eef7-4952-8258-88b758cca581)

The initial backup schedule will now be based on the selected policy.

![image](https://github.com/user-attachments/assets/b3dba794-3d90-4698-ab25-9ca3b4b7fe9e)


# 9_6: Trigger Backup Manually

Go to the Recovery Services Vault.

Under Protected Items, click on Backup Items.

Select Azure Virtual Machine.

![image](https://github.com/user-attachments/assets/62db4c15-b15b-4dcc-a803-bc23ccfe2bfc)

Locate the VM, click on the three dots (⋮) next to it.

![image](https://github.com/user-attachments/assets/f489c99d-4b4c-43f3-b46f-694673d4c3e1)

Select Backup now to manually trigger a backup.

![image](https://github.com/user-attachments/assets/4a07a156-c482-4bc9-9034-0c5c8374a7d4)

