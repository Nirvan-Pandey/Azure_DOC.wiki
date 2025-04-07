# 8_1: Introduction

This document explains how to enable monitoring, view metrics, and set up alerts on an Azure Virtual Machine (VM). Monitoring allows administrators to 

analyze system performance, while alerts help proactively identify and respond to critical issues.

# 8_2: Enabling Monitoring (Insights)

Navigate to the Virtual Machine in the Azure portal.

In the left menu, under Monitoring, click on Insights.

Click Enable.

![image](https://github.com/user-attachments/assets/546cd890-c462-41fc-8db4-4b9b651c0932)

In the Monitor Configuration window, click Configure to enable required diagnostics and data collection.

![image](https://github.com/user-attachments/assets/00335b06-c334-4f26-aab5-f19b97b80c04)


After enabling, go back to Insights, and click on Analyze Data to view the performance metrics like CPU, Memory, Disk, and Network usage.

![image](https://github.com/user-attachments/assets/471932dc-6da3-48d1-95e0-ac064574eb26)

# 8_3: Viewing Metrics

Inside the VM, go to the Monitoring section.

Click on Metrics.

Use the dropdowns to select the metric namespace, metric name, aggregation type, and time range.

Visualize the metrics in a chart format to understand VM performance trends.

![image](https://github.com/user-attachments/assets/c6d2b1cb-8f28-401a-b9e1-22a18401162c)

![image](https://github.com/user-attachments/assets/f23cc165-658e-4348-ba54-00f3e4eec153)

# 8_4: Creating Alerts

In the VM, go to Monitoring → Alerts.

Click on + Create → Alert rule.

![image](https://github.com/user-attachments/assets/d2c5df0b-9926-40a2-b392-c55a10228740)

Under Condition, click Add condition, and choose a Signal name (e.g., CPU Percentage, Disk IOPS, etc.).

![image](https://github.com/user-attachments/assets/c55d6b7e-f822-44a5-9b6e-a8234e436aa0)

## 8_4_1: Alert Configuration Steps

Signal: Choose the metric or activity log signal for the alert.

Condition Logic: Define logic such as "CPU Percentage > 80% for 5 minutes".

![image](https://github.com/user-attachments/assets/a1b8e76f-b098-4494-8f2b-691232737123)

Actions:

Add an action group.

Specify the action type (e.g., Email/SMS/Push/Voice).

Enter the email address for receiving the alert.

Alert Details:

Enter a name for the alert.

![image](https://github.com/user-attachments/assets/f7e0d065-2824-42c9-ae98-e84a389a55da)

Select severity level (0 = Critical, 4 = Informational).

![image](https://github.com/user-attachments/assets/30fe34bc-2ca6-4d21-a416-c65f0a442370)

![image](https://github.com/user-attachments/assets/f87f6eec-cc0b-4dd5-99d3-3e9b81a3d238)

# 8_5: Finalizing Alert Rule

Click on Review + Create.

Validate the configuration, then click Create.

![image](https://github.com/user-attachments/assets/7f786b89-2e67-4a72-a473-0c752e0e1a1e)

Once deployed, alerts will trigger based on your defined conditions and send notifications to the specified recipients.

![image](https://github.com/user-attachments/assets/43c94e9f-df9e-478b-9641-e7d6c1d5dbd9)

