**Common algorithm:**
* The Customer visits and checks subscription rules and a service agreement on a your landing page;
* The Customer enters his MSISDN (if customer on WiFi or IP does not belong the range, we provided you) and clicks to submit button;
* Partner(you) [redirects](Common-Subscription-URL) the Customer to Megasyst's common `Subscription URL` with `msisdn` and `project` parameters;
* Megasyst sends to the Customer an SMS with a PIN-code and [redirects](Callback-from-Subscription-process) the Customer to Partner's(your) `Callback URL` with `state = PIN_WAITING`;
* The Customer enters the PIN-code on the landing page or in the application and clicks the submit button;
* Partner(you) [redirects](Common-Subscription-URL) Customer to Megasyst's common `Subscription URL` with `msisdn`, `project` and `pin` parameters;
* Megasyst approves or rejects the PIN and [redirects](Callback-from-Subscription-process) the Customer to Partner's(your) `Callback URL` with `state = SUBSCRIPTION_ACCEPTED|SUBSCRIPTION_WAITING|PIN_REJECTED`
* The Customer gets an access to the subscription service;
* Megasyst sends [notifications](Asynchronous-notifications-about-payments-and-actions-of-subscribers) of all actions (subscription order status changes, payments) to Partner's(your) server.

kindly have a look at other subscription methods available in [Subscriptions API](Subscriptions-API).