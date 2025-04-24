# 12_1: Introduction

In this lab, we will walk through the steps required to resize an existing data disk in an Azure virtual machine. This is
often needed when the current disk space is insufficient for workloads or to improve performance.

# 12_2: Increasing the Size

## Step1: Check current size

SSH into the VM in which we have attached our disk. (Here its Application Server)
```
lsblk
```
![image](https://github.com/user-attachments/assets/2ecb99f5-8559-4db5-b816-19d383d842fe)

## Step2: Navigate to managed disk.

Virtual Machine(Application-Server)-> Disk->Data Disk (1024 GiB)->Click on Disk

![image](https://github.com/user-attachments/assets/e625d8e1-5367-4f59-bb1b-6f7ccf5b27c7)

## Step3: Increase the disk size.

Click on Disk-> Size+Performance -> Choose a bigger size (2048 GiB) -> Save

![image](https://github.com/user-attachments/assets/6d071657-5599-446b-a8c3-8c324aa38a7b)

![image](https://github.com/user-attachments/assets/4ec87657-584b-403b-bfa8-76f59ce4d0ed)

Size has been increased here.

![image](https://github.com/user-attachments/assets/d6c99954-74e8-4c83-a8f7-98a20110f1c5)

# Step4: Run lsblk & df -h into VM.

It is showing the old disk size of both physical disk and logical volumes are still the same. We need to scan to detect the changes made.

![image](https://github.com/user-attachments/assets/01120e4f-ead0-4938-a91c-a16d2d072cde)

**Scan it**.
```
echo 1 | sudo tee /sys/class/block/sdc/device/rescan
```
sdc is my physical disk.

# Step5: Rerun lsblk & df -h into VM.

![image](https://github.com/user-attachments/assets/03e74ddd-6da8-4ddc-a069-703378eb8896)

As we can see the physical disk is increased but the partition and the logical volume is not increased.

# 12_3: Increase the partition to new size

## Step1: We have to run below command to increase the size of partition.

```
growpart /dev/sdc 1
```
![image](https://github.com/user-attachments/assets/5633f0e9-b668-4026-b8a1-70f1bc9f7312)

## Step2: Check the size of partition.
```
parted /dev/sdc print
```
![image](https://github.com/user-attachments/assets/5e5413ad-ccaa-4271-8f0a-88f03a0d702d)

Here, we can see the size of the partition is increased.

But, the logical volume is not increased.

We will check logical volume(lv_u01) in a volume group (vg_u01) in detail by running the below command:
```
lvdisplay -am /dev/mapper/vg_u01-lv_u01
```
![image](https://github.com/user-attachments/assets/fcb579d1-2704-4cb1-9ea1-4a8dec49738d)

# 12_4: Resize the Physical Volume

Now we have to resize the physical volume, run the below command
```
pvresize /dev/sdc1
```
To check:
```
pvdisplay /dev/sdc1
```
![image](https://github.com/user-attachments/assets/4f27cdf1-7ca4-4571-b6cf-537d715d0f7b)

We can check volume group allocated PE also, run the below command. 
```
vgdisplay vg_u01
```
In below screenshot, we can see total PE,allocated PE and free PE

![image](https://github.com/user-attachments/assets/dc55c8a8-a45e-46f2-8b56-13d20aa9ea75)

But Logical volume is still not increased: 

![image](https://github.com/user-attachments/assets/18380871-fba0-42de-bcaf-c9fe983725bf)

# 12_5: Extending the Logical Volume and File System

## Step 1: Extend the Logical Volume
Run the following command to extend the logical volume to utilize the newly available space:
```
lvextend -l +100%FREE /dev/mapper/vg_u01-lv_u01
```
This command tells LVM to allocate all available unassigned space in the volume group to the specified logical volume.

![image](https://github.com/user-attachments/assets/8c9af056-d064-4378-962e-63bc358aecdb)

## Step2: Verify the change.

We can see the logical volume size has increased by lsblk. However, the filesystem inside it might still report the old size.(when we use df -h)

![image](https://github.com/user-attachments/assets/f7bcd84b-347b-4d4e-a8b5-33ff66b8b81f)

## Step 3: Resize the File System
To make the additional space usable, resize the file system:
```
resize2fs /dev/mapper/vg_u01-lv_u01
```
Note: This works for ext4 file systems. If you're using xfs, use xfs_growfs instead:
```
xfs_growfs /u01
```
![image](https://github.com/user-attachments/assets/89544c80-f28b-42fe-b5ed-f62e6b0a6eff)

## Step 4: Re-Verify

After resizing, confirm the new size with:

![image](https://github.com/user-attachments/assets/54da5ea2-cd21-4231-aebf-98a2a21e9cd7)

We can now see the updated and extended size of your mount point.

# 12_6: Conclusion

In this lab, we resized an Azure managed disk and expanded it within the VM using LVM. We increased the disk size via the portal, rescanned the device, extended the partition, resized the physical and logical volumes, and finally expanded the file system. These steps ensure the VM can fully utilize the new disk space without downtime.


