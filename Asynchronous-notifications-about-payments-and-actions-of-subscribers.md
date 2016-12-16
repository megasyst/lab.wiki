**We provide common format of notifications for next events:**
* receiving of paid or free MO SMS on Premium SMS service
* receiving of DLR for paid MT SMS on Premium SMS service
* receiving of DLR for paid MT SMS on Bulk SMS service
* receiving of subscription orders and its statuses
* receiving of unsubscription orders and its statuses
* receiving of rebills and its statuses

Please add IP **89.111.58.22** to your whitelist.

On the reply of the notification we are wait from you **HTTP 200** status, or we will retry this request later.

You can use different endpoints for different projects as well common endpoint for all notifications.

**Available methods of sending notifications:**
* **http-get**, via GET HTTP request (parameters format: URLENCODED);
* **http-get-with-reply**, only on receiving of MO SMS on Premium SMS service, via GET HTTP request (parameters format: URLENCODED), if the response body is presented then it will be sent to Subscriber as MT SMS;
* **http-post**, via POST HTTP request (parameters format: URLENCODED);
* **http-post-with-reply**, only on receiving of MO SMS on Premium SMS service, via POST HTTP request (parameters format: URLENCODED), if the response body is presented then it will be sent to Subscriber as MT SMS;
* **http-post-json**, via POST HTTP request (parameters format: JSON);
* **http-post-xml**, via POST HTTP request (parameters format: XML);
* **off**, no notification;
* **smpp**, via SMMP channel, set individually;
* **smtp**, via sending a mail in which all the parameters of payment are stated;

