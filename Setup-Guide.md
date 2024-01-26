# Hardware

WIP  

# Software (AWS)

### Introduction
The software guide features a two-pronged approach - integrating IoT sensor data from AWS IoT core to a DynamoDB table, before subsequently indexing and displaying that data on AWS OpenSearch to build a fully customizable dashboard. The guide comprises of 5 sections - IoT Core, DynamoDB, Lambda Function, OpenSearch Domain and OpenSearch Dashboard.

You can also reference and modify the code used in our reference design under in the github for your own usage.

## Table of Contents
1. IOT Core
2. DynamoDB
3. Lamda Functions
4. Opensearch Domain
5. Dashboard Customization
6. Test the Setup


### 1. IOT Core
Follow the official documentation to create an AWS IoT Thing for each of your IoT sensors.

[AWS IOT Core Documentation](https://docs.aws.amazon.com/iot/latest/developerguide/iot-moisture-setup.html)

Define rules in IoT Core to route incoming messages from your sensors to the appropriate AWS services. Create a rule that directs messages to DynamoDB.

[IoT Core Rules Documentation](https://docs.aws.amazon.com/iot/latest/developerguide/iot-create-rule.html)

Configure your IoT sensors to communicate with AWS IoT Core. Update the firmware or settings on your sensors to publish data to the IoT topics you defined in the rules.

### 2. DynamoDB Table
Create a DynamoDB table to store data from your IoT sensors. Define the necessary attributes based on the data your sensors are sending.

[DynamoDB Documentation](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GettingStartedDynamoDB.html)

### 3. Lambda Function
Set up a Lambda function to process incoming data from IoT Core and insert it into the DynamoDB table. Attach the Lambda function to the IoT Core rule.

[AWS Lambda Documentation](https://docs.aws.amazon.com/lambda/latest/dg/getting-started.html)

### 4. Opensearch Domain

### 5. Opensearch Dashboard

### 6. Test the Setup
Verify that your IoT sensors are sending data to AWS IoT Core, and that the data is being stored in the DynamoDB table. Use AWS CloudWatch and DynamoDB Console for monitoring.

