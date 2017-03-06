**Main algorithm**
* Subscriber sends an SMS with a keyword (message format: "KEYWORD AND ANY TEXT", in some cases an additional prefix is to be added before keyword);
* Megasyst receives a message and sends a [notification](https://github.com/megasyst/lab/wiki/Asynchronous-notifications-about-payments-and-actions-of-subscribers) to you (see "Notification of the partner about a payment acceptance or changes in payment"), this notification contains zero amount of payment because MO-SMS is free;
* Megasyst sends a welcome message to the Subscriber;
* Megasyst sends a [notification](https://github.com/megasyst/lab/wiki/Asynchronous-notifications-about-payments-and-actions-of-subscribers) to you about all rebills and its statuses.
