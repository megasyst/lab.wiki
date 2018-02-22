**Common algorithm for 3G(WAP) flow:**

* A customer on mobile internet(3G/WAP) visits your(Service-provider) landing page and should check terms and conditions of the service(subscription/unsubscription commands);
* You(Service-provider) [redirect](Common-Subscription-URL) a customer to our common `Subscription URL`;
* A customer will be redirected to AOC(Consent gateway) page with the service information, hosting on carrier's side;
* A customer should click the submit button (Subscribe), in order to start subscription service;
in case of successful subscription, we [redirect](Callback-from-Subscription-process) customer to your `Callback URL` and send [notifications](Asynchronous-notifications-about-payments-and-actions-of-subscribers) to your server with additional information
* You(Service-provider) should provide the subscription service to a new subscriber.

Also you can read about other subscription methods available in [Subscriptions API](Subscriptions-API).