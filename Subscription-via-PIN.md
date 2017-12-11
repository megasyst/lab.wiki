**Common algorithm without an agreement page on a mobile provider's side:**
* A new Subscriber checks subscription rules and a service agreement on your landing page
* A new Subscriber enters his MSISDN (if Subscriber uses WiFi) and clicks to submit button
* you [redirect](Common-Subscription-URL) him to Megasyst's common `Subscription URL` with `msisdn` and `project` parameters
* Megasyst sends to Subscriber an SMS with a PIN-code and [redirect](Callback-from-Subscription-process) Subscriber to your `Callback URL` with `state = PIN_WAITING`
* Subscriber enters the PIN-code on your page or in the application and clicks the submit button
* you [redirect](Common-Subscription-URL) Subscriber to Megasyst's common `Subscription URL` with `msisdn`, `project` and `pin` parameters
* Megasyst approves or rejects the PIN and [redirect](Callback-from-Subscription-process) the Subscriber to your `Callback URL` with `state = SUBSCRIPTION_ACCEPTED|SUBSCRIPTION_WAITING|PIN_REJECTED`
* Subscriber gets access to the service
* Megasyst sends [notifications](Asynchronous-notifications-about-payments-and-actions-of-subscribers) of all events (subscription order status changes, payments) to your server

Also you can read about other subscription methods available in [Subscriptions API](Subscriptions-API).