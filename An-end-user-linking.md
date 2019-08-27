![UML Diagram](http://www.plantuml.com/plantuml/svg/XLHBRzim3BxhLn3fPJEG-5uC1Ogq68fjADfq68Qc1yLYOYqovKboiW3zyQFygEqws7opHF9xa9IiWgMgsA23MP8yNroy9CbCYA23GRWcG5BpolEjqRJNj1D2Pi4w-CvdefGkw4oNaWBCVjhAmGhTGMS8C0FfuGc9hzgpCz7Vx4P7cB8qEfD1MmB-rlJXg4CEztjvWjNDbuzrhVYtKljnbIQanUp3Ma0X8akONus9m2Ki6M_lrvIcIqk4MO1WmJVNQIh4E7v-fi9d97Goe0UvfYI95jt-2UX8cZkL989iG71wbmTnUq1tWjf4kuLJ5Dv2YQBo0N9vG91GaVvT8Omh2VO_bXAlhwyJMbT3jSpf4Ra05vHTio2p2c7BxGfvKpbAZWdeld98jATDOjN3OlD9yNU2MuGb0x3QKUhKh7VXvqZuqfAFtfyNMZVo4bQvFVef_C3iUseSFk86lEPZ_eDCal2SoixCd3pEO90Ex8xIlZJo92GyFCvhptGXT-oSimKFP9gsyG_khjYbAS1Me-bx8nQBHJThpnSRK-7BLJUles6xLeef41xxMLkpKCLRnWttTPV-eMsuZYofoUgx7HD48QcInfoYhCh76P1mtuhodCHDx7bt73zrj2TTlwDc4g5qDjZCcZLbjYXuLfjz7T9xocM0qIre3xbM2gcsKYWyeB5bbDfjGj4y0R9_0XPS24_mAwu68Qguce4HTeD7YDbaw3regZthNegfihuVxGHT3-sF_2JJKsqB_pF6TOdwQOBfnaCi5lcXcixtabkoaTcUvxispE0s-eNSnkO2-5ZpLFdQ5T7n2z7IwWtstTlm1hY07pasLdIRlvNQU16641pEAAoTmfjHVm40)

The purpose of the linking is to create a connection between a user account on your service and your application on an end user phone. After this connection is established you can trigger any transaction in your mobile application using only `userExternalId`.

### What is a "userExternalId"?
`userExternalId` is a _unique_ identifier of any user registered in your service. Since your service stores end users in a way that is best for your needs we provide a way to identify them without breaking that structure. You should assign a _unique_ string to every user and use it in a communication with the Okay service. You can use a UUID, a database sequence, or any other source of _unique_ values.

### What is a "linkingCode"?
A linking code (or `linkingCode` in a request body) is a random sequence of numbers that identifies end users requested work with your service. A linking code expires in a few hours and later might be used to identify other end user.

A linking code from the moment of issue to the expiration or linking accomplishment must be treated as secure data since. Make sure you deliver it using trusted channel.

### What is callback?
A callback is a request from the Okay service to your service. It notifies your back-end that operation is completed successfully. When operation is failed no callback is sent.
