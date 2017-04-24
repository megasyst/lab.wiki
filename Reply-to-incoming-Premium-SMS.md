If you choose a notification type from: _http-get-with-reply_, _http-post-with-reply_ then you can send reply message just replying with a text content on the MO SMS notification.

Otherwise you can use asynchronous method to sending of a reply.

**Format:**
POST api.megasyst.com/sms/sending/messages.json

**Request parameters:**
* **body**, content of a MT SMS
* **payment_id**, reference identifier from a MO SMS notification
* **token**, secret string configured in your account profile

**Response object:**
* **success**, logical result of an operation
* **errors**, optional array of errors
* **notices**, optional array of system notices

Example
-------

Request: 

`POST api.megasyst.com/sms/sending/messages.json`
`token=XXX&payment_id=YYY&body=Your+password+is+ZZZ `

Response: 

`{«success»:true}`