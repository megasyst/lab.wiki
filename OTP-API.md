**OTP service separated by the confirmation method:**

* via Click on the landing page approved by the mobile provider
* via filling PIN on your landing page
* [via Premium SMS](https://github.com/megasyst/lab/wiki/OTP-via-Premium-SMS) with a keyword configured in the project
* via SMS reply on the welcome message
* via USSD reply on the popup menu

**Main algorithm:**

* Customer see instructions for a purchase and service agreement on your landing page
* Customer make a confirmation of the purchase
* We send [notifications](https://github.com/megasyst/lab/wiki/Asynchronous-notifications-about-payments-and-actions-of-subscribers) to your server about the payment status 
* You give access to the service for the Customer
