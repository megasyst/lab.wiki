**OTP service separated by the confirmation method:**

* [via Click](OTP-via-Click-confirmation) on the landing page approved by the mobile provider
* [via filling PIN](OTP-via-PIN) on the landing page
* [via Premium SMS](OTP-via-Premium-SMS) with a keyword configured in the project
* [via SMS reply](OTP-via-SMS-reply) on the welcome message

**Main algorithm:**

* Customer see instructions and service agreement for a purchase on your landing page
* Customer make a confirmation of the purchase
* We send [notifications](Asynchronous-notifications-about-payments-and-actions-of-subscribers) to your server about the payment status 
* You give access to the service for the Customer
