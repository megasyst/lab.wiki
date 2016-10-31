**Main algorithm:**
* Subscriber sends an SMS with a payment code (message format: "KEYWORD AND ANY TEXT", in some cases an additional prefix is to be added before keyword);
* Megasyst receives a message and sends a notification to you (see "Notification of the partner about a payment acceptance or changes in payment"), this notification contains zero amount of payment on MT-SMS tarifficated plans, because MO-SMS is free;
* Megasyst awaits for a reply message from you up to 1 minute (it depends on a mobile provider), if you doesn’t present a reply message within the time frame specified, Megasyst sends static reply configured in project's settings  or sends this reply without waiting if notifications are turned off in settings;
* You have send the reply SMS via HTTP API (see "Reply to incoming message") or by directly reply on notifying request;
* Megasyst sends a notification to you if the message has tariffication by MT SMS DLR status (see "Notification of the partner about a payment acceptance or changes in payment").
