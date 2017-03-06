**OTP service separated by the confirmation method:**

* via Click on the landing page approved by the mobile provider
* via filling PIN on your landing page
* via MO SMS with a keyword configured in the project
* via SMS reply on the welcome message
* via USSD reply on the popup menu

**Main algorithm:**

* Customer see instructions for a purchase and service agreement on your landing page
* Customer make a confirmation of the purchase
* We send [notifications](https://github.com/megasyst/lab/wiki/Asynchronous-notifications-about-payments-and-actions-of-subscribers) to your server about the payment status 
* You give access to the service for the Customer

**OTP via Premium SMS**
* Subscriber sends an SMS with a keyword (message format: "KEYWORD AND ANY TEXT", in some cases an additional prefix is to be added before keyword);
* Megasyst receives a message and sends a [notification](https://github.com/megasyst/lab/wiki/Asynchronous-notifications-about-payments-and-actions-of-subscribers) to you (see "Notification of the partner about a payment acceptance or changes in payment"), this notification contains zero amount of payment on MT-SMS tarifficated plans, because MO-SMS is free;
* Megasyst awaits for a reply message from you up to 1 minute (it depends on a mobile provider), if you doesn’t present a reply message within the time frame specified, Megasyst sends static reply configured in project's settings  or sends this reply without waiting if notifications are turned off in settings;
* You have send the reply SMS via HTTP API (see "Reply to incoming message") or by direct reply on notification request;
* Megasyst sends a [notification](https://github.com/megasyst/lab/wiki/Asynchronous-notifications-about-payments-and-actions-of-subscribers) to you if the message has tariffication by MT SMS DLR status (see "Notification of the partner about a payment acceptance or changes in payment").
