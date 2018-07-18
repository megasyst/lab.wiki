The end user returns to your **Callback URL** with results of the subscription process and parameters that you have sent in the subscription request.

Common parameters is:
* **action = subscribe**
* **country** - country code in [ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) notation
* **id** - unique identifier of the order
* **mode** - method of confirmation (`click`, `pin`)
* **msisdn** - phone number
* **status** - results of the subscription process

Values of **state** field:
* **ALREADY_SUBSCRIBED** - end user already subscribed (you need give the content/service to him)
* **NOT_AVAILABLE** - the purchasing is not available for this end user
* **PIN_REJECTED** - PIN is wrong (the end user need to fill the **pin** parameter with a correct value for your subscription request)
* **PIN_WAITING** - no PIN (the end user need to fill the **pin** parameter with a correct value for your subscription request)
* **SUBSCRIPTION_ACCEPTED** - end user successfully subscribed via `mode=pin` (you need give the content/service to him)
* **SUBSCRIPTION_REJECTED** - try of subscription was rejected (anyway you can try again later)
* **SUBSCRIPTION_WAITING** - end user successfully subscribed via `mode=click` (you need give the content/service to him)
* **SUSPECTED_USER** - suspected end user
* **TOO_FREQUENTLY** - filtered end user clicks by a frequency
* **UNKNOWN_ERROR** - unknown error
* **UNKNOWN_MSISDN** - no phone number or it's wrong (you need add the **msisdn** parameter to your subscription request)
* **UNKNOWN_PROJECT** - no project name or it's wrong (you need add the **project** parameter to your subscription request)
* **UNKNOWN_USER** - unrecognized end user (we can't recognize a method for making a subscription by a MSISDN/IP of end user)

**!!!** Anyway for billing purposes we recommend to use only the state from asynchronous [notifications](Asynchronous-notifications-about-payments-and-actions-of-subscribers)