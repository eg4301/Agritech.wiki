# Hardware

WIP  

# Software (AWS)

Setting up IoT Core for IoT Sensors and DynamoDB Table
Introduction
This guide outlines the steps to set up AWS IoT Core for IoT sensors and connect them to a DynamoDB table for data storage. Follow these instructions to seamlessly integrate your IoT devices with AWS services.

Table of Contents
1. [Create an AWS IoT Thing]
2. [Set Up IoT Core Rules]
3. [Configure IoT Sensors]
4. [Create a DynamoDB Table]
5. [Create Lambda Function]
6. [Test the Setup]

1. Create an AWS IoT Thing
Follow the official documentation to create an AWS IoT Thing for each of your IoT sensors.

Official AWS IoT Thing Documentation

2. Set Up IoT Core Rules
Define rules in IoT Core to route incoming messages from your sensors to the appropriate AWS services. Create a rule that directs messages to DynamoDB.

IoT Core Rules Documentation

3. Configure IoT Sensors
Configure your IoT sensors to communicate with AWS IoT Core. Update the firmware or settings on your sensors to publish data to the IoT topics you defined in the rules.

AWS IoT Core Device SDKs

4. Create a DynamoDB Table
Create a DynamoDB table to store data from your IoT sensors. Define the necessary attributes based on the data your sensors are sending.

Creating Tables and Loading Data for DynamoDB

5. Create Lambda Function
Set up a Lambda function to process incoming data from IoT Core and insert it into the DynamoDB table. Attach the Lambda function to the IoT Core rule.

AWS Lambda Documentation

6. Test the Setup
Verify that your IoT sensors are sending data to AWS IoT Core, and that the data is being stored in the DynamoDB table. Use AWS CloudWatch and DynamoDB Console for monitoring.

AWS CloudWatch Documentation
DynamoDB Console

Congratulations! You have successfully set up AWS IoT Core for your IoT sensors and connected them to a DynamoDB table. Monitor and manage your IoT data through the AWS Management Console. 