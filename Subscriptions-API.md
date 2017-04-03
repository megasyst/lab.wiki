**Subscription service separated by the confirmation method:**
* via [Click](https://github.com/megasyst/lab/wiki/Subscription-via-click-on-the-landing-page-approved-by-the-mobile-provider) on the landing page approved by the mobile provider
* via filling PIN on your landing page
* [via MO SMS](https://github.com/megasyst/lab/wiki/Subscription-via-Premium-SMS) with a keyword configured in the project
* via SMS reply on the welcome message
* via USSD reply on the popup menu

**Common algorithm:**
* Subscriber see instructions for subscription and unsubscription, and service agreement on your landing page
* Subscriber make confirmation of the subscription via an available method
* We send [notifications](https://github.com/megasyst/lab/wiki/Asynchronous-notifications-about-payments-and-actions-of-subscribers) to your server about statuses and payments of this subscription
* You give access to the service for the subscriber 

