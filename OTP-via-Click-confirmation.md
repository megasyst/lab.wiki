**Requirements:**
* Customer must browse your landing page from the network of mobile provider.

**Main algorithm:**
* Customer sees instructions and service agreement for a purchase on your landing page;
* Customer fills the form and accepts it;
* You [redirect](Common-Purchase-URL) the Customer to our `OTP API URL`;
* We redirect the Customer to the mobile provider's confirmation URL;
* Mobile provider redirects the Customer back to OTP API with confirmation status;
* We [redirect](Callback-from-OTP-process) the Customer to your `Callback URL` with confirmation status;
* We send asynchronous [notifications](Asynchronous-notifications-about-payments-and-actions-of-subscribers) to your `Notification URL`.