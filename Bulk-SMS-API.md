**Format:**
POST api.megasyst.com/sms/sending/messages.json

**Request parameters:**
* **body** - text content
* **msisdn** - recipient phone number
* **sn** - sender name
* **token** - secret string configured in your account profile

**Response object:**
* **success**, logical result of an operation
* **errors**, optional array of errors
* **notices**, optional array of system notices

Megasyst sends [notifications](Asynchronous-notifications-about-payments-and-actions-of-subscribers) to Partner's (your) server with all information about payments and delivery statuses;

Example
-------

Request: 

`POST api.megasyst.com/sms/sending/messages.json`
`token=XXX&msisdn=12345678900&sn=1234&body=Your+password+is+ZZZ `

Response: 

`{«success»:true}`