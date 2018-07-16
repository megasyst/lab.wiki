`Subscription URL` is used to initialize the subscription (or unsubscription) process. You redirect the Subscriber to this URL, the process starts, we [redirect](Callback-from-Subscription-process) the Subscriber back to your `Callback URL`.

**Subscription URL format:** 

`https://api.mobik.info/subscribe?project=...&msisdn=...&your_parameter1=...`

**Parameters:**
* **callback** - custom callback URL (not required)
* **msisdn** - phone number of the Subscriber (usually not required if the Subscriber browse the service from him mobile provider's network)
* **project** - string identifier configured for your service (required)
* **pin** - PIN-code (required in the second confirmation phase only for `mode = pin`)

You can add any other parameters that we will add to the callback request.
For every project you can specify a special tracking parameter which will be provided in notification requests as **native_id**.

**Important**
* Megasyst recommends to secure your users's connections with HTTPS protocol.
Read more [about it](https://support.google.com/webmasters/answer/6073543?hl=en).