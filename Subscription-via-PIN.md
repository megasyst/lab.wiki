**Common algorithm with an agreement page on a mobile provider's side:**
* Subscriber sees instructions for subscription and unsubscription, and service agreement on your landing page
* Subscriber fills the MSISDN (if this needed for him IP range) and clicks the submit button
* you [redirect](Common-Subscription-URL) him to our common `Subscription URL` with `msisdn` and `project` parameters
* Subscriber sees instructions for subscription and unsubscription, and service agreement on mobile provider's confirmation page
* Subscriber clicks the submit button (or make another action) that approves him decision and the mobile provider sends him a message with PIN-code
* We [redirect](Callback-from-Subscription-process) him to your `Callback URL` with `state = PIN_WAITING`
* Subscriber fills the PIN-code on your page and clicks the submit button
* you [redirect](Common-Subscription-URL) him to our common `Subscription URL` with `msisdn`, `project` and `pin` parameters
* mobile provider approves or rejects him PIN and we [redirect](Callback-from-Subscription-process) the Subscriber to your `Callback URL` with `state = SUBSCRIPTION_ACCEPTED|PIN_REJECTED`
* You give access to the service for the Subscriber 

**Common algorithm without an agreement page on a mobile provider's side:**
* Subscriber sees instructions for subscription and unsubscription, and service agreement on your landing page
* Subscriber enters his MSISDN (if Subscriber uses WiFi) and clicks the submit button
* you [redirect](Common-Subscription-URL) him to Megasyst's common `Subscription URL` with `msisdn` and `project` parameters
* Megasyst sends to Subscriber an SMS with a PIN-code and [redirect](Callback-from-Subscription-process) Subscriber to your `Callback URL` with `state = PIN_WAITING`
* Subscriber enters the PIN-code on your page or in App and clicks the submit button
* you [redirect](Common-Subscription-URL) Subscriber to Megasyst's common `Subscription URL` with `msisdn`, `project` and `pin` parameters
* mobile provider/Megasyst approves or rejects the PIN and Megasyst [redirect](Callback-from-Subscription-process) the Subscriber to your `Callback URL` with `state = SUBSCRIPTION_ACCEPTED|PIN_REJECTED`
* the Subscriber gets access to the service.

Also you can read about other subscription methods available in [Subscriptions API](Subscriptions-API).