For _service=mobile_subscription_order_ we send additional _mobile_subscription_order_ object in a [notification object](https://github.com/megasyst/lab/wiki/Asynchronous-notifications-about-payments-and-actions-of-subscribers) that contains:
* **action** - type of action (payment, subscription, unsubscription)
* **body** - SMS body (for mode = sms)
* **has_resubscriptions** - logical flag that shows if this order is a first order of this subscriber on this project
* **id** - identifier of the subscription notification (for action = payment)
* **mode** - confirmation method (click, pin, sms, sms_reply, ussd_reply)
* **msisdn** - phone number of the customer
* **native_id** - your transaction identifier imported from the purchase URL (for mode = click|pin)
* **sn** - shortcode (for mode = sms|sms_reply)

### Example of notification for a subscription via Click/PIN/SMS with renewals(daily)

Specific fields:

* amount=0
* status=successful (for accepted subscription orders)
  * or, status=rejected (for rejected subscription orders)
  * or, status=waiting (for orders in approvement process)
* mobile_subscription_order[action]=subscription
* mobile_subscription_order[agent]="User Agent" (if available)
* mobile_subscription_order[body]="MO SMS TEXT" (only for SMS flow)
* mobile_subscription_order[interval]=day
* mobile_subscription_order[ip]="IP.IP.IP.IP" (only for Click & WiFi(PIN) flows)
* mobile_subscription_order[mode]=click/pin/sms
* mobile_subscription_order[software]="android.application.identifier" (if available)

For methods **http-get**, **http-post**:

`
amount=0.0&country=COUNTRY_CODE&created_at=YYYY-MM-DD+HH%3AMM%3ASS+UTC&currency=CURRENCY_CODE&id=UNIQUE_DIGITAL_IDENTIFIER&project=PROJECT_IDENTIFIER&provider=CARRIER_IDENTIFIER&quantity=1&service=mobile_subscription_order&status=successful&updated_at=YYYY-MM-DD+HH%3AMM%3ASS+UTC
&mobile_subscription_order=%7B%22action%22%3D%3E%22subscription%22%2C+%22interval%22%3D%3E%22day%22%2C+%22mode%22%3D%3E%22sms%22%2C+%22msisdn%22%3D%3E%22MSISDN%22%2C+%22has_resubscriptions%22%3D%3Efalse%2C+%22body%22%3D%3E%22SMS_BODY%22%2C+%22sn%22%3D%3E%22SHORT_CODE%22%7D
`

For method **http-json**:

`
{"amount":0.0, "country":"COUNTRY_CODE", "created_at":"YYYY-MM-DD HH:MM:SS UTC", "currency":"CURRENCY_CODE", "id":"UNIQUE_DIGITAL_IDENTIFIER", "project":"PROJECT_IDENTIFIER", "provider":"CARRIER_IDENTIFIER", "quantity":1, "service":"mobile_subscription_order", "status":"successful", "updated_at":"YYYY-MM-DD HH:MM:SS UTC", "mobile_subscription_order":{"action":"subscription", "interval":"day", "mode":"sms", "msisdn":"MSISDN", "has_resubscriptions":false,"body":"SMS_BODY", "sn":"SHORT_CODE"}}
`

### Example of notification for an unsubscription

Specific fields:

* amount=0
* status=successful (for accepted unsubscription)
* mobile_subscription_order[action]=unsubscription

For methods **http-get**, **http-post**:

`
amount=0.0&country=COUNTRY_CODE&created_at=YYYY-MM-DD+HH%3AMM%3ASS+UTC&currency=CURRENCY_CODE&id=UNIQUE_DIGITAL_IDENTIFIER&project=PROJECT_IDENTIFIER&provider=CARRIER_IDENTIFIER&quantity=1&service=mobile_subscription_order&status=successful&updated_at=YYYY-MM-DD+HH%3AMM%3ASS+UTC
&mobile_subscription_order=%7B%22action%22%3D%3E%22unsubscription%22%2C+%22interval%22%3D%3E%22day%22%2C+%22mode%22%3D%3E%22sms%22%2C+%22msisdn%22%3D%3E%22MSISDN%22%2C+%22has_resubscriptions%22%3D%3Efalse%2C+%22body%22%3D%3E%22SMS_BODY%22%2C+%22sn%22%3D%3E%22SHORT_CODE%22%7D
`

For method **http-json**:

`
{"amount":0.0,"country":"COUNTRY_CODE", "created_at":"YYYY-MM-DD HH:MM:SS UTC", "currency":"CURRENCY_CODE", "id":"UNIQUE_DIGITAL_IDENTIFIER", "project":"PROJECT_IDENTIFIER", "provider":"CARRIER_IDENTIFIER", "quantity":1,"service":"mobile_subscription_order", "status":"successful", "updated_at":"YYYY-MM-DD HH:MM:SS UTC", "mobile_subscription_order":{"action":"unsubscription", "interval":"day", "mode":"sms", "msisdn":"MSISDN", "has_resubscriptions":false,"body":"SMS_BODY", "sn":"SHORT_CODE"}}
`

### Example of notification for a successful payment

Specific fields:

* amount>0
* status=successful (for accepted renewal payments)
  * or, status=rejected (for rejected renewal payments)
  * or, status=waiting  (for renewal payments in approvement process)
* mobile_subscription_order[action]=payment

For methods **http-get**, **http-post**:

`
amount=1.23&country=COUNTRY_CODE&created_at=YYYY-MM-DD+HH%3AMM%3ASS+UTC&currency=CURRENCY_CODE&id=UNIQUE_DIGITAL_IDENTIFIER&project=PROJECT_IDENTIFIER&provider=CARRIER_IDENTIFIER&quantity=1&service=mobile_subscription_order&status=successful&updated_at=YYYY-MM-DD+HH%3AMM%3ASS+UTC
&mobile_subscription_order=%7B%22action%22%3D%3E%22payment%22%2C+%22id%22%3D%3E%22UNIQUE_DIGITAL_IDENTIFIER_OF_ORDER%22%2C+%22interval%22%3D%3E%22day%22%2C+%22mode%22%3D%3E%22sms%22%2C+%22msisdn%22%3D%3E%22MSISDN%22%2C+%22has_resubscriptions%22%3D%3Efalse%2C+%22body%22%3D%3E%22SMS_BODY%22%2C+%22sn%22%3D%3E%22SHORT_CODE%22%7D
`

For method **http-json**:

`
{"amount":POSITIVE_FLOAT_NUMBER,"country":"COUNTRY_CODE", "created_at":"YYYY-MM-DD HH:MM:SS UTC", "currency":"CURRENCY_CODE", "id":"UNIQUE_DIGITAL_IDENTIFIER", "project":"PROJECT_IDENTIFIER", "provider":"CARRIER_IDENTIFIER", "quantity":1,"service":"mobile_subscription_order", "status":"successful", "updated_at":"YYYY-MM-DD HH:MM:SS UTC", "mobile_subscription_order":{"action":"payment", "id":"UNIQUE_DIGITAL_IDENTIFIER_OF_ORDER", "interval":"day", "mode":"sms", "msisdn":"MSISDN", "has_resubscriptions":false,"body":"SMS_BODY", "sn":"SHORT_CODE"}}
`
