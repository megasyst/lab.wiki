**Megasyst provide next services:**
* Premium SMS (One Time Payments & Subscriptions separated by keyword in the SMS)
* Subscriptions with confirmation via Click / PIN / SMS / USSD
* Bulk SMS

All services have HTTP(S) APIs for making connectivity with partners and end users (subscribers).

**API Common details:**
* encoding of all data is **UTF-8**
* format of all timestamps is "**YYYY-MM-DD HH:MM:SS UTC**"
* all phone numbers is full worldwide numeric strings like "**12345678901**"
* resources with **CRUD** actions placed on **REST** routing map (with using **_method=delete** for **DELETE** action)
* country identifiers is in **ISO Alpha-2** format (2 symbols)
* currency identifiers is in **ISO 4217** format (3 symbols)

**See also APIs specified by service:**
* [Premium SMS OTP API (One Time Payment)](https://github.com/megasyst/lab/wiki/Premium-SMS-OTP-API-(One-Time-Payment))
* [Subscriptions API](https://github.com/megasyst/lab/wiki/Subscriptions-API)
* Bulk SMS API