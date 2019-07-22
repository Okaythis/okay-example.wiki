## Create an account
Before you start create a new Tenant (account for your service) at [Okay website](https://okaythis.com/signup).

### Complete registration
On the email address submitted in the registration form you will receive the instruction for setting password to accomplish registration.

## Set your settings
Navigate to _Tenants_ page and click on <img src="https://github.com/FortAwesome/Font-Awesome/raw/master/svgs/solid/pencil-alt.svg" width="15"/> button to change settings. Fill in mandatory fields:
* _Name_ - mandatory but has no impact on functionality
* _Callback_ - must be filled with a URL that can handle [callbacks](/Okaythis/okay-example/wiki/Okay-Server-Integration#callbacks) from Okay server
* _Token_ - alpha-numeric sequence that is used to create [signatures](/Okaythis/okay-example/wiki/Signature-Generation) and validate requests. Keep it in secret

## Integrate Okay server
To integrate with Okay your server must be able to make requests and handle callbacks. Their structure is described on [Okay Server Integration](/Okaythis/okay-example/wiki/Okay-Server-Integration) page. Also consider exploring example implementation in this repo.

### Create Server application
Create new Spring-based application and add [Okay dependencies](/Okaythis/okay-example/wiki/Maven-Artifacts-Repository). You should end up with the following [pom.xml](/Okaythis/okay-example/blob/master/pom.xml).

### Create REST Client for your mobile application
Use Spring's `org.springframework.web.client.RestOperations` and Okay's `com.protectoria.gateway.tenant.signature.SignatureService` to create REST Client like in [this example](/Okaythis/okay-example/blob/master/src/main/java/com/protectoria/okay/example/client/OkayRestClient.java).

### Create REST callback handler for Okay Server callbacks
Create controller using Spring's `org.springframework.web.bind.annotation.RestController` annotation. The result should look like [this](/Okaythis/okay-example/blob/master/src/main/java/com/protectoria/okay/example/server/OkayCallbackController.java).

### Create application runner
Create Spring application runner ([example](/Okaythis/okay-example/blob/master/src/main/java/com/protectoria/okay/example/CommandLineApplication.java)). Also you might need [Jackson's serializers](/Okaythis/okay-example/tree/master/src/main/java/com/protectoria/okay/example/jackson) to parse JSON.

At this step your server-side integration is finished. Proceed with mobile application development.

## Integrate mobile application
Use our SDK for [iOS](/Okaythis/PSACommonIOS) and [Android](/Okaythis/okay-sdk-android) mobile platforms to integrate with Okay server. Follow the instructions on this [wiki](/Okaythis/okay-sdk-android/wiki).
