**We provide three flows to subscribe a customer:**
* [1-click flow](1-click-flow-subscription) on the landing page approved by the mobile provider
* [WiFi(PIN) flow](WiFi-(PIN)-flow-subscriptions) on your landing page
* [MO(click2SMS) flow](MO(click2SMS)-flow-subscription) with a keyword configured in the project

**Common algorithm:**
* A customer visits your landing page and request a subscription service via Click/PIN(Wi-Fi)/Click2SMS(MO) flows;
* A customer should confirm the subscription request, using an available confirmation method(1-click opt-in, 2-clicks opt-in/PIN submit/USSD opt-in);
* We send a [notifications](Asynchronous-notifications-about-payments-and-actions-of-subscribers) to your server with additional information;
* Customer receives a welcome SMS with service information; 
* You provide the service to a new customer;