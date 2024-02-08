## Subscription

**Features**

- Create Subscription
- List Subscription
- Update Subscription
- Read Subscription


**Models**

```bash
JSCustom\Chargify\Models\ChargifyCustomer
JSCustom\ Chargify\Models\ChargifyProduct
JSCustom\ Chargify\Models\ChargifySubscription
```

### Create Subscription

Please see documentation [here](https://developers.maxio.com/docs/api-docs/d571659cf0f24-create-subscription)

**Controller**

```bash
\JSCustom\Chargify\Http\Controllers\Subscriptions\ChargifySubscriptionController
```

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
    "activated_at": "2024-02-08T20:07:32+11:00",
    "created_at": "2024-02-08T20:07:31+11:00",
    "updated_at": "2024-02-08T20:07:32+11:00",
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
            "created_at": "2024-02-08T20:07:31+11:00",
            "updated_at": "2024-02-08T20:07:31+11:00",
            "reference": null,
            "address": "29 Sweeney Street",
            "address_2": null,
            "city": "Emerald",
            "state": "NSW",
            "state_name": "New South Wales",
            "zip": "2003",
            "country": "AU",
            "country_name": "Australia",
            "phone": null,
            "portal_invite_last_sent_at": null,
            "portal_invite_last_accepted_at": null,
            "verified": false,
            "portal_customer_created_at": null,
            "vat_number": null,
            "cc_emails": null,
            "tax_exempt": false,
            "parent_id": null,
            "locale": null
        },
        "product": {
            "id": 6376249,
            "name": "Self Guided 12 v2",
            "handle": "self-guided-12-2",
            "description": "12 month contract no upfront",
            "accounting_code": "",
            "request_credit_card": true,
            "expiration_interval": null,
            "expiration_interval_unit": "never",
            "created_at": "2022-11-23T19:29:48+11:00",
            "updated_at": "2022-11-24T13:46:31+11:00",
            "price_in_cents": 0,
            "interval": 1,
            "interval_unit": "month",
            "initial_charge_in_cents": null,
            "trial_price_in_cents": null,
            "trial_interval": null,
            "trial_interval_unit": "month",
            "archived_at": null,
            "require_credit_card": true,
            "return_params": "",
            "taxable": true,
            "update_return_url": "",
            "tax_code": "GST",
            "initial_charge_after_trial": false,
            "version_number": 1,
            "update_return_params": "",
            "default_product_price_point_id": 2230827,
            "request_billing_address": true,
            "require_billing_address": true,
            "require_shipping_address": true,
            "use_site_exchange_rate": true,
            "item_category": null,
            "product_price_point_id": 2230827,
            "product_price_point_name": "Original",
            "product_price_point_handle": "uuid:ea58a460-4d36-013b-c6f4-06de0fa030d9",
            "product_family": {
                "id": 2082888,
                "name": "Billing Plans",
                "description": null,
                "handle": "happy-hr-pty-ltd-billing-plans",
                "accounting_code": null,
                "created_at": "2022-03-25T02:12:05+11:00",
                "updated_at": "2022-03-25T02:12:05+11:00"
            },
            "public_signup_pages": [
                {
                    "id": 476269,
                    "return_url": "",
                    "return_params": "",
                    "url": "https://happy-hr-pty-ltd-sandbox-clone.chargifypay.com/subscribe/zpt46zr7njy3/self-guided-12-2",
                    "enabled": true,
                    "nickname": "",
                    "currency": "AUD"
                }
            ]
        },
        "credit_card": {
            "id": 56503890,
            "first_name": "Patrick",
            "last_name": "Brewer",
            "masked_card_number": "XXXX-XXXX-XXXX-1111",
            "card_type": "visa",
            "expiration_month": 10,
            "expiration_year": 2027,
            "customer_id": 75199616,
            "current_vault": "bogus",
            "vault_token": "1",
            "billing_address": "29 Sweeney Street",
            "billing_city": "Emerald",
            "billing_state": "NSW",
            "billing_zip": "2003",
            "billing_country": "AU",
            "customer_vault_token": null,
            "billing_address_2": null,
            "payment_type": "credit_card",
            "disabled": false,
            "site_gateway_setting_id": null,
            "gateway_handle": null
        },
        "group": null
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
  "code": 201,
  "message": "Subscription created.",
  "result": []
}
```