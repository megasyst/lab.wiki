**Common algorithm of MO(click2SMS) flow**
* The Customer should send an SMS  with a Keyword to short code with a subscription request(example text:  START SUBSCR to 7788);
Megasyst's platform sends a notification with all additional parameters to the Partner(you);
* Partner(you) should reply on this request with a text/link/code of the requested service up to 60 seconds(depends on country/network or service terms) or the static answer will be sent to Customer;
* Megasyst receives a message and sends a [notification](https://github.com/megasyst/lab/wiki/Asynchronous-notifications-about-payments-and-actions-of-subscribers) to Partner(you);
* Megasyst sends a welcome message to the Customer;
* Megasyst sends [notifications](https://github.com/megasyst/lab/wiki/Asynchronous-notifications-about-payments-and-actions-of-subscribers) to Partner(you) information of charging attempts and unsubscription request of the Customer.
