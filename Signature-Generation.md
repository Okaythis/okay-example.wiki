Every request and callback contains the `signature` field. Its value is based on the _secret token_ that is set on the Okay website on the _Tenant Settings_ page and data in transferring object. As this token is known by you and Okay server only both servers can be sure that request is received from trusted sender.

### Java developers note
You can use `com.protectoria.gateway.tenant.signature.SignatureService` that is shipped with `multi-tenant-gateway-client` artifact to generate signatures. Use an example from [OkayRestClient](https://github.com/Okaythis/okay-example/blob/ff3092ddeba55812b647d8fca3ea2e4e5d5e772f/src/main/java/com/protectoria/okay/example/client/OkayRestClient.java#L48).

### Structure
To create signature concatenate all fields from request, response or callback and _secret token_. Then get its _binary_ hash using `SHA-256` algorithm. After that encode _binary_ data with `Base64` encoding. 

### Link User Request
`BASE64[SHA256(tenantId | userExternalId | secret)]`

For example, if your `tenantId` is `10000`, `userExternalId` is `U12` and `secret` is `hollywood` you need to calculate the value of `BASE64[SHA256('10000U12hollywood')]`. This would be `2ZCK7nx/Gz2qvFlo/vPLk1H37H6g/IobIOgEJAOvQks=`

### Authenticate User (Authorize User Action) Request
`BASE64[SHA256(tenantId | userExternalId | guiHeader | guiText | type | secret)]`

### Check Authentication (Authorization) Status Request
`BASE64[SHA256(tenantId | sessionExternalId | secret)]`

### Link User Callback
`BASE64[SHA256(userExternalId | status | type | secret)]`

For example, if `userExternalId` is `169U`, `status` is `ERROR`, `type` is always `101` and `secret` is `madonna` you need to calculate the value of `BASE64[SHA256('169UERROR101madonna')]`. This would be `7KqaxVN8vdS3VcJ4q83kQVP2wnzqoN+peI4ORXj7QP8=`

### Authentication (Authorization) Callback
`BASE64[SHA256(userExternalId | sessionExternalId | status | type | data | dataType | secret)]`

### Unlink User Callback
`BASE64[SHA256(userExternalId | status | type | secret)]`
