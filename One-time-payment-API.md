**One-time payment(OTP) service separated by the confirmation method:**

* [via Click](OTP-via-Click-confirmation) on the landing page approved by the mobile provider
* [via PIN](OTP-via-PIN) on the landing page
* [via Premium SMS](OTP-via-Premium-SMS) with a keyword configured in the project
* [via SMS reply](OTP-via-SMS-reply) on the welcome message

**Main algorithm:**

* The Customer visits Partner's(your) landing page and sends an SMS with a keyword to Premium short code to pay for the service;
* Megasyst sends [notifications](Asynchronous-notifications-about-payments-and-actions-of-subscribers) to Partner's(your) server with all information about the payment; 
* Partner provides the service to the Customer;