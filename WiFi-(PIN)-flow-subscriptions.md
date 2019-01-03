**Common algorithm:**
* A customer visits and checks subscription rules and a service agreement on a your landing page;
* A customer enters his MSISDN (if customer on WiFi or IP does not belong the IP range, we provid you) and clicks to submit button;
* You(Service-provider) [redirects](Common-Subscription-URL) a customer to Megasyst's common `Subscription URL` with `msisdn` and `project` parameters, also you can use `app` parameter as a hash of application for using [Google SMS verification API](https://developers.google.com/identity/sms-retriever/verify);
* Megasyst sends to a customer an SMS with a PIN-code and [redirects](Callback-from-Subscription-process) you(Service-provider) `Callback URL` with `state = PIN_WAITING`;
* A customer inputs a PIN-code on the landing page or in the application and clicks the submit button;
* You(Service-provider) [redirects](Common-Subscription-URL) a cuustomer to Megasyst's common `Subscription URL` with `msisdn`, `project` and `pin` parameters;
* Megasyst approves or rejects the PIN-code and [redirects](Callback-from-Subscription-process) you(Service-provider) `Callback URL` with `state = SUBSCRIPTION_ACCEPTED|SUBSCRIPTION_WAITING|PIN_REJECTED`.
In case `state =SUBSCRIPTION_ACCEPTED`, customer receives a welcome SMS with service information;
* A customer gets an access to the subscription service;
* Megasyst sends [notifications](Asynchronous-notifications-about-payments-and-actions-of-subscribers) with according information (subscription order status changes, payments) to your(Service-provider) server.

Kindly, have a look at other subscription methods available in [Subscriptions API](Subscriptions-API).