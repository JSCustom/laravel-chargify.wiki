Download the Postman API Collection [here](https://minhaskamal.github.io/DownGit/#/home?url=https://github.com/JSCustom/laravel-chargify/blob/master/src/assets/postman/Laravel_Chargify.postman_collection.json).

## Customers

**Features**

- Create Customer
- List or Find Customers
- Read Customer
- Update Customer
- Delete Customer
- Read Customer by Reference
- List Customer Subscriptions

### Create Customer

Please see documentation [here](https://developers.maxio.com/docs/api-docs/18237bcfe5cbb-create-customer)

**URL**

```bash
{{url}}/api/chargify/customer
```

**Form Data**

```bash
{
    "first_name": "<string>",
    "last_name": "<string>",
    "email": "<string>",
    "organization": "<string>",
    "zip": "<string>",
    "state": "<string>",
    "country": "<string>",
    "city": "<string>",
    "address": "<string>",
    "phone": "<string>",
    "reference": "<string>"
}
```

**Method**

```bash
POST
```

**Headers**

```bash
{
    "Accept": "application/json"
}
```

**Sample Response**

```bash
{
    "status": true,
    "code": 201,
    "message": "Customer created.",
    "result": {
        "first_name": "<string>",
        "last_name": "<string>",
        "email": "<string>",
        "cc_emails": null,
        "organization": null,
        "reference": "<string>",
        "id": <integer>,
        "created_at": "<date-time>",
        "updated_at": "<date-time>",
        "address": "<string>",
        "address_2": null,
        "city": "<string>",
        "state": "<string>",
        "state_name": "<string>",
        "zip": "<string>",
        "country": "<string>",
        "country_name": "<string>",
        "phone": "<string>",
        "verified": <boolean>,
        "portal_customer_created_at": null,
        "portal_invite_last_sent_at": null,
        "portal_invite_last_accepted_at": null,
        "tax_exempt": <boolean>,
        "vat_number": null,
        "parent_id": null,
        "locale": null
    }
}
```

### Read Customer

Please see documentation [here](https://developers.maxio.com/docs/api-docs/4803917f59c53-read-customer)

**URL**

```bash
{{url}}/api/chargify/customer/{{id}}
```

**Method**

```bash
GET
```

**Headers**

```bash
{
    "Accept": "application/json"
}
```

**Sample Response**

```bash
{
    "status": true,
    "code": 200,
    "message": "Customer details.",
    "result": {
        "id": <integer>,
        "first_name": "<string>",
        "last_name": "<string>",
        "organization": null,
        "email": "<string>",
        "address": "<string>",
        "city": "<string>",
        "state": "<string>",
        "state_name": "<string>",
        "zip": "<string>",
        "country": "<string>",
        "country_name": "<string>"
    }
}
```

## Subscriptions

**Features**

- Create Subscription
- List Subscription
- Update Subscription
- Read Subscription

### Create Subscription

Please see documentation [here](https://developers.maxio.com/docs/api-docs/d571659cf0f24-create-subscription)

**URL**

```bash
{{url}}/api/chargify/subscription
```

**Form Data**

```bash
{
    "product_handle": "<string>",
    "first_name": "<string>",
    "last_name": "<string>",
    "email": "<string>",
    "zip": "<string>",
    "state": "<string>",
    "country": "<string>",
    "city": "<string>",
    "address": "<string>",
    "full_number": "<string>",
    "expiration_month": "<string> (i.e. 02)",
    "expiration_year": "<string> (i.e. 2025)",
    "billing_zip": "<string>",
    "billing_state": "<string>",
    "billing_country": "<string>",
    "billing_city": "<string>",
    "billing_address": "<string>"
}
```

**Method**

```bash
POST
```

**Headers**

```bash
{
    "Accept": "application/json"
}
```

**Sample Response**

```bash
{
    "status": true,
    "code": 201,
    "message": "Subscription created.",
    "result": {
        "id: <integer>,
        "state": "<string>",
        "payment_collection_method": "<string>",
        "signup_payment_id": <integer>,
        "product_version_number": <integer>,
        "payment_type": "<string>",
        "product_price_point_id": 2230827,
        "currency": "<string>",
        "customer": {
            "id": <integer>,
            "first_name": "<string>",
            "last_name": "<string>",
            "organization": null,
            "email": "<string>",
            "address": "<string>",
            "city": "<string>",
            "state": "<string>",
            "state_name": "<string>",
            "zip": "<string>",
            "country": "<string>",
            "country_name": "<string>"
        },
        "product": {
            "id": <integer>,
            "name": "<string>",
            "handle": "<string>",
            "description": "<string>",
            "interval": <integer>,
            "interval_unit": "<string>",
            "tax_code": "<string>",
            "version_number": <integer>,
            "default_product_price_point_id": <integer>,
            "product_price_point_id": <integer>,
            "product_price_point_name": "<string>"
        }
    }
}
```

### List Subscription

Please see documentation [here](https://developers.maxio.com/docs/api-docs/51c68dd4dcb2b-list-subscriptions)

**URL**

```bash
{{url}}/api/chargify/subscription
```

**Parameters**

```bash
{
    "page": 1,
    "per_page": 10,
}
```

**Method**

```bash
GET
```

**Headers**

```bash
{
    "Accept": "application/json"
}
```

**Sample Response**

```bash
{
  "status": true,
  "code": 200,
  "message": "Subscription list.",
  "result": [
    {
      "id: 72139201,
      "state": "active",
      "payment_collection_method": "automatic",
      "signup_payment_id": 1012591427,
      "product_version_number": 1,
      "payment_type": "credit_card",
      "product_price_point_id": 2230827,
      "currency": "AUD",
      "customer": {
        "id": 75199616,
        "first_name": "Patrick",
        "last_name": "Brewer",
        "organization": null,
        "email": "patrick.brewer@example.com",
        "address": "29 Sweeney Street",
        "city": "Emerald",
        "state": "NSW",
        "state_name": "New South Wales",
        "zip": "2003",
        "country": "AU",
        "country_name": "Australia"
      },
      "product": {
        "id": 6376249,
        "name": "Product-1",
        "handle": "product-1",
        "description": "Product 1 description here.",
        "interval": 1,
        "interval_unit": "month",
        "tax_code": "GST",
        "version_number": 1,
        "default_product_price_point_id": 2230827,
        "product_price_point_id": 2230827,
        "product_price_point_name": "Original"
      }
    }
  ]
}
```

### Update Subscription

Please see documentation [here](https://developers.maxio.com/docs/api-docs/28190f4cf4d11-update-subscription)

**Controller**

```bash
\JSCustom\Chargify\Http\Controllers\Subscriptions\ChargifySubscriptionController
```

**URL**

```bash
{{url}}/api/chargify/subscription/{{subscriptionID}}
```

**Form Data**

```bash
{
  "full_number": "<card_number>",
  "expiration_month": "<card_expiration_month> (i.e. 02)",
  "expiration_year": "<card_expiration_year> (i.e. 2025)"
}
```

**Method**

```bash
PUT
```

**Headers**

```bash
{
  "Accept": "application/json"
}
```

**Sample Response**

```bash
{
  "status": true,
  "code": 200,
  "message": "Subscription updated.",
  "result": {
    "id: 72139201,
    "state": "active",
    "payment_collection_method": "automatic",
    "signup_payment_id": 1012591427,
    "product_version_number": 1,
    "payment_type": "credit_card",
    "product_price_point_id": 2230827,
    "currency": "AUD",
    "customer": {
      "id": 75199616,
      "first_name": "Patrick",
      "last_name": "Brewer",
      "organization": null,
      "email": "patrick.brewer@example.com",
      "address": "29 Sweeney Street",
      "city": "Emerald",
      "state": "NSW",
      "state_name": "New South Wales",
      "zip": "2003",
      "country": "AU",
      "country_name": "Australia"
    },
    "product": {
      "id": 6376249,
      "name": "Product-1",
      "handle": "product-1",
      "description": "Product 1 description here.",
      "interval": 1,
      "interval_unit": "month",
      "tax_code": "GST",
      "version_number": 1,
      "default_product_price_point_id": 2230827,
      "product_price_point_id": 2230827,
      "product_price_point_name": "Original"
    }
}
```

### Read Subscription

Please see documentation [here](https://developers.maxio.com/docs/api-docs/8cff5c3170d4b-read-subscription)

**URL**

```bash
{{url}}/api/chargify/subscription/{{subscriptionID}}
```

**Method**

```bash
GET
```

**Headers**

```bash
{
  "Accept": "application/json"
}
```

**Sample Response**

```bash
{
  "status": true,
  "code": 200,
  "message": "Subscription details.",
  "result": {
    "id: 72139201,
    "state": "active",
    "payment_collection_method": "automatic",
    "signup_payment_id": 1012591427,
    "product_version_number": 1,
    "payment_type": "credit_card",
    "product_price_point_id": 2230827,
    "currency": "AUD",
    "customer": {
      "id": 75199616,
      "first_name": "Patrick",
      "last_name": "Brewer",
      "organization": null,
      "email": "patrick.brewer@example.com",
      "address": "29 Sweeney Street",
      "city": "Emerald",
      "state": "NSW",
      "state_name": "New South Wales",
      "zip": "2003",
      "country": "AU",
      "country_name": "Australia"
    },
    "product": {
      "id": 6376249,
      "name": "Product-1",
      "handle": "product-1",
      "description": "Product 1 description here.",
      "interval": 1,
      "interval_unit": "month",
      "tax_code": "GST",
      "version_number": 1,
      "default_product_price_point_id": 2230827,
      "product_price_point_id": 2230827,
      "product_price_point_name": "Original"
    }
  }
}
```