For _service=otp_ we send additional additional _otp_ object in a [notification object](https://github.com/megasyst/lab/wiki/Asynchronous-notifications-about-payments-and-actions-of-subscribers) that contains:
* **body** - SMS body (for mode = sms)
* **mode** - confirmation method (click, pin, sms, sms_reply, ussd_reply)
* **msisdn** - phone number of the customer
* **native_id** - your transaction identifier imported from the purchase URL (for mode = click|pin)
* **sn** - shortcode (for mode = sms|sms_reply)
