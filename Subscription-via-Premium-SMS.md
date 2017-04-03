**Common algorithm**
* Subscriber see instructions for subscription and unsubscription, and service agreement on your landing page
* Subscriber sends an SMS with a keyword (message format: "KEYWORD AND ANY TEXT", in some cases an additional prefix is to be added before keyword);
* Megasyst receives a message and sends a [notification](https://github.com/megasyst/lab/wiki/Asynchronous-notifications-about-payments-and-actions-of-subscribers) to you , this notification contains zero amount of payment because MO-SMS is free;
* Megasyst sends a welcome message to the Subscriber;
* Megasyst sends [notifications](https://github.com/megasyst/lab/wiki/Asynchronous-notifications-about-payments-and-actions-of-subscribers) to you about all rebills with its statuses and unsubscription orders.
