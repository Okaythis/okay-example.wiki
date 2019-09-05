The purpose of linking is to create a connection between a user account on your service and your application on an end user's phone. After this connection is established, you can trigger any transaction in your mobile application using only `userExternalId`.

![UML Diagram](http://www.plantuml.com/plantuml/svg/VLHDRziy3BxhLn3fvNqD9BuFGz4WAuPY6ues7OQXwO6nw5YBJ7cId2n0V_maVpJs7FHeYNm-7f6-SHwjhqij1DRUS5rkoS8iIPwlhbwIP1QECsyiV7TaHHLALQOgP0-pdwQsi2PxK1dD01qy4OUBxkH2xJUpLPfWMLLQPUYLuGt_TrI-WFizdc3zwSl_4QVvMilz624UZjZYGSybH9G7y-kn1lW0gq2rTnjEqvLXfio3D-3QwpGLObm_lu3mcPWiUdA06qwIEZJV_l5a6VMTJ1B1nXDOjIkyk3sGFK6i09F3ANZkgKHPEmy57WWGQbQ_Qu8naY2M4KgylhvEP5rtRdjDZnG0d0S4hNYlU0UPaGIviU2B5ZbQZWraluQI64_N55mFmUPZyAdXZc4L299at3eDwv_oIo9SPTZ5x2yRZKK1Q5sOevlG3yE-vpRX8st1AK_n2p9auK8h8Cmi7cSmQ0TZGIfNQJm9X8V7UPEPAd57a5jJGffsrG_shjobAUIAzFbXn6Anw0Vj-MghQtgvxcTrD6bBAG61wNWUj0qZIo3sP5tpHEyOMp84odbynEYdxG8SMX4bSerQdwAdseLJGBZl7BdGn6JFkdkD7tlPaoU_utOCeRB6cype3MUcB6lkzdGexwb03wDRK0uA9ILnawEGT21jgcYrNuEoNNqyh_uY0D49ViMzO289te0F33kolLCHr6Ja72XkCkl_4bDdlR6tyLaEuu_wCCYJtHE-FyCjHFDRccvxX8hgI4v7UuLQRp7RfsaRbwRSHvEGTHSGZbMko3MPY5wTZu7MRwHZIl56k80V1RL1z4kVez9E-265Sf457B4_ntH3BECV_Yy0)

### What is a "userExternalId"?
`userExternalId` is a _unique_ identifier of any user registered in your service. Since your service stores end users in a way that is best for your needs, we provide a way to identify them without breaking that structure. You should assign a _unique_ string to every user and use it in communication with the Okay service. You can use a UUID, a database sequence, or any other source of _unique_ values.

### What is a "linkingCode"?
A linking code (or `linkingCode` in a request body) is a random sequence of numbers that identifies an end user's request to work with your service. A linking code expires in a few hours and later might be used to identify other end user.

A linking code from the moment of issue to the expiration or linking accomplishment, must be treated as secure data. Make sure you deliver it using trusted channel.

### What is Callback?
A callback is a request from the Okay service to your service. It notifies your back-end that operation is completed successfully. When operation is failed no callback is sent.
