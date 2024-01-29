# Software 

### Introduction
Building an end-to-end solution for IoT sensing broadly features 2 steps
1. Integrating IoT sensor data from a broker to an online database
2. Displaying data from the online database on a Dashboard 

These steps can be achieved by utilising **five** AWS services: **IoT Core** for device communication, **DynamoDB** for data storage, **Lambda Function** for serverless computation, **OpenSearch Domain** for search indexing, and **OpenSearch Dashboard** for data visualisation. The corresponding codes associated with these steps can be found [here](https://github.com/eg4301/Agritech) and can be modified for your own usage.


## Table of Contents
1. IOT Core
2. DynamoDB
3. Lambda Functions
4. Opensearch Domain
5. Dashboard Customization
6. Test the Setup


### 1. IOT Core
Follow the official documentation to create an AWS IoT Thing for each of your IoT sensors.

[AWS IOT Core Documentation](https://docs.aws.amazon.com/iot/latest/developerguide/iot-moisture-setup.html)

Start connecting to the esp32 boards by setting up connections through the IOT core side menu under Manage and All devices
![image](https://github.com/eg4301/Agritech/assets/50872679/1b6d877b-fcf4-4428-a11f-cea3c4de4b0c)

Click on Create things under Things
Depending on whether u are connecting to one device or multiple devices, choose the relevent option. For this setup, we will focus on configuring each individual thing
After clicking on Create single thing, enter the name you want to represent the device and leave the remaining default configurations as it is

![image](https://github.com/eg4301/Agritech/assets/50872679/1c692c3a-eeea-454f-8a39-16b53aae53f4)

At the certificate page , either auto generate a cert if u have not got one yet or use an existing one. Make sure to store your generated certs details properly as they will not be shown again

![image](https://github.com/eg4301/Agritech/assets/50872679/df70fe68-1506-486a-ac29-0e881be61502)

In your esp32 board code, attach the certificates in the relevant section and test the connection. You have successfully connected a device to IOT core.

Define rules in IoT Core to route incoming messages from your sensors to the appropriate AWS services. Create a rule that directs messages to DynamoDB.

[IoT Core Rules Documentation](https://docs.aws.amazon.com/iot/latest/developerguide/iot-create-rule.html)

![image](https://github.com/eg4301/Agritech/assets/50872679/3965e499-4943-4d36-b590-a7731e904288)

Under Routes, configure the route from the mqtt broker to the database


Configure your IoT sensors to communicate with AWS IoT Core. Update the firmware or settings on your sensors to publish data to the IoT topics you defined in the rules.

### 2. DynamoDB Table
Create a DynamoDB table to store data from your IoT sensors. Define the necessary attributes based on the data your sensors are sending.

[DynamoDB Documentation](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GettingStartedDynamoDB.html)

![image](https://github.com/eg4301/Agritech/assets/50872679/3a82916b-90d4-496b-acfd-440c08832064)
Click on Create Table 
Input your table name and customize the configuration as per your needs, for this setup, we can leave it in the default configuration
Set up the Partition key and Sort key based on the parameters (e.g. timestamp, MAC address)
Important Note: the API gateway later requires the sort key to sort the entries
![image](https://github.com/eg4301/Agritech/assets/50872679/e2e0e29e-f03d-42b8-a147-29f703b8aed2)


### 3. Lambda Function
Set up a Lambda function to process incoming data from IoT Core and insert it into the DynamoDB table. Attach the Lambda function to the IoT Core rule. Setup DynamoDB Streams to transmit new images as the trigger and send them to opensearch domain.

[AWS Lambda Documentation](https://docs.aws.amazon.com/lambda/latest/dg/getting-started.html)

![image](https://github.com/eg4301/Agritech/assets/50872679/5b2c5556-2ae2-4cdd-a2b2-74f2c84b1261)


### 4. OpenSearch Domain



### 5. OpenSearch Dashboard

### 6. Test the Setup
Verify that your IoT sensors are sending data to AWS IoT Core, and that the data is being stored in the DynamoDB table. Use AWS CloudWatch and DynamoDB Console for monitoring.

