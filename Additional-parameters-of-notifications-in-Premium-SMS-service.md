For _service=sms_billing_message_ we send additional _sms_billing_message_ object in a [notification object](https://github.com/megasyst/lab/wiki/Asynchronous-notifications-about-payments-and-actions-of-subscribers) that contains:
* **body** - content of the MO SMS
* **msisdn** - phone number of the customer
* **payment_direction** - descriptionbe which message is payable MO SMS or MT SMS (may be: _mo_|_mt_)
* **sn** - shortcode (for mode = sms|sms_reply)
