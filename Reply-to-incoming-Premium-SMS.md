If you choose a notification type from: http-get-with-reply, http-post-with-reply then you can send reply message just replying with a text content on the MO SMS notification.

Otherwise you can use asynchronous method to sending of a reply.

Format of asynchronous request for sending a reply: 
**POST api.megasyst.com/sms/sending/messages.json**

**Request parameters:**
* **body**, content of a MT SMS
* **payment_id**, reference identifier from a MO SMS notification
* **token**, secret string configured in your account profile

**Response object:**
* **success**, logical result of an operation
* **errors**, optional array of errors
* **notices**, optional array of system notices

== Example ==

Request: POST https://api.megasyst.com/sms/sending/messages.json?token=xxxxxxxxxxxxxxx&payment_id=12345678901234567890&body=Your+password+is+PaSsWoRd 

Response: {«success»:true}