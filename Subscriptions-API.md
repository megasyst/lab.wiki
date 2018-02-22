**We provide three flows to subscribe a customer:**
* [1-click flow](Subscription-via-click-on-the-landing-page-approved-by-the-mobile-provider) on the landing page approved by the mobile provider
* [WiFi(PIN) flow](Subscription-via-PIN) on your landing page
* [MO(click2SMS)flow](Subscription-using-short-code-(MO-flow)) with a keyword configured in the project

**Common algorithm:**
* The customer visits Partner's(your) landing page and request a subscription service via Click/PIN(Wi-Fi)/Click2SMS(MO) flows;
* The customer confirms the request with an available confirmation method(1-click opt-in, 2-clicks opt-in/PIN submit/USSD opt-in);
* We send a [notifications](Asynchronous-notifications-about-payments-and-actions-of-subscribers) to your server with additional information;
* Customer receives a welcome SMS with service information; 
* You provide the service to a new customer;