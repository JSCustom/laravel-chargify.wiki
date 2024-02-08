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

### Create Subscription

Please see documentation [here](https://developers.maxio.com/docs/api-docs/d571659cf0f24-create-subscription)

**URL**

```bash
{{url}}/api/chargify/subscription
```

**Form Data**

```bash
{
    "first_name": "< string >",
    "last_name": "< string >",
    "email": "< string >",
    "organization": "< string >",
    "zip": "< string >",
    "state": "< string >",
    "country": "< string >",
    "city": "< string >",
    "address": "< string >",
    "phone": "< string >",
    "reference": "< string >"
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
        "first_name": "Wade",
        "last_name": "Wilson",
        "email": "wade.wilson@example.com",
        "cc_emails": null,
        "organization": null,
        "reference": "man",
        "id": 75206568,
        "created_at": "2024-02-09T02:02:23+11:00",
        "updated_at": "2024-02-09T02:02:23+11:00",
        "address": "29 Sweeney Street",
        "address_2": null,
        "city": "Emerald",
        "state": "NSW",
        "state_name": "New South Wales",
        "zip": "2003",
        "country": "AU",
        "country_name": "Australia",
        "phone": null,
        "verified": false,
        "portal_customer_created_at": null,
        "portal_invite_last_sent_at": null,
        "portal_invite_last_accepted_at": null,
        "tax_exempt": false,
        "vat_number": null,
        "parent_id": null,
        "locale": null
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
  "product_handle": "<product_handle>",
  "first_name": "<first_name>",
  "last_name": "<last_name>",
  "email": "<email_address>",
  "zip": "<zip_code>",
  "state": "<state>",
  "country": "<country>",
  "city": "<city>",
  "address": "<address_line>",
  "full_number": "<card_number>",
  "expiration_month": "<card_expiration_month> (i.e. 02)",
  "expiration_year": "<card_expiration_year> (i.e. 2025)",
  "billing_zip": "<billing_zip_code>",
  "billing_state": "<billing_state>",
  "billing_country": "<billing_country>",
  "billing_city": "<billing_city>",
  "billing_address": "<billing_address_line>"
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

### List Subscription

Please see documentation [here](https://developers.maxio.com/docs/api-docs/51c68dd4dcb2b-list-subscriptions)

**Controller**

```bash
\JSCustom\Chargify\Http\Controllers\Subscriptions\ChargifySubscriptionController
```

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

**Controller**

```bash
\JSCustom\Chargify\Http\Controllers\Subscriptions\ChargifySubscriptionController
```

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