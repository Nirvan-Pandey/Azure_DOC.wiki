# 11_1: Introduction

This lab walks through the process of creating and attaching managed disks to a virtual machine in Azure and setting up logical volumes to use the disk inside the Linux OS. We will first log in to the VM, check existing block devices, then attach a disk and make it available via LVM.

# 11_2: Lab Prerequisites

In this lab setup:

We have two virtual machines deployed:

*  Bastion-Server: This is in a public subnet inside the Hub Resource Group.

![image](https://github.com/user-attachments/assets/efbff5a4-d5be-4fdb-b5e0-6ad0b86b4b53)

* Application-Server: This resides in a private application subnet under the Spoke Resource Group.

![image](https://github.com/user-attachments/assets/f5c76935-aa89-465b-a5cd-aa95f13cea62)

* A VNet Peering connection is established between the Hub VNet and Spoke VNet to enable internal communication between the two VMs.

![image](https://github.com/user-attachments/assets/6012745f-ba2f-4628-857c-33c2a340d5ba)

* The Bastion-Server will serve as our jump host, allowing us to SSH into it and then access the Application-Server from within the network.

* We will use PuTTY (or any SSH terminal) to:
  
  1. SSH into Bastion-Server.

  2. From Bastion-Server, SSH into Application-Server using its private IP.

# 11_3: Login to the VM and Check Existing Disks

SSH into your VM using PuTTY or terminal:

![image](https://github.com/user-attachments/assets/85f58039-94cc-4cc5-9ba4-ad3c8dac84a7)

```
ssh Azureuser@<private-ip of Application Instance>
```
```
ssh Azureuser@10.1.0.4
```
![image](https://github.com/user-attachments/assets/61712af3-0acd-4a96-8ee3-764e595afddd)

Use lsblk to list current block devices:
```
lsblk
```
![image](https://github.com/user-attachments/assets/9865508c-ca6a-4fb4-a515-292a05c5ac1d)


# 11_4: Create a Managed Disk

Go to Azure Portal → Application Server->Disk->Data Disk->Create and Attach a New Disk

![image](https://github.com/user-attachments/assets/248d8663-bbc3-4163-9b67-aab38b48871b)

Fill in the required details:

Size (e.g., 1024 GB Premium SSD)

Click Apply.

![image](https://github.com/user-attachments/assets/49c23229-83cc-4b99-9cff-9104f75c63e4)

Note: In another way, we can create Managed Disk and attach the managed the disk to the VM.

Go back to your VM and run lsblk

![image](https://github.com/user-attachments/assets/d7057ac6-7654-4c44-8450-2bbf97fff625)

You’ll now see a new disk (e.g., /dev/sdc).

Now we will reflect the Managed Disk in server.

You will login through azureuser which is the instance user. For performing to root user, we need to use the sudo command.
```
sudo su - root
```
![image](https://github.com/user-attachments/assets/73fa64d9-2dc7-4a4a-9829-e4b9d96a34a0)

# 11_5: Create a New Partition

Use fdisk to partition the new disk and and type m for help.

``` 
fdisk /dev/sdc
```
Type n for new partition

![image](https://github.com/user-attachments/assets/1fa79237-4da5-44d0-806f-203975737cc4)

![image](https://github.com/user-attachments/assets/1941b1c5-3e41-44dc-8ab3-b2e971a56743)

Type w in help to write the partition and then run lsblk to check the partition.

![image](https://github.com/user-attachments/assets/9503e707-f878-419f-9d8a-08d81530c3c2)

# 11_6: Create a Physical Volume

## Step1:Run pvcreate command to create physical volume.

```
pvcreate /dev/sdc1
```
![image](https://github.com/user-attachments/assets/2c2a03e3-3f6d-4b5d-bc2d-2fcd218b7fee)

## Step2: Run pvdisplay to see the volume.
```
pvdisplay /dev/sdc1
```
![image](https://github.com/user-attachments/assets/db08c896-e774-462e-82ce-cad79368a716)

# 11_7: Create a Volume Group

## Step1: Create a volume group by running vgcreate.
```
vgcreate vg_u01 /dev/sdc1
```
![image](https://github.com/user-attachments/assets/c692768d-46ec-4ca7-96e2-e66659dae936)

## Step2: Run “vgdisplay vg_u01” to display the volume group created and to see the Number of Physical Extent.
```
vgdisplay vg_u01
```
![image](https://github.com/user-attachments/assets/149af254-ea06-4659-acef-50c3dbe7bc3d)

# 11_8: Create a Logical Volume

## Step1: Create a logical volume by lvcreate and map it to our volume group
```
lvcreate -l 12799 -n lv_u01 vg_u01
```
![image](https://github.com/user-attachments/assets/a6298d49-f143-4071-980a-1048c62b517a)

## Step2: Map it

```
ls -l /dev/mapper/vg_u01-lv_u01
```

![image](https://github.com/user-attachments/assets/108e8598-9e9c-45c1-a8ae-de52d4ad7a13)

Logical volume is created inside our volume group. 

# 11_9: Format the Logical Volume

## Step1: Running the command mkfs using ext4 file system.
```
mkfs.ext4 /dev/mapper/vg_u01-lv_u01
```
![image](https://github.com/user-attachments/assets/93b5173a-c5ac-4849-8bfb-8d77de6d8e57)

# 11_10: Mount the Logical Volume

## Step1: Making directory and mounting it.

```
mkdir /u01
```

```
mount -t ext4 /dev/mapper/vg_u01-lv_u01 /u01
```
## Step2:Check the mount:

After mounting run df -h to see that the logical volume is mounted.

```
df -h
```
![image](https://github.com/user-attachments/assets/02a00fa5-4bb1-445a-8f31-f3687c64b1ee)

# 11_11: Make Mount Persistent via /etc/fstab

Mount the volume permanently in /etc/fstab or else it will get removed after the server reboots.

## Step1: Go to etc folder.

```
cd /etc
```
## Step2: Edit the fstab file and add the line below in it.

```
vi fstab
```
![image](https://github.com/user-attachments/assets/0bce99ac-4867-407f-8eee-74827ea3ef99)

Add the following line:

```
/dev/mapper/vg_u01-lv_u01 /u01 ext4 defaults,_netdev,nofail 0 2
```
![image](https://github.com/user-attachments/assets/4b2d5992-9e65-40f4-b9f9-a26f1b9c7ffa)

![image](https://github.com/user-attachments/assets/d6cdacea-fd35-4847-8594-e1041f80d3ba)

## Step3: After adding this line in /etc/fstab, we have to run mount –a command.

```
mount -a
```
![image](https://github.com/user-attachments/assets/5ae130c2-8723-4951-ace9-0ce7f3ee966f)

## Step4: Run the command "systemctl daemon-reload" to mount this volume premanently.
```
systemctl daemon-reload
```
## Step5: See Again to confirm by using df -h & lsblk

![image](https://github.com/user-attachments/assets/437efcd1-fbf3-424e-98c3-f1075c3f3788)

After rebooting the server also we can see the disk attached.

# 11_12: Conclusion

In this lab, we successfully demonstrated how to create and attach managed disks to a Linux virtual machine in 
Microsoft Azure. We began by verifying the current disk setup using lsblk, then created a new managed disk and attached 
it to the virtual machine. From there, we partitioned the disk, created a physical volume, volume group, and logical volume, and finally formatted and mounted the volume for persistent use.
