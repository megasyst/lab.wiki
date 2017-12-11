**Common algorithm with an agreement page on a mobile provider's side:**
* A new Subscriber checks subscription rules and a service agreement on your landing page;
* A new Subscriber enters the MSISDN (if Subscriber uses WiFi) and clicks to submit button;
* you [redirect](Common-Subscription-URL) him to Megasyst's common `Subscription URL` with `msisdn` and `project` parameters;
* A new Subscriber checks again subscription rules on the mobile provider's/Megasyst's confirmation page
and click on the button to receive a message with a confirmation PIN-code;
* We [redirect](Callback-from-Subscription-process) him to your `Callback URL` with `state = PIN_WAITING`
* Subscriber enters the PIN-code on your page and clicks the submit button
* you [redirect](Common-Subscription-URL) him to our common `Subscription URL` with `msisdn`, `project` and `pin` parameters
* mobile provider approves or rejects him PIN and we [redirect](Callback-from-Subscription-process) the Subscriber to your `Callback URL` with `state = SUBSCRIPTION_ACCEPTED|PIN_REJECTED`
* You give access to the service for the Subscriber 

**Common algorithm without an agreement page on a mobile provider's side:**
* A new Subscriber checks subscription rules and a service agreement on your landing page;
* A new Subscriber enters his MSISDN (if Subscriber uses WiFi) and clicks to submit button;
* you [redirect](Common-Subscription-URL) him to Megasyst's common `Subscription URL` with `msisdn` and `project` parameters;
* Megasyst sends to Subscriber an SMS with a PIN-code and [redirect](Callback-from-Subscription-process) Subscriber to your `Callback URL` with `state = PIN_WAITING`
* Subscriber enters the PIN-code on your page or in App and clicks the submit button
* you [redirect](Common-Subscription-URL) Subscriber to Megasyst's common `Subscription URL` with `msisdn`, `project` and `pin` parameters
* mobile provider/Megasyst approves or rejects the PIN and Megasyst [redirect](Callback-from-Subscription-process) the Subscriber to your `Callback URL` with `state = SUBSCRIPTION_ACCEPTED|PIN_REJECTED`
* the Subscriber gets access to the service.

Also you can read about other subscription methods available in [Subscriptions API](Subscriptions-API).