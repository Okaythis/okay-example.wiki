Every response and callback from the Okay service contains _status_:
```js
"status": {
    "code": <status code>,
    "message": "status message"
}
```

Here is the list of all possible codes:

|Code|Value|
|----|-----|
|-1  |INCOMPLETE|
|0   |SUCCESS|
|101 |ERROR|

When status code is `ERROR` the _message_ field has one of the following messages:

|Message|Description|
|-------|-----------|
|TenantInactive|Tenant is not active|
|TenantExpired|Trial period has expired|
|BadApplication|Cannot find App with the parameters within the request|
|BadLinkingCode|There are no linking records or more than one linking records with the linking code within the request|
|TenantLimitsNotDefined|There are no limits for the Tenant|
|TenantReachedLimits|Tenant exceeded limits for requested type of operation|
|BadTenantSession|There is an active Session for requested user already|
|TenantSessionNotFound|User Session is not found|
|UserNotLinked|Requested user is not linked|
|ProtocolError|Cannot decrypt the incoming request|
|NoUniqueLinkingCode|Cannot generate unique linking code in the specified time|
|NoPendingLinking|Multiple users are completing linking simultaneously on the same device|
|UnknownError|Unknown error|
