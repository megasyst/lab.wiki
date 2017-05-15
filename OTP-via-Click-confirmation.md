**Requirements:**
* Customer must browse your landing page from the network of mobile provider.

**Main algorithm:**
* Customer sees instructions and service agreement for a purchase on your landing page;
* Customer fills the form and accepts it;
* You redirect the Customer to our OTP API URL;
* We redirect the Customer to the mobile provider confirmation URL;
* Mobile provider redirects the Customer back to OTP API with confirmation status;
* We redirect the Customer to your Callback URL with confirmation status;
* We send asynchronous [notifications](https://github.com/megasyst/lab/wiki/Asynchronous-notifications-about-payments-and-actions-of-subscribers) to your Notification URL.