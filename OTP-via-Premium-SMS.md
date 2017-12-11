**Main algorithm**

There are MO(Mobile Originated) and MT(Mobile Terminated) Premium SMS billing.

In case of **MO billing**, the Customer is billed **upon sending** an SMS to Premium short code.
In case of **MT billing**, the Customer is billed **upon receiving** an SMS from Premium short code.

**in case of Premium SMS MO billing:**
The Customer should send an SMS  with a Keyword to Premium short code(example text:  XXX DEMO to 7788);
Megasyst's platform sends a [notification](https://github.com/megasyst/lab/wiki/Asynchronous-notifications-about-payments-and-actions-of-subscribers) with all additional parameters to the Partner(you);
Partner(you) should reply on this request with a text/link/code of the requested service up to 60 seconds(depends on country/network or service terms) or the static answer will be sent to Customer;
In case of synchrony type of notification Partner(you) should reply on the request;
In case of asynchrony type of notification Partner(you) should reply using API.

**Example of Premium SMS MO billing notification:**

{ "amount": 1.0, "country": "kz", "currency": "usd", "id": "111111", "project": "xxx", "provider": "kcell", "quantity": 1, "service": "sms_billing_message", **"state": "paid"**, "updated_at": "2018-01-01 00:00:00 UTC", "sms_billing_message": { "body": "xxx demo", "msisdn": "77110000000", "payment_direction": "mo", "sn": "7788" } }

**in case of Premium SMS MT billing:**
The Customer should send an SMS  with a Keyword to Premium short code(example text:  START 2 to 7788);
Megasyst's platform sends a notification with all additional parameters to the Partner(you);
Partner(you) should reply on this request with a text/link/code of the requested service up to 60 seconds(depends on country/network or service terms) or the static answer will be sent to Customer;
In case of synchrony type of [notification](https://github.com/megasyst/lab/wiki/Reply-to-incoming-Premium-SMS) Partner(you) should reply on the request;
In case of asynchrony type of [notification](https://github.com/megasyst/lab/wiki/Asynchronous-notifications-about-payments-and-actions-of-subscribers) Partner(you) should reply using API.
Megasyst's platform forwards the reply to the Customer and sends you notification with an updated charging state.

**NOTICE:** 
1) **3(three)** notifications can be sent during the processing circle in MT-billing(service request, waiting, purchase mode).
2) **the final one** consider to be a notification with the latest parameter **"updated_at"**.

**Examples of Premium SMS MT billing notifications:**
1) The notification in "service request" mode:

{ "amount": 0.0, "country": "kz", "currency": "usd", "id": "111111", "project": "start", "provider": "kcell", "quantity": 1, "service": "sms_billing_message", "state": "paid", "updated_at": "2018-01-01 00:00:00 UTC", "sms_sending_message": { "rate": 1.0 }, "sms_billing_message": { "body": "start 2", "msisdn": "77110000000", "payment_direction": "mt", "sn": "7788" } }

2) The notification in "waiting" mode, does not contain the final charging confirmation:

{ "amount": 1.0, "country": "kz", "currency": "usd", "id": "222222", "project": "start", "provider": "kcell", "quantity": 1, "service": "sms_sending_message", "state": "waiting", "updated_at": "2018-01-01 00:00:00 UTC", "sms_billing_message": {"id": "111111" }, "sms_sending_message": { "body": "Your password: 123456", "msisdn": "77110000000", "sn": "7788" } }

3) The notification in "purchase" mode with successful charging confirmation:

{ "amount": 1.0, "country": "kz", "currency": "rub", "id": "222222", "project": "start", "provider": "kcell", "quantity": 1, "service": "sms_sending_message", **"state": "paid"**, "updated_at": "2018-01-01 00:00:00 UTC", "sms_billing_message": {"id": "111111" }, "sms_sending_message": { "body": "Your password: 123456", "msisdn": "77110000000", "sn": "7788" } }

or 

3) The notification in "purchase" mode without successful charging confirmation:

{ "amount": 1.0, "country": "kz", "currency": "rub", "id": "222222", "project": "start", "provider": "kcell", "quantity": 1, "service": "sms_sending_message", **"state": "rejected"**, "updated_at": "2018-01-01 00:00:00 UTC", "sms_billing_message": {"id": "111111" }, "sms_sending_message": { "body": "Your password: 123456", "msisdn": "77110000000", "sn": "7788" } }.

Let us know if you have any questions.

Tech.Team
Megasyst