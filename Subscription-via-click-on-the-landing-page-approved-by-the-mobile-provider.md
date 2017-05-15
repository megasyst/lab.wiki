**Common algorithm:**
* Subscriber sees instructions for subscription and unsubscription, and service agreement on your landing page
* Subscriber fills the MSISDN (if this needed for him IP range) and clicks the submit button
* you [redirect](Common-Subscription-URL) him to our common `Subscription URL`
* Subscriber sees instructions for subscription and unsubscription, and service agreement on mobile provider's confirmation page
* Subscriber clicks the submit button (or make another action) that approves him decision
* We [redirect](Callback-from-subscription-process) him to your `Callback URL` and send [notifications](Asynchronous-notifications-about-payments-and-actions-of-subscribers) to your server about statuses and payments of this subscription
* You give access to the service for the subscriber

Also you can read about other subscription methods available in [Subscriptions API](Subscriptions-API).