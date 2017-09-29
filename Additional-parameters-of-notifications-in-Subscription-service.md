For _service=mobile_subscription_order_ we send additional _mobile_subscription_order_ object in a [notification object](https://github.com/megasyst/lab/wiki/Asynchronous-notifications-about-payments-and-actions-of-subscribers) that contains:
* **action** - type of action (payment, subscription, unsubscription)
* **body** - SMS body (for mode = sms)
* **has_resubscriptions** - logical flag that shows if this order is a first order of this subscriber on this project
* **id** - identifier of the subscription notification (for action = payment)
* **mode** - confirmation method (click, pin, sms, sms_reply, ussd_reply)
* **msisdn** - phone number of the customer
* **native_id** - your transaction identifier imported from the purchase URL (for mode = click|pin)
* **sn** - shortcode (for mode = sms|sms_reply)