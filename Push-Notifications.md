# Push Notifications

Notifications for ÉTSMobile are handled through a mix of the following services:

- [MonÉTS](https://portail.etsmtl.ca)
- [AWS Simple Notification Service (SNS)](https://aws.amazon.com/sns)
- [Firebase Cloud Messaging (FCM)](https://firebase.google.com/products/cloud-messaging)
- [Apple Push Notification Service (APNs)](https://developer.apple.com/library/archive/documentation/NetworkingInternet/Conceptual/RemoteNotificationsPG/APNSOverview.html)

"Insert base image here".

At it's most basic form, MonÉTS acts as a portal for the various services for the students in ÉTS. Students can receive notifications as well from this service. To do so, when a notification is received in MonÉTS, the service saves it in it's web application but also sends it through AWS SNS. SNS then sends the message to the user's device based on it's platform. 

## Why using AWS SNS

Historically, ÉTSMobile was developped on iOS, Android and Windows Phone. Since handling notifications for 3 different platforms would prove itself difficult since each platforms has it's caveats, it was easier at the time to consider a unified solution that could send a message to the required platform. Even though Windows Phone is no longer developped and solutions like FCM can work on iOS/Android, since ÉTS's system is using SNS internally, if it's not broken, don't fix it!

## Registration flow

This feature is nice in theory but how can we get this working on a given device? It can get a bit difficult to understand at first so below is a high level view explaining the registration flow for Android using FCM. We're assuming that the same process could be applicated to iOS using both APNs and FCM as well.

"Insert Android Registration flow image here"

