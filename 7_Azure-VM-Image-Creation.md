# 7_1: Introduction

This section outlines how to create and use a custom image from an Azure virtual machine (VM). Custom images are useful for replicating a configured VM across environments.

⚠️ Note: Custom images cannot be created if Trusted Launch is enabled on the VM.

![image](https://github.com/user-attachments/assets/7e9f02ae-33b2-4bfe-810a-2315ebcfde5a)

# 7_2: Stop the Virtual Machine

Before capturing an image, the VM must be in a stopped (deallocated) state.

Go to the Azure portal.

Navigate to the target VM.

Click Stop from the top toolbar.

![image](https://github.com/user-attachments/assets/ccfb561c-5b55-42a3-a473-87cfe2b49cde)

# 7_3: Capture the VM as an Image

With the VM stopped, open the Overview section of the VM.

Click on Capture > Image.

![image](https://github.com/user-attachments/assets/c2b60e08-094a-46c5-b306-0f6b0e139fd0)


Fill in the required details:

Image Name

Resource Group

Add Tags if needed

![image](https://github.com/user-attachments/assets/779aeb9a-1cfc-4bbf-aadf-ced25d1c0fa6)

![image](https://github.com/user-attachments/assets/f17d2b6e-f320-49c0-b0ba-bf43afa87fde)

![image](https://github.com/user-attachments/assets/84c807ef-35bc-4669-a1d5-4bdd65ff1372)

![image](https://github.com/user-attachments/assets/a7cd00de-03d2-4270-97f9-dbec59f9244d)

Click Review + Create, then click Create to begin the image creation.

![image](https://github.com/user-attachments/assets/4d762bc5-0cb6-46dd-95c4-9e3f2e4546fa)

Once complete, the image will be visible under the Images section.

# 7_4: Deploy a VM from the Custom Image

In the Azure portal, go to Images.

Select your custom image.

Click Create VM.

![image](https://github.com/user-attachments/assets/725c6fbc-457b-40c4-8548-4d91dfb25f69)

Fill in the required VM details (Name, Size, Region, Networking, etc).

Review and finalize the VM deployment.

This process helps ensure a standardized deployment workflow across your Azure environment using custom VM images.
