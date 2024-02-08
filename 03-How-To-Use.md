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
  "product_handle": "PRODUCT_HANDLE",
  "first_name": "FIRST_NAME",
  "last_name": "LAST_NAME",
  "email": "EMAIL_ADDRESS",
  "zip": "ZIP_CODE",
  "state": "STATE",
  "country": "COUNTRY",
  "city": "CITY",
  "address": "ADDRESS_LINE",
  "full_number": "CARD_NUMBER",
  "expiration_month": "CARD_EXPIRATION_MONTH (i.e. 02)",
  "expiration_year": "CARD_EXPIRATION_YEAR (i.e. 2025)",
  "billing_zip": "BILLING_ZIP_CODE",
  "billing_state": "BILLING_STATE",
  "billing_country": "BILLING_COUNTRY",
  "billing_city": "BILLING_CITY",
  "billing_address": "BILLING_ADDRESS_LINE"
}
```