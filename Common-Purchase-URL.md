`Purchase URL` is used to initialize the purchasing process. You redirect the Subscriber to this URL, the process starts, we [redirect](Callback-from-OTP-process) the Subscriber back to your `Callback URL`.

**Purchase URL format:** 

`89.111.58.81/buy?project=...&msisdn=...&your_parameter1=...`

**Required parameters:**
* **callback** - custom callback URL (not required)
* **project**, string identifier configured for your service
* **msisdn**, phone number of the Subscriber (usually not required if the Subscriber browse the service from him mobile provider's network)
* **pin**, PIN-code (required in the second confirmation phase only for `mode = pin`)

You can add any other parameters that we will add to the callback request.
For every project you can specify one parameter that we also will send in notification requests as **native_id**.
