**Creating an SSL Certificate and PEM file**
> 1. SSL (Secure Sockets Layer)
> 2. CSR (Certificate Signing Request)
> 3. Push Notification delegate Methods didRegisterForRemoteNotificationsWithDeviceToken.



![push_notification](https://github.com/ShahzadaHussain/interviews/assets/17843670/fff0551d-ad4a-4364-9664-4d4305d9d3ac)

**What is a .p12 certificate?**
> File containing a digital certificate that uses `PKCS#12` (Public Key Cryptography Standard #12) encryption; used as a portable format for transferring personal private keys or other sensitive information; used by various security and encryption programs.

**Development Signing Certificate?**
> A `signing certificate` is the first requirement you need in order to be able to sign apps for installation on iOS devices. Specifically, you need a development certificate, which lets an individual install and run an app on a device.

**Distribution Certificate?**
> A `distribution certificate` identifies your team/organization within a `distribution provisioning` profile and allows you to submit your app to the `Apple App Store`. A `.p12` file contains the certificates Apple needs in order to build and publish apps.

**Push Notification payload Size?**
> In `iOS 8` and later, the maximum size allowed for a notification payload is 2 kilobytes; Apple Push Notification service refuses any notification that exceeds this limit. (Prior to iOS 8 and in OS X, the maximum payload size is 256 bytes.) As per the updated Apple docs the size is 4KB. APNs refuse notifications whose payload exceeds the maximum allowed size.

**What is SKU?**
>`SKU` stands for `Stock-keeping Unit`. It's more for inventory tracking purposes. The purpose of having a SKU is so that you can tie the app sales to whatever internal SKU number that your accounting is using.

**What is Remote Notification Attachment’s Limit?**
> We can send a video or image with push notification. But the `maximum payload is 4kb`. If you want to send high quality attachments, we should use `push Notification Service Extension`.

**Certificate creation process.**
> 1. Login to your developer account.
> 2. Go to Identifier Register your app id, with wildcard or explicit type.
> 3. Go to keychain authority and request a Certificate Sign Request.
> 4. Upload SRC to developer account and generate p.12 file.
> 5. Go to certificate create development or production.
> 6. Download development or production certificate.
> 7. Note: push notifications don’t work with `wildcard app IDs`. If you need to test `push notifications`, you need an explicit app ID (no *).

