**Common algorithm for 3G(WAP) flow:**
* Customer on mobile internet visit your landing page and should check terms and conditions of the service(subscription/unsubscription commands)
* you [redirect](Common-Subscription-URL) customer to our common `Subscription URL`
* Customer will be redirected to AOC(Consent gateway) page with the service information, hosting on carrier's side
* Customer should click the submit button (Subscribe)
* in case of successful subscription, we [redirect](Callback-from-Subscription-process) customer to your `Callback URL` and send [notifications](Asynchronous-notifications-about-payments-and-actions-of-subscribers) to your server with additional information
* You should provide your service to a new subscriber.

Also you can read about other subscription methods available in [Subscriptions API](Subscriptions-API).