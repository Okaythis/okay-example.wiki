## [Prerequisites](/Okaythis/okay-example/wiki/Prerequisites)

## 1. Create an Account
Before you can start, you will need to create a new Tenant.  This Tenant will be the account for your service.  You can create your Tenant at the [Okay website](https://demostand.okaythis.com/multi-tenant-admin/registration).

#### Complete the Registration
The email address used in your Tenant creation will receive instructions for completing the registration process.  This will include setting a password to the account.

It is advised that you first try to integrate your device to the Okay Service back-end.  You can do this using the Okay app on your device.  If you can see that the Okay app works for authentications and transaction verification, then the back-end is working correctly and you may switch to the SDK.

## 2. Change Your Settings
Next there are some mandatory fields we will need you to fill out in your account settings.  Navigate to _Tenants_ page and click on <img src="https://github.com/FortAwesome/Font-Awesome/raw/master/svgs/solid/pencil-alt.svg" width="15"/> button to alter your account settings. The fill in the following fields:
* _Name_ - While mandatory, this setting will have no impact on functionality.
* _Callback_ - This must be filled with the URL that you will be using to handle [callbacks](/Okaythis/okay-example/wiki/Okay-Server-Integration#callbacks) from the Okay Service.
* _Token_ - An alphanumeric sequence that is used to create [signatures](/Okaythis/okay-example/wiki/Signature-Generation) and validate requests. This should be kept a secret or you will compromise security.

#### Know Your Tenant ID
To make requests, you will need to provide your Tenant ID. You can obtain it from the Okay Admin Panel:
1. Login to the [Okay Admin Panel](https://demostand.okaythis.com/pss-admin/).
2. Go to the [Tenants page](https://demostand.okaythis.com/multi-tenant-admin/tenants).
3. Your Tenant ID will be the number in the first column in the row with your service name.

In all examples below use your actual Tenant ID Number instead of `<your tenant id>`.

#### Know Your Secret
The _Token_ you entered in your settings is also known as a Secret.  A secret is used to generate signatures for every request.

## 3. Add Link User Workflow to Your Server
To integrate with the Okay server you must be able to _make requests_ and _handle callbacks_.

Linking the end-user, starting an authorization transaction and checking transaction status are triggered by your back-end server only. Thus your back-end need to be able to send [requests](/Okaythis/okay-example/wiki/Okay-Server-Integration#requests) of the following types: to link end-user send [ServerLinkUserRequest](/Okaythis/okay-example/wiki/Okay-Server-Integration#link-user), to authorize end-user action send [ServerAuthUserRequest](/Okaythis/okay-example/wiki/Okay-Server-Integration#authenticate-user-authorize-user-action), to check authorization status send [ServerAuthCheckUserRequest](/Okaythis/okay-example/wiki/Okay-Server-Integration#check-authentication-authorization-status).

#### Provide a Unique Value Generator
Your server need to generate and store a **unique** identifier for every end-user in order to differentiate between all your users. You can use any ASCII symbols to compose this value, for example a UUID or a primary key in your database. Use this value in all requests instead of `"user unique identifier"` in the examples below.

#### Create Link User Trigger
User Linking is required to allow your server send requests to the users using the Okay service.

When a user wants to add your service to the Okay Application you need to send the `ServerLinkUserRequest`.

It has the following JSON structure
```
{
    "tenantId": <your tenant id>,
    "userExternalId": "user unique identifier",
    "signature": BASE64[SHA256(tenantId | userExternalId | secret)]
}
```
To use our demostand you need to send the following JSON to `https://demostand.okaythis.com/gateway/link` using `POST`.

First generate a signature. For example, if your `tenantId` is `10000`, `userExternalId` is `U12` and `secret` is `hollywood` you need to calculate the value of `BASE64[SHA256('10000U12hollywood')]`. This would be `2ZCK7nx/Gz2qvFlo/vPLk1H37H6g/IobIOgEJAOvQks=`. If you have any questions take a look at a [detailed explanation](/Okaythis/okay-example/wiki/Signature-Generation#structure).

After that create a JSON with your data. In our example the result is
```
{
    "tenantId": 10000,
    "userExternalId": "U12",
    "signature": "2ZCK7nx/Gz2qvFlo/vPLk1H37H6g/IobIOgEJAOvQks="
}
```

Send the JSON to the Okay service using the `POST` method. Do not forget to add the `Content-Type` header:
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
First install Okay application on your device: [Android](https://play.google.com/store/apps/details?id=com.protectoria.okaythis), [iOS](https://apps.apple.com/us/app/okay-this/id1445714228).
Start it and wait until application is initialized. At start-up application will be registered at the Okay service. No other actions with this application is needed.

#### Call Okay Application
In your application call Okay application and pass `linkingCode` that you received in previous step, your service name that will be displayed on the screen and your `tenantId`.
That will show Okay application to the end-user and after they finish the flow the application will return the result back to your application.
_Note_ that this result just informs you whether an end-user clicked Ok or Cancel but not the Okay service result.

## 5. Add Link User Callback to Your Server
When an end-user clicks Ok or Cancel in the Okay Application the result is sent to Okay service that links the user device with your user identifier. So in order to understand if the Okay service accomplished linking your server need to wait for Link User Callback.

The Okay service sends all callbacks to URL that you set in _Callback_ field on the second step. The data is sent in JSON format using HTTP `POST` method. The structure of the callback is the following:
```
{
    "status": {
        "code": <status code>,
        "message": "status message"
    },
    "type": 101,
    "userExternalId": "unique user identifier",
    "signature": BASE64[SHA256(userExternalId | status | type | secret)]
}
```
To avoid attacks make sure you check received signature. For example, if `userExternalId` is `169U`, `status` is `ERROR`, `type` is always `101` and `secret` is `madonna` you need to calculate the value of `BASE64[SHA256('169UERROR101madonna')]`. This would be `7KqaxVN8vdS3VcJ4q83kQVP2wnzqoN+peI4ORXj7QP8=`.

At this point the user linking scenario is finished.

## 6. Add Authorize User Action Workflow to Your Server
To authenticate a user or authorize a user action your server need to send `ServerAuthUserRequest` with the following structure:
```
{
    "tenantId": <your tenant id>,
    "userExternalId": "user unique identifier",
    "type": <authorization type code>,
    "authParams": {
        "guiText": "message that is shown in the Okay application",
        "guiHeader": "header of the message that is shown in the Okay application"
    },
    "signature": BASE64[SHA256(tenantId | userExternalId | guiHeader | guiText | type | secret)]
}
```
All possible codes of _type_ are listed on the [Session Types](/Okaythis/okay-example/wiki/Session-Types) page.

The _authParams_ contains text which an end-user see when request is received. 

First generate a signature. For example, if `tenantId` is 12000, `userExternalId` is `AATFR7851`, `type` is `101` (simple scenario with OK/Cancel buttons), `guiText` is `Have you requested authorization request?`, `guiHeader` is `Secure Service Request` and `secret` is `password` you need to calculate the value of `BASE64[SHA256('12000AATFR7851Secure Service RequestHave you requested authorization request?101password')]`. This would be `BBtE0ixMwgVZ2U0XZCBGpGffwfQgu4S0ler0Ia2kwHQ=`.

After that create a JSON with your data. In our example the result is
```
{
    "tenantId": 12000,
    "userExternalId": "AATFR7851",
    "type": 101,
    "authParams": {
        "guiText": "Have you requested authorization request?",
        "guiHeader": "Secure Service Request"
    },
    "signature": "BBtE0ixMwgVZ2U0XZCBGpGffwfQgu4S0ler0Ia2kwHQ="
}
```

To use our demostand you need to send that JSON to `https://demostand.okaythis.com/gateway/auth` using HTTP `POST` method. Do not forget to add the `Content-Type` header.
When your request is correct you'll get a response with the following body:
```
{
    "status": {
        "code": 0,
        "message": "Ok"
    },
    "sessionExternalId": "unique session identifier"
}
```
`sessionExternalId` can be used later to check status of this request.

## 7. Add Authorize User Action Workflow to Mobile Application
In this scenario the Okay Application handles requests form the Okay service. No implementation is required.

The end-user just follows instructions on mobile phone.

## 8. Add Authorize User Callback to Your Server
When an end-user accomplishes flow in the Okay Application the result is sent to the Okay service that transforms data and sends to your server. In order to receive the end-user answer your server must wait for Authorization Callback.

The Okay service sends all callbacks to URL that you set in _Callback_ field on the second step. The data is sent in JSON format using HTTP `POST` method. The structure of the callback is the following:
```
{
    "status": {
        "code": <status code>,
        "message": "status message"
    },
    "type": 102,
    "userExternalId": "unique user identifier",
    "sessionExternalId": "unique session identifier",
    "authResult": {
        "dataType": <result data type code>,
        "data": "user response"
    },
    "signature": BASE64[SHA256(userExternalId | sessionExternalId | status | type | data | dataType | secret)]
}
```
To avoid attacks make sure you check received signature.

Callbacks of this type contains an end-user answer in _authResult_ field. _dataType_ describes the type of data encrypted in the _data_ field. Navigate to [AuthData Types](/Okaythis/okay-example/wiki/AuthData-Types) page to see all available values for the _dataType_.

At this point the transaction is finished and your server has information that an end-user sent.

## 9. Additional Information

There additional request type that allows your server to check transaction status at the time of its execution. See 
[this page](/Okaythis/okay-example/wiki/Okay-Server-Integration#check-authentication-authorization-status) for more details.

To support cases when an end-user removes your service from their list add [Unlink User Callback](/Okaythis/okay-example/wiki/Okay-Server-Integration#unlink-user-callback) support.

If you want to use the SDK instead of the Okay app you can look at our guide.
