These are all the session types (transactions) that can be requested:

|Code|Value|Description|
|----|-----|-----------|
|101 |AUTH_OK|An end-user is asked to accept or deny request by pressing OK or CANCEL button in a mobile application. Simple scenario with YES/NO possible answers.|
|102 |AUTH_PIN|An end-user is asked to enter PIN in a mobile application input field. Also an end-user can CANCEL the request.|
|103 |AUTH_PIN_TAN|An end-user is asked to enter PIN in a mobile application input field. Then the user need to wait for the call and enter the numbers that the voice is prompted. Answer CANCEL is possible at any step.|
|105 |AUTH_BIOMETRIC_OK|An end-user is asked to identify themselves using biometric solution of their smartphone. When the biometric identification is not supported or disabled the `AUTH_PIN` is executed instead.|
|111 |GET_PAYMENT_CARD|An end-user is asked to enter bank card data to process with transaction.|