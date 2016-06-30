# Client configuration in Android devices

This software totally depends on have the client installed on an Android device, **so you must to install the software in your android**, you can do it from the [download page](http://smssync.ushahidi.com/download/).

**Important:** With the installation of this software you should give the privileges to your device to receive the SMS messages, this means that the default client in your Android will be disabled.

**Using this configuration in the client depends on a previous installed and hosted service of the SMS Care app.**

Now we're going to describe the settings you must have in your phone to be used as SMS gateway with this app.

## 1. Add an integration

In the main menu choose the `Integrations` options, in this screen you're able to add a custom web service.

![](http://sms-care.makingdevs.com.s3.amazonaws.com/step1.jpg)

![](http://sms-care.makingdevs.com.s3.amazonaws.com/step2.jpg)

You choose an identifier and the endpoint where is hosted the service, you can include a secret phrase.

![](http://sms-care.makingdevs.com.s3.amazonaws.com/step3.jpg)

Above this configuration make sure the HTTP Method is _POST_ and the data format is _URLEncoded_.

![](http://sms-care.makingdevs.com.s3.amazonaws.com/step4.jpg)

Finally, you can test the integration and add it with the current info.

## 2. Configure the reply from the device

In the same way, in the _Settings_ > _Message_ section you should enable the option _Get Reply from Server_, this is important because when the hosted service responds back the device is going to respond through a SMS.

![](http://sms-care.makingdevs.com.s3.amazonaws.com/step5.jpg)

## 3. Identify your device

To know what device is transmitting the message we recommend to identify the device in the _Settings - General_ section. Put the name of the device and a unique ID.

![](http://sms-care.makingdevs.com.s3.amazonaws.com/step6.jpg)

## 4. Start SMSsync service

This option is reachable from the main screen where you are receiving the messages or the integrations section.

We recommend you make a double check to verify that is enabled.