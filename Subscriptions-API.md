**A Subscription service separated by the confirmation method:**
* [via 1-click](Subscription-via-click-on-the-landing-page-approved-by-the-mobile-provider) on the landing page approved by the mobile provider
* [via PIN](Subscription-via-PIN) on your landing page
* [via short code](Subscription-using-short-code-(MO-flow)) with a keyword configured in the project

**Common algorithm:**
* The Customer visits Partner's(your) landing page and request a subscription service via Click/PIN(Wi-Fi)/Click2SMS(MO) flows;
* The Customer confirms the request with an available confirmation method(1-click opt-in, 2-clicks opt-in/PIN submit/USSD opt-in);
* Megasyst sends [notifications](Asynchronous-notifications-about-payments-and-actions-of-subscribers) to Partner's(your) server with all information about the request;
* Partner(you) provides the service to the Customer;