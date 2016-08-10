# The configuration for scheduling messages

The software now is able to send some scheduled messages, first you should have installed the SMSsync app, you can do it following the previous section: [client configuration](client_configuration).

After the installation, you only have to follow the next steps:

## 1. Enable SMS Delivery Report

Go to _Settings > General_ and then mark it as active:

![](http://sms-care.makingdevs.com.s3.amazonaws.com/step7.jpg)

### 1.1 Enable Auto Sync

SMS sync provides a way to synchronize with the server status, even tough, we think that is not sending correctly the response; anyway we are preventing this by activating the Auto Sync option, go to _Settings > Automation_ and enable it:

![](http://sms-care.makingdevs.com.s3.amazonaws.com/step8.jpg)

## 2. Enable Task Checking

This will cause a polling to check if the server has new messages to be sent, the schedule is totally manage by the app. Go to _Settings > Task_ and make sure is enable:

![](http://sms-care.makingdevs.com.s3.amazonaws.com/step9.jpg)

### 2.1 Set the frequency

Set a frequency for sending messages, we recommend every 12 hours.

![](http://sms-care.makingdevs.com.s3.amazonaws.com/step10.jpg)