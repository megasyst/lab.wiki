The end user returns to your **Callback URL** with results of the purchase process and parameters that you have sent in the purchase request.

Common parameters is:
* **country** - country code in [ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) notation
* **id** - unique identifier of the order
* **mode** - method of confirmation (`click`, `pin`)
* **msisdn** - phone number
* **state** - results of the purchase process

Values of **state** field:
* **ACCEPTED** - end user successfully paid via `mode=pin` (you need give the content/service to him)
* **NOT_AVAILABLE** - the purchasing is not available for this end user
* **PIN_REJECTED** - PIN is wrong (the end user need to fill the **pin** parameter with a correct value for your purchase request)
* **PIN_WAITING** - no PIN (the end user need to fill the **pin** parameter with a correct value for your purchase request)
* **REJECTED** - try of purchasing was rejected (anyway you can try again later)
* **UNKNOWN_ERROR** - unknown error
* **UNKNOWN_MSISDN** - no phone number or it's wrong (you need add the **msisdn** parameter to your purchase request)
* **UNKNOWN_PROJECT** - no project name or it's wrong (you need add the **project** parameter to your purchase request)
* **UNKNOWN_USER** - unrecognized end user (we can't recognize a method for making a purchase by a MSISDN/IP of end user)
* **WAITING** - end user successfully paid via `mode=click` (you need give the content/service to him)

**!!!** Anyway for billing purposes we recommend to use only the state from asynchronous [notifications](Asynchronous-notifications-about-payments-and-actions-of-subscribers)