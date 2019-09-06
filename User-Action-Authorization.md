When an end user is [linked](/Okaythis/okay-example/wiki/End-User-Linking), they can use the mobile application to authorize any action that your service provides.

For example, your service protects the end users with two-factor authentication (2FA). That flow might look like the diagram below (*an Action* in the diagram is *login* for this case).

![UML Diagram](http://www.plantuml.com/plantuml/svg/fLLHRzD037w_Ns5rRn5htX62JHj24q8WEXxGDbNNn6rFJUnmvspitnDVabsZ50s9Lz_dp_u-syb54EkbhIjZR2jCRRr13uiikpixUyYoHHSkX3ty2EXDqq5TuHfB0ekVt7fOeNzq1Ix01hX5wXw6o1JxzM2VONNz-Pxot97Wpbl14Xm9vxa68zaNthWAuR9fAbTOSTmzH6PDNvM7EUUalWR6wiPemt3-VjeLl8MhZliGjEOtz5lsDLY2owAlPim4hldAch9NwXQ8jnHip86E0cIFq0RqogfOz9UjxBM3x_YhnI0Typ7F-Opt4nAg9m7iFMLPm10wye-_1JtPwgRCiYd1NDV9f5CDXOOfu4cj2b2HUtxg7QhG1dm3jcayFs8_AXNR-mLjSBI3Psvz_rJt0xJ70pHckLmQCumGtftVdMsg5Xzc5jnGtpTqjOGBhkwfuBfkQQ0on89GuLRCxHx1ZV0fQ8FoX4Xn9EFMWQNo9M32KD45sBkoH8Ajvpg-b_Y85JVeW-5jr0LpIGQfr5QIfb7ItC1hLfRHFqZMVUYCYU2KEx1DLbHZUGxi8S-lB1LOTNd_R-LhhQVIlUdUxVO2l8sWw7wD8TYTJg5KJWoTDYimhVBaP9y6CVYkcAP2FV_uJWpeFVkmD3UYGrclYMMz7WPIEDrfO4hcfGd4rNhjCAAmM2hBz4Ydzs6B0Xl1SdBJ_tXBLxQgDhOug4sJtIo61-Z2Rkimn5qQ7J3Hgl6RCIv7UIHG5_O5vJpuuMZLdcYVioHHaud4_IVLYPeiucWNaaKJEqxvSyr7bUVmj9QtgJyNqXZJBisNw2yf-bMuG2hrj_C7)

You do not have to provide an end users web interface. For example, you might want to protect a payment from your mobile application. That flow might look like the diagram below (*an Action* in the diagram is *payment* for this case).

![UML Diagram](http://www.plantuml.com/plantuml/svg/hLN1Rjim3BthAuZqPg3HVHYw5kqm5CEmOUaEGri4Yit4GcpIa-XstTVFTEGuHb9qXnqZFJu-FJuwbr5SaBQkZ76jCBNr2WFCikp-xEmnosRTSIuSu4V4O9eEwdFVE1AO_UGsm1TU-GhXgcagdplnJ0zaxREN4Zm9Re8JBE3hrht0ukQpjJDmiV-vABOdw1OOddoEFUeEoP6aaobM2IPOFHYGngXMEByO-i0xkExKRQDA-uPXpQ46Ht2LgrvhZKb0hPbqxIg_uw_M1op0jL9oy7_I8piIa18JYJ7JkjHyf5ceoo31KNHz1Gm4RSIWmXIBuQhhelArBKRfn1tod1_nVa92zJY2Uw0iYnYZP_huMp2GgswBB9iI73_mPD4fGR5XYgXspUVpqRFtv_Tdgwh5noDjjxGZX2QmSCxL0-LSrosbf1XYGQXmBUQkHF03V0fQeJmZadgrpn4uAlO79gQEFaBfYm89re7h_hx09woumH0Dh-558rRl4kl6n1gaGgMCRngUTD77NiTNydCVdnjM5gqE_8G72VXWRSfTgZqTFpsp5ZY0jTUESgoi_HzMlYqzjTwP7loc5E1r3-hThp56jz4f5Cg94QHq0jCkkjVZ89BlYcagr3tlxua1G-0Gv-PMT2ZB9R4ibsaWkTUm0LCoRpe1ZTPRYLNDkrPPfjip3QxBSsm4Yyco_MF8hrrLhLo-LPicsSpJ1H2BNtkCVPO61unQjL_c8Hp5mGCri7kK3n3IDgazlNtUaVHlCagSlfrUr6GHJviuMfJiUDsV6pxeV0mVOtatwlDn7EEOfUCGlLAYNuLBf4B_H_u2)

#### What is a "sessionExternalId"?
`sessionExternalId` is an unique identifier of an action that must be authorized before being performed.
Your server receives it when it makes an `ServerAuthUserRequest`. On this request the Okay service starts a transaction  (aka session) with that identifier. It should be preserved at least until the callback is received or the session is expired. A callback for authorization contains a `sessionExternalId` that you will use to determine what action this callback relates to.

#### How do I know the session is expired?
Your service can send `ServerAuthCheckUserRequest` with `sessionExternalId` to check the status of a transaction (session). The Okay service will respond with the `ServerAuthCheckUserResponse` that contains the `status` field. The status `{code: 0, message: "Timeout"}` indicates that this session has expired.

#### What is integrity settings?
On every transaction the Okay SDK collects some information about the mobile phone's state that might distort details of the transaction that the end user accepts. These are overlays (they might pop-up in front of the application screen and hide protected data, for example, amount of money in payments), secure storage break-in, watermark, etc. These checks are sent to the Okay service to check the integrity of a transaction. If a reset threshold is set in your account settings is higher than detected integrity failures, the transaction counts as authentic.

To change the integrity settings, select *Settings* -> *Integrity Settings* in the Okay Admin Panel.