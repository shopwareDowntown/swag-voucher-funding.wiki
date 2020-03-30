
# Voucher Funding API docs

### [Merchant API Page](https://github.com/shopware/portal/wiki/Merchant-API)

**1. Get a list of all sold vouchers:**

_Requires header `sw-access-key` and `sw-context-token` from login_

 `GET /merchant-api/v1/voucher-funding/sold/vouchers`
 
**Response**
```json
{
  "data": {
    "388e8019afd445f294b46313dc4b3eb1": {
      "orderLineItemId": "a10f7cd664854649901965c57b0b57c8",
      "merchantId": "388e8019afd445f294b46313dc4b3eb1",
      "name": "Demo",
      "code": "12345",
      "value": {
        "price": 800.8403361344538,
        "taxRules": [
          {
            "taxRate": 19,
            "percentage": 100,
            "extensions": []
          }
        ],
        "quantity": 6,
        "isCalculated": true,
        "precision": 2,
        "referencePriceDefinition": null,
        "listPrice": null,
        "extensions": [],
        "type": "quantity"
      },
      "redeemedAt": "2020-03-30T05:06:06+00:00",
      "orderLineItem": null,
      "merchant": null,
      "_uniqueIdentifier": "388e8019afd445f294b46313dc4b3eb1",
      "versionId": null,
      "translated": [],
      "createdAt": "2020-03-27T15:17:56+00:00",
      "updatedAt": "2020-03-30T05:06:06+00:00",
      "extensions": {
        "foreignKeys": {
          "_uniqueIdentifier": null,
          "versionId": null,
          "translated": [],
          "createdAt": null,
          "updatedAt": null,
          "extensions": []
        }
      },
      "id": "388e8019afd445f294b46313dc4b3eb1"
    }
  }
}
```


**Status code**
| Status Code | Description |
| :--- | :--- |
| 200 | `OK` |


***

**2. Get Status Vouchers:**
_Requires header `sw-access-key` and `sw-context-token` from login_

`GET /merchant-api/v1/voucher-funding/voucher/status?code={voucher_code}`

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `code` | `string` | **Required**. Your voucher code |

**Response**
```json
{
  "data": {
    "status": "valid",
    "customer": {
      "email": "hung.check@examplxe.com",
      "orderId": "848d5954505a4e32a37c60ff094141db",
      "salutationId": "cb55f607a83c4e388764d28db61b7b3c",
      "firstName": "Hung",
      "lastName": "Check",
      "title": null,
      "company": null,
      "customerNumber": "10120",
      "customerId": null,
      "customer": null,
      "salutation": null,
      "order": null,
      "customFields": null,
      "remoteAddress": "127.0.0.0",
      "_uniqueIdentifier": "b89a79fe23174be7a19f21e4ea924fef",
      "versionId": "0fa91ce3e96a4bc2be4bd9ce752c3425",
      "translated": [],
      "createdAt": "2020-03-29T04:25:09+00:00",
      "updatedAt": null,
      "extensions": {
        "internal_mapping_storage": {
          "_uniqueIdentifier": null,
          "versionId": null,
          "translated": [],
          "createdAt": null,
          "updatedAt": null,
          "extensions": []
        },
        "foreignKeys": {
          "_uniqueIdentifier": null,
          "versionId": null,
          "translated": [],
          "createdAt": null,
          "updatedAt": null,
          "extensions": []
        }
      },
      "id": "b89a79fe23174be7a19f21e4ea924fef",
      "orderVersionId": "0fa91ce3e96a4bc2be4bd9ce752c3425"
    }
  }
}
```
**Note**
| Field | Type | Values |
| :--- | :--- | :--- |
| `status` | `string` | `valid` `invalid` `used` |
| `customer` | `Customer Model` | `object` `nullable`|

**Status code**
| Status Code | Description |
| :--- | :--- |
| 200 | `OK` |
| 400 | `BAD REQUEST - Code is already used` |

***

### 3. Redeem Voucher:

_Requires header sw-access-key and sw-context-token from login_

`POST /merchant-api/v1/voucher-funding/voucher/redeem`

**Request**
```json
{
    "code": "VOUCHERCODE",
}
```
**Response**

```json
{
  "code": 200,
  "Content": "Redeem voucher successfully"
}
```

**Status code**

| Status Code | Description |
| :--- | :--- |
| 200 | `OK` |
| 404 | `BAD REQUEST - Code not found` |

