## [Prerequisites](/Okaythis/okay-example/wiki/Prerequisites)

## 1. Create an account
Before you start create a new Tenant (account for your service) at [Okay website](https://okaythis.com/signup).

### Complete registration
On the email address submitted in the registration form you will receive the instruction for setting password to accomplish registration.

## 2. Set your settings
Navigate to _Tenants_ page and click on <img src="https://github.com/FortAwesome/Font-Awesome/raw/master/svgs/solid/pencil-alt.svg" width="15"/> button to change settings. Fill in mandatory fields:
* _Name_ - mandatory but has no impact on functionality
* _Callback_ - must be filled with a URL that you will use to handle [callbacks](/Okaythis/okay-example/wiki/Okay-Server-Integration#callbacks) from Okay server
* _Token_ - alphanumeric sequence (aka secret) that is used to create [signatures](/Okaythis/okay-example/wiki/Signature-Generation) and validate requests. Keep it in secret

#### Know Your Tenant Id
To make any request you need to provide your Tenant id. You can obtain it from Okay Admin Panel:
1. login to [Okay Admin Panel](https://demostand.okaythis.com/pss-admin/)
1. go to [Tenants page](https://demostand.okaythis.com/multi-tenant-admin/tenants)
1. find a number in the first column in the row with your service name. That is your Tenant id

In all examples below put this number instead of `<your tenant id>`.

#### Know your secret
A secret is used to generate signature for every request. You entered it in _Token_ field.

## 3. Add Link User Workflow to Your Server
To integrate with Okay your server must be able to make requests and handle callbacks.

Linking end-user, starting authorization transaction and checking transaction status are triggered by your server only. Thus it need to be able to send [requests](/Okaythis/okay-example/wiki/Okay-Server-Integration#requests) of corresponding types: to link end-user send [ServerLinkUserRequest](/Okaythis/okay-example/wiki/Okay-Server-Integration#link-user), to authorize end-user action send [ServerAuthUserRequest](/Okaythis/okay-example/wiki/Okay-Server-Integration#authenticate-user-authorize-user-action), to check authorization status send [ServerAuthCheckUserRequest](/Okaythis/okay-example/wiki/Okay-Server-Integration#check-authentication-authorization-status).

#### Provide Unique Value Generator
Your server need to generate and store **unique** identifier for every end-user in order to differentiate between all your users. You can use any ASCII symbols to compose value, for example UUID. Use it in all requests instead of `"user unique identifier"`.

#### Create Link User Trigger
When a user wants to add your service to the Okay Application you need to send the `ServerLinkUserRequest`.
It has the following JSON structure
```
{
    "tenantId": <your tenant id>,
    "userExternalId": "user unique identifier",
    "signature": BASE64[SHA256(tenantId | userExternalId | secret)]
}
```
You need to send the following JSON to `https://demostand.okaythis.com/gateway/link` using `POST`.

First generate signature. For example, if your `tenantId` is `10000`, `userExternalId` is `U12` and `secret` is `hollywood` you need to calculate `BASE64[SHA256('10000U12hollywood')]` value. That is `'2ZCK7nx/Gz2qvFlo/vPLk1H37H6g/IobIOgEJAOvQks='`. If you have any take a look at [detailed explanation](/Okaythis/okay-example/wiki/Signature-Generation#structure).

After that create JSON with your data. In our example the result is
```
{
    "tenantId": 10000,
    "userExternalId": "U12",
    "signature": "2ZCK7nx/Gz2qvFlo/vPLk1H37H6g/IobIOgEJAOvQks="
}
```

Send creates JSON to the Okay server using `POST` method. Do not forget to add `Content-Type` header:
```
POST https://demostand.okaythis.com/gateway/link
Content-Type: application/json
{
    "tenantId": 10000,
    "userExternalId": "U12",
    "signature": "2ZCK7nx/Gz2qvFlo/vPLk1H37H6g/IobIOgEJAOvQks="
}
```
When your request is correct you'll get a response with the following body:
```
{
    "status": {
        "code": 0,
        "message": "OK"
    },
    "linkingCode": "unique short-living code",
    "linkingQrImg": "base64-encoded image of QR code"
}
```
This `linkingCode` need to be delivered to the end-user in order to accomplish _linking workflow_.

To proceed with _linking workflow_ switch to mobile application development.

## 4. Add Link User Workflow to Your Mobile Application

#### Install Okay Application
First install Okay application on your device: [Android](https://play.google.com/store/apps/details?id=com.protectoria.okaythis), [iOS](https://play.google.com/store/apps/details?id=com.protectoria.okaythis).
Start it and wait until application is initialized. At start-up application will be registered at Okay server. No other actions with this application is needed.

#### Call Okay Application
In your application call Okay application and pass `linkingCode` that you received in previous step, your service name that will be displayed on the screen and your `tenantId`.
That will show Okay application to the end-user and after they finish the flow the application will return the result back to your application.
_Note_ that this result just informs you whether an end-user clicked Ok or Cancel but not the Okay server result.

## 5. Add Link User Callback to Your Server
When an end-user clicks Ok or Cancel in Okay Application the result is sent to Okay server that links the user device with your user identifier. So in order to understand if Okay server accomplished linking your server need to wait for Link User Callback.

Okay server sends all callbacks to URL that you set in _Callback_ field on the second step. The data is sent in JSON format using HTTP `POST` method. The structure of the callback is the following:
```
{
    "type": 101,
    "userExternalId": "unique user identifier",
    "signature": BASE64[SHA256(userExternalId | status | type | secret)]
}
```
To avoid attacks make sure you check received signature. For example, if `userExternalId` is `169U`, `status` is `ERROR`, `type` is always `101` and `secret` is `madonna` you need to calculate `BASE64[SHA256('169UERROR101madonna')]` value. That is `7KqaxVN8vdS3VcJ4q83kQVP2wnzqoN+peI4ORXj7QP8=`.

## 6. Add Authenticate User (Authorize User Action) Workflow to Your Server

