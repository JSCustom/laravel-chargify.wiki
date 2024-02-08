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
email:patrick.brewer@example.com
zip:2003
state:NSW
country:AU
city:Emerald
address:29 Sweeney Street
full_number:4111111111111111
expiration_month:10
expiration_year:2027
billing_zip:2003
billing_state:NSW
billing_country:AU
billing_city:Emerald
billing_address:29 Sweeney Street
}
```