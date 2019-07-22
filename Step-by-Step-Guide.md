### Create an account
Before you start create a new Tenant (account for your service) at [Okay website](https://okaythis.com/signup).

### Complete registration
On the email address submitted in the registration form you will receive the instruction for setting password to accomplish registration.

### Set your settings
Navigate to _Tenants_ page and click on <img src="https://github.com/FortAwesome/Font-Awesome/raw/master/svgs/solid/pencil-alt.svg" width="15"/> button to change settings. Fill in mandatory fields:
* _Name_ - mandatory but has no impact on functionality
* _Callback_ - must be filled with a URL that can handle [callbacks](/Okaythis/okay-example/wiki/Okay-Server-Integration#callbacks) from Okay server
* _Token_ - alpha-numeric sequence that is used to create [signatures](/Okaythis/okay-example/wiki/Signature-Generation) and validate requests. Keep it in secret

### Integrate Okay server
To integrate with Okay your server must be able to make requests and handle callbacks. Their structure is described on [Okay Server Integration](/Okaythis/okay-example/wiki/Okay-Server-Integration) page. Also consider exploring example implementation in this repo.

### Integrate mobile application
Use our SDK for [iOS](/Okaythis/PSACommonIOS) and [Android](/Okaythis/okay-sdk-android) mobile platforms to integrate with Okay server. Follow the instructions on this [wiki](/Okaythis/okay-sdk-android/wiki).
