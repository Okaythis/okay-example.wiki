To start using the Okay Application, your server should [be integrated with the Okay Server using a REST interface](/Okaythis/okay-example/wiki/Step-by-Step-Guide). 

Your server needs to support three types of requests and three types of callbacks. A request to link a new user, authenticate them, or check authentication status. Your server must listen to three types of callbacks to receive notifications when user has finished linking, responding to authentication request, or removed your service from the list of supported services.

### Before You Start
If you use Java to implement you server, there is the maven repository with all required artifacts. Please follow the [Maven Artifacts Repository](/Okaythis/okay-example/wiki/Maven-Artifacts-Repository) page to get them.

# Requests
### Link User
When a user wants to add your service to the Okay Application, you need to send the `ServerLinkUserRequest`:
```
POST /gateway/link
Content-Type: application/json
{
    "tenantId": <your tenant id>,
    "userExternalId": "user unique identifier",
    "signature": "request signature"
}
```
You can see a detailed explanation of the signature generation algorithm at the [Signature Generation](/Okaythis/okay-example/wiki/Signature-Generation) page.

The Okay server responds with the `ServerLinkUserResponse`:
```
{
    "status": {
        "code": <status code>,
        "message": "status message"
    },
    "linkingCode": "unique short-living code",
    "linkingQrImg": "base64-encoded image of QR code"
}
```
An end user needs the `linkingCode` to accomplish linking.

When you receive a response from the Okay service, check if it was successful by examining the `status` object. All possible codes are listed on the [Server Response Status Codes](/Okaythis/okay-example/wiki/Server-Response-Status-Codes) page.

The purpose of the linking is explained [here](/Okaythis/okay-example/wiki/End-User-Linking).

### Authenticate User (Authorize User Action)
To authenticate a user or authorize a user action send `ServerAuthUserRequest`:
```
POST /gateway/auth
Content-Type: application/json
{
    "tenantId": <your tenant id>,
    "userExternalId": "user unique identifier",
    "type": <authorization type>,
    "authParams": {
        "guiText": "message that is shown in the Okay application",
        "guiHeader": "header of the message that is shown in the Okay application"
    },
    "signature": "request signature"
}
```
All possible codes of _type_ are listed on the [Session Types](/Okaythis/okay-example/wiki/Session-Types) page.
The Okay server will respond with `ServerAuthUserResponse`:
```
{
    "status": {
        "code": <status code>,
        "message": "status message"
    },
    "sessionExternalId": "unique session identifier"
}
```
`sessionExternalId` can be used to check status of this request.

Detailed explanation is [here](/Okaythis/okay-example/wiki/User-Action-Authorization).

### Check Authentication (Authorization) Status
Once the _ServerAuthUserResponse_ is received, send `ServerAuthCheckUserRequest` to check the end user's answer:
```
POST /gateway/check
Content-Type: application/json
{
    "tenantId": <your tenant id>,
    "sessionExternalId": "user unique identifier",
    "type": "authorization type",
    "authParams": {
        "guiText": "message that is shown in the Okay application",
        "guiHeader": "header of the message that is shown in the Okay application"
    },
    "signature": "request signature"
}
```
**Note:** Check statuses in periodically increasing intervals to avoid DoS of the Okay service.

The Okay server will respond with `ServerAuthCheckUserResponse`:
```
{
    "status": {
        "code": <status code>,
        "message": "status message"
    },
    "authResult": {
        "dataType": <result data type code>,
        "data": "user response"
    }
}
```
Check out the [AuthData Types](/Okaythis/okay-example/wiki/AuthData-Types) page to see all available values for the `dataType`.

A detailed explanation can be found [here](/Okaythis/okay-example/wiki/Check-Authentication-(Authorization)-Status).

# Callbacks
Some actions might take the user awhile to accomplish. To prevent long lasting requests and overloading the Okay server with an enormous amount of [Check Requests](#Check-Authentication-Authorization-Status), the Okay server sends callbacks when a long lasting action is completed.
The target URI should be configured with the Okay website on the _Tenant Settings_ page.

**Note:** Every callback has a `signature` value. Check it to make sure the request has been received by the Okay service.

### Link User Callback
When an end user completes linking, the Okay server will send `ServerLinkUserCallback`:
```
{
    "status": {
        "code": <status code>,
        "message": "status message"
    },
    "type": 101,
    "userExternalId": "unique user identifier",
    "signature": "callback signature"
}
```
Check the _Callback Types_ page for all available values of `type`.

### Authentication (Authorization) Callback
The `ServerAuthUserCallback` is sent when the response from the Okay mobile application is received.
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
    "signature": "callback signature"
}
```
The `authResult` has the same structure as the [ServerAuthCheckUserResponse](#Check-Authentication-Authorization-Status).

### Unlink User Callback
When an end user removes your service from the list of connected services on the Okay application, the `ServerUnlinkUserCallback` will be sent:
```
{
    "status": {
        "code": <status code>,
        "message": "status message"
    },
    "type": 103,
    "userExternalId": "unique user identifier",
    "signature": "callback signature"
}
```
