For _service=sms_sending_message_ we send additional _sms_sending_message_ and _sms_billing_message_ objects in a [notification object](https://github.com/megasyst/lab/wiki/Asynchronous-notifications-about-payments-and-actions-of-subscribers) that contains:

**sms_billing_message:**
* **id** - reference identifier of the MO SMS

**sms_sending_message:**
* **body** - content of the MO SMS
* **msisdn** - phone number
* **sn** - shortcode
* **status** - delivery status (if available, possidble values: "", "fail", "successful")
