**Requirements:**
* Customer must browse your landing page from the network of mobile provider.

**Main algorithm:**
* Customer see instructions and service agreement for a purchase on your landing page;
* Customer fill the form and accept it;
* You redirects the Customer to our OTP API URL;
* We redirects the Customer to the mobile provider confirmation URL;
* Mobile provider redirect the Customer back to OTP API with confirmation status;
* We redirect the Customer to your Callback URL with confirmation status;
* We send asynchronous notifications to your Notification URL.