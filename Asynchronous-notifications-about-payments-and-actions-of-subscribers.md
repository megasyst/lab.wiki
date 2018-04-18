**We provide common format of notifications for next events:**
* receiving of paid or free MO SMS on OTP service with Premium SMS confirmation;
* receiving of DLR for paid MT SMS on OTP service with Premium SMS confirmation;
* receiving of payments on OTP service with Click/PIN/SMS-Reply/USSD confirmation;
* receiving of DLR for paid MT SMS on Bulk SMS service;
* receiving of subscription and ubsubscription orders on Subscription service;
* receiving of rebills on Subscription service;
* making fees for paid services;
* making penalties due to fraud activity;
* refilling funds on your account;
* withdrawing funds to your external accounts;

Please add IP **`89.111.58.22`** to your whitelist.

On the reply of the notification we are wait from you **`HTTP 200`** status within **5 seconds** otherwise we will retry this request later with an exponential backoff using the formula (retry_count ** 4) + 15 + (rand(30) * (retry_count + 1)) (i.e. 15, 16, 31, 96, 271, ... seconds + a random amount of time). It will perform **5 retries over approximately 10 minutes**. Assuming you deploy a bug fix within that time, the notification will get retried and successfully processed. After 5 times, we will move that notification to the manual queue, assuming that it will need manual intervention to work.

You can use different endpoints for different projects as well common endpoint for all notifications.

**Available methods of sending notifications:**
* **http-get**, via GET HTTP request (parameters format: URLENCODED);
* **http-get-with-reply**, only on receiving of MO SMS on Premium SMS service, via GET HTTP request (parameters format: URLENCODED), if the response body is presented then it will be sent to Subscriber as MT SMS;
* **http-post**, via POST HTTP request (parameters format: URLENCODED);
* **http-post-with-reply**, only on receiving of MO SMS on Premium SMS service, via POST HTTP request (parameters format: URLENCODED), if the response body is presented then it will be sent to Subscriber as MT SMS;
* **http-post-json**, via POST HTTP request (parameters format: JSON);
* **http-post-xml**, via POST HTTP request (parameters format: XML);
* **off**, no notification;
* **smpp**, via SMPP channel, set individually;
* **smtp**, via sending a mail in which all the parameters of payment are stated;

**Common parameters sent with a notification:**
* **amount**, an amount of payment (positive value - crediting of your account, negative amount - debiting from your account);
* **created_at**, time of payment creation;
* **[country](Values-of-country-and-provider-attributes)**, 2-character identifier of a country (for example: "ru", "kz", "az" );
* **currency**, 3-character identifier of a currency of payment (for example: "kzt");
* **id**, unique string identifier of payment;
* **project**, identifier of a project;
* **[provider](Values-of-country-and-provider-attributes)**, identifier of a mobile provider;
* **quantity**, number of goods/services; 
* **service**, identifier of the service (for example: "sms_billing_message");
* **state**, status of the payment (for example: "paid");
* **updated_at**, time of last changes of the payment;

**Available values of "service" parameter (also for every type of "service" we send additional parameters that you can see by links on values):**
* **[mobile_subscription_order](Additional-parameters-of-notifications-in-Subscription-service)**, subscription/unsubscription orders, and rebills of Subscriber;
* **[otp](Additional-parameters-of-notifications-in-OTP-service)**, OTP with Click/PIN/SMS-Reply/USSD confirmation;
* **[penalty](Additional-parameters-of-notifications-on-Penalty)**, deduction of funds due to fraud;
* **[refill](Additional-parameters-of-notifications-on-Refill)**, refill of your account;
* **[sms_billing_message](Additional-parameters-of-notifications-in-Premium-SMS-service)**, MO SMS on OTP service with confirmation via Premium SMS;
* **[sms_sending_message](Additional-parameters-of-notifications-in-sending-of-a-reply-on-Premium-SMS-service)**, MT SMS as a reply message for MO SMS on OTP service with confirmation via Premium SMS or as mailing message on Bulk SMS service, or as MT SMS as rebill on Subscription service with confirmation via MO SMS;
* **[withdrawal](Additional-parameters-of-notifications-on-Withdrawal)**, withdrawal funds to your external account.

**Available values of "state" parameter:**
* **complaint**
* **free**
* **overlimit**
* **paid**
* **rejected**
* **waiting**

