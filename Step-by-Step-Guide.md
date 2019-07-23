## [Prerequisites](/Okaythis/okay-example/wiki/Prerequisites)

## 1. Create an account
Before you start create a new Tenant (account for your service) at [Okay website](https://okaythis.com/signup).

### Complete registration
On the email address submitted in the registration form you will receive the instruction for setting password to accomplish registration.

## 2. Set your settings
Navigate to _Tenants_ page and click on <img src="https://github.com/FortAwesome/Font-Awesome/raw/master/svgs/solid/pencil-alt.svg" width="15"/> button to change settings. Fill in mandatory fields:
* _Name_ - mandatory but has no impact on functionality
* _Callback_ - must be filled with a URL that you will use to handle [callbacks](/Okaythis/okay-example/wiki/Okay-Server-Integration#callbacks) from Okay server
* _Token_ - alpha-numeric sequence (aka secret) that is used to create [signatures](/Okaythis/okay-example/wiki/Signature-Generation) and validate requests. Keep it in secret

## 3. Integrate your server with Okay server
To integrate with Okay your server must be able to make requests and handle callbacks.

#### Know Your Tenant Id
To make any request you need to provide your Tenant id. You can obtain it from Okay Admin Panel:
1. login to [Okay Admin Panel](https://demostand.okaythis.com/pss-admin/)
1. go to [Tenants page](https://demostand.okaythis.com/multi-tenant-admin/tenants)
1. find a number in the first column in the row with your service name. That is your Tenant id

In all examples below put this number instead of `<your tenant id>`.

#### Provide Unique Value Generator
Your server need to generate and store **unique** identifier for every end-user in order to differentiate between all your users. You can use any alpha-numeric symbols to compose value, for example UUID. Use it value in all requests instead of `"user unique identifier"`.

#### Know your secret
A secret is used to generate signature for every request. You entered it in _Token_ field on previous step.

#### Create Actions Triggers
Linking end-user, starting authorization transaction and checking transaction status are triggered by your server only. Thus it need to be able to send [requests](/Okaythis/okay-example/wiki/Okay-Server-Integration#requests) of corresponding types: to link end-user send [ServerLinkUserRequest](/Okaythis/okay-example/wiki/Okay-Server-Integration#link-user), to authorize end-user action send [ServerAuthUserRequest](/Okaythis/okay-example/wiki/Okay-Server-Integration#authenticate-user-authorize-user-action), to check authorization status send [ServerAuthCheckUserRequest](/Okaythis/okay-example/wiki/Okay-Server-Integration#check-authentication-authorization-status).

Start with [Linking User](/Okaythis/okay-example/wiki/Okay-Server-Integration#link-user).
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

Implement the rest of requests from [this page](/Okaythis/okay-example/wiki/Okay-Server-Integration#requests).

#### Implement callback listeners
Since some user actions are long-lasting Okay server uses callbacks to inform integrated services about requests results. When an end-user accomplishes linking the [ServerLinkUserCallback](/Okaythis/okay-example/wiki/Okay-Server-Integration#link-user-callback) is sent; [ServerAuthUserCallback](/Okaythis/okay-example/wiki/Okay-Server-Integration#authentication-authorization-callback) is sent when an end-user finishes authorization transaction; when an end-user removes your service from their list [ServerUnlinkUserCallback](/Okaythis/okay-example/wiki/Okay-Server-Integration#unlink-user-callback) is sent.

Start with [Link User Callback](/Okaythis/okay-example/wiki/Okay-Server-Integration#link-user-callback). If your server uses Java your implementation might look like this
```java
@RestController
class OkayCallbackController {

    private final SignatureService signatureService = new HashingSignatureService(new Sha256HashingFunction());

    @RequestMapping
    public void handleServerCallback(@RequestBody ServerCallback callback) {
        final String token = "my-super-secret-token";

        if (callback.getType() == CallbackType.AUTH) {
            final ServerAuthUserCallback serverAuthUserCallback = (ServerAuthUserCallback) callback;
            final String expectedSignature = signatureService.generate(serverAuthUserCallback, token);
            if (!expectedSignature.equals(callback.getSignature())) {
                throw new IllegalStateException("Wrong signature");
            }
            System.out.println("Auth callback status: " + callback.getStatus().getMessage());
        } else if (callback.getType() == CallbackType.LINKING) {
            final ServerLinkUserCallback serverLinkUserCallback = (ServerLinkUserCallback) callback;
            final String expectedSignature = signatureService.generate(serverLinkUserCallback, token);
            if (!expectedSignature.equals(callback.getSignature())) {
                throw new IllegalStateException("Wrong signature");
            }
            System.out.println("Linking callback status: " + callback.getStatus().getMessage());
        }
    }

}
```

At this step your server-side integration is finished. 
