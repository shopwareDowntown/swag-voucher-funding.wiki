# Voucher Funding API docs

## Merchant API Page: 

https://github.com/shopware/portal/wiki/Merchant-API

**1. Get a list of all sold vouchers: **
Requires header sw-access-key and sw-context-token from login
 `GET /merchant-api/v1/voucher-funding/sold/vouchers`
**Request Header:** Requires sw-access-key and sw-context-token from login

***

**2. Get Status Vouchers:**
_Requires header sw-access-key and sw-context-token from login_

`GET /merchant-api/v1/voucher-funding/voucher/status`

***

**3. Redem Voucher: **
_Requires header sw-access-key and sw-context-token from login_

`POST /merchant-api/v1/voucher-funding/voucher/redeem`
