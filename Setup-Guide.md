# Hardware

WIP  

# Software (AWS)

### Introduction
Building an end-to-end solution for IoT sensing broadly features 2 steps
1. Integrating IoT sensor data from a broker to an online database
2. Displaying data from the online database on a Dashboard 

These steps can be achieved by utilising five AWS services: IoT Core for device communication, DynamoDB for data storage, Lambda for serverless computation, OpenSearch Domain for search indexing, and OpenSearch Dashboard for data visualisation. The corresponding codes associated with these steps can be found under the Github repository [here] (../blob/main/Diagrams/Ref%20design)

You can also reference and modify the code used in our reference design under GitHub for your own usage.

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

### 4. OpenSearch Domain



### 5. OpenSearch Dashboard

### 6. Test the Setup
Verify that your IoT sensors are sending data to AWS IoT Core, and that the data is being stored in the DynamoDB table. Use AWS CloudWatch and DynamoDB Console for monitoring.

