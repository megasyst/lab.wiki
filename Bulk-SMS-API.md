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

Example
-------

Request: 

`POST api.megasyst.com/sms/sending/messages.json`
`token=XXX&msisdn=12345678900&sn=1234&body=Your+password+is+ZZZ `

Response: 

`{«success»:true}`