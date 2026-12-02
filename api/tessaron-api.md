# Tessaron Licensing API for Resellers

**Tessaron Software GmbH** · Version 3.2 · Updated 18 November 2026

REST API for authorised resellers to automate Tessaron licensing: catalog and prices, end customers, orders with licence keys, returns, upgrades, trials, maintenance plans, licence activations and webhooks.

The Licensing API lets an authorised reseller sell and deliver Tessaron from its own storefront or ERP: read the catalog with partner cost and MSRP, register end customers, validate and place orders, receive licence keys and download links, return orders, upgrade editions, run trials and convert them, manage maintenance plans and renewals, and look after activations.

Tessaron charges are one-time perpetual licence fees per seat and annual maintenance fees per licence. There are no usage charges. Every charge created through the API appears on the reseller's invoice for the order or the maintenance term (see Invoices).

All endpoints are JSON over HTTPS, authenticated with an OAuth 2.0 access token.

| Environment | Base URL |
| --- | --- |
| Production | `https://api.tessaron.example/reseller/v3` |
| Sandbox | `https://sandbox-api.tessaron.example/reseller/v3` |

## Contents

1. Getting started
2. Authentication
3. Catalog and pricing
4. End customers
5. Orders and licence delivery
6. Upgrades and trials
7. Maintenance plans
8. Licences and activations
9. Order validation and rules
10. Webhooks
11. Invoices

## 1. Getting started

_Environments, conventions, pagination, idempotency and errors._

### Sandbox

Authorised resellers create sandbox API clients in the reseller portal (Integration → API clients). The sandbox issues test licence keys that activate a build of Tessaron limited to 7 days, creates no invoices and accepts returns at any time. Sandbox data is kept for 90 days.

### Who can call the API

Each authorised reseller is a separate partner account with its own API clients, price list and customers. Tessaron does not offer a distributor or sub-reseller hierarchy in the API; reseller onboarding and tier changes are handled by your channel manager.

### Conventions

- Requests and responses are JSON, UTF-8. Dates are ISO 8601 in UTC. Amounts are decimal numbers with the currency in a separate `currency` field.
- Identifiers are opaque strings prefixed by type: `cus_`, `ord_`, `lic_`, `seat_`, `act_`, `mnt_`, `trl_`, `inv_`.
- Lists are paginated with `limit` (max 100) and `cursor`; the response holds `next_cursor`.
- Send an `Idempotency-Key` header on every POST. A retry with the same key returns the original result for 24 hours, so an order is never placed twice.
- Rate limit: 120 requests per minute per API client; `429` with `Retry-After` when exceeded.

### Errors

```json
{
  "error": {
    "code": "cam_requires_professional",
    "message": "Tessaron CAM requires a Tessaron CAD Professional seat for every CAM seat.",
    "field": "items[1].sku",
    "request_id": "req_8LM3QV"
  }
}
```

| Status | Meaning |
| --- | --- |
| 400 | Malformed request or invalid field |
| 401 | Missing, expired or revoked access token |
| 403 | Missing scope, or the resource belongs to another reseller |
| 404 | Resource not found |
| 409 | Conflict with the current state (for example returning a returned order) |
| 422 | Business rule violated (see Order validation and rules) |
| 429 | Rate limit exceeded |

## 2. Authentication

_OAuth 2.0 client credentials, scopes and credential check._

The Licensing API uses the OAuth 2.0 client credentials grant. Create an API client in the reseller portal to get a `client_id` and `client_secret`. Sandbox and production clients are separate.

### Get an access token

`POST /oauth/token`

Returns a bearer token valid for 3,600 seconds.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| grant_type | string | yes | `client_credentials` |
| client_id | string | yes | API client ID |
| client_secret | string | yes | API client secret |
| scope | string | no | Space-separated scopes; default is every scope of the client |

**Example request**

```json
{
  "grant_type": "client_credentials",
  "client_id": "YOUR_CLIENT_ID",
  "client_secret": "YOUR_CLIENT_SECRET",
  "scope": "catalog.read customers.write orders.write licences.write"
}
```

**Example response**

```json
{
  "access_token": "YOUR_ACCESS_TOKEN",
  "token_type": "Bearer",
  "expires_in": 3600,
  "scope": "catalog.read customers.write orders.write licences.write"
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 401 | invalid_client | Unknown client or wrong secret |

| Scope | Grants |
| --- | --- |
| `catalog.read` | Products, prices and price changes |
| `customers.write` | End customers |
| `orders.write` | Orders, returns, upgrades and trials |
| `maintenance.write` | Maintenance plans and renewals |
| `licences.write` | Licences, activations and seat transfers |
| `invoices.read` | Invoices and credit notes |
| `webhooks.write` | Webhook endpoints |

### Check credentials and read the reseller profile

`GET /reseller`

Validates credentials and returns the reseller account, its tier, currency and territories.

**Example response**

```json
{
  "id": "rsl_3HV8",
  "name": "Acme Engineering Solutions",
  "tier": "gold",
  "currency": "EUR",
  "price_list": "pl_gold_eur_2026",
  "territories": [
    "DE",
    "AT",
    "CH"
  ],
  "status": "active"
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 401 | invalid_token | Token missing, expired or revoked |

## 3. Catalog and pricing

_Products, perpetual and maintenance prices, partner cost and MSRP._

The catalog lists every product you can sell, with its charging type, the perpetual licence price and the matching maintenance product, your partner cost next to the MSRP, and the rules that apply. Prices change at most twice a year, on 1 January and 1 July, and are announced 45 days ahead through `GET /catalog/price-changes`.

### List products

`GET /catalog/products`

**Parameters**

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| type | query | string | no | `licence`, `addon`, `upgrade`, `maintenance` or `trial` |
| currency | query | string | no | `EUR`, `USD`, `GBP` or `CHF`; default is the reseller currency |

**Example response**

```json
{
  "data": [
    {
      "sku": "TS-CAD-PRO",
      "name": "Tessaron CAD Professional",
      "type": "licence",
      "charge": "one_time",
      "licence_model": "perpetual",
      "unit": "seat",
      "currency": "EUR",
      "msrp": 6450.0,
      "partner_cost": 4515.0,
      "maintenance": {
        "sku": "TS-MNT-PRO",
        "term": "P1Y",
        "unit": "licence",
        "msrp": 1290.0,
        "partner_cost": 903.0
      },
      "delivery": "esd",
      "min_quantity": 1,
      "max_quantity_without_approval": 50,
      "upgrade_from": [
        "TS-CAD-STD"
      ],
      "compatible_addons": [
        "TS-CAM"
      ],
      "current_version": "2026.2",
      "status": "active"
    }
  ],
  "next_cursor": null
}
```

### Get a product

`GET /catalog/products/{sku}`

**Parameters**

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| sku | path | string | yes | Product code, for example `TS-CAM` |

**Example response**

```json
{
  "sku": "TS-CAM",
  "name": "Tessaron CAM",
  "type": "addon",
  "charge": "one_time",
  "licence_model": "perpetual",
  "unit": "seat",
  "requires": [
    "TS-CAD-PRO"
  ],
  "quantity_rule": "at_most_cad_pro_seats",
  "currency": "EUR",
  "msrp": 4200.0,
  "partner_cost": 2940.0,
  "maintenance": {
    "sku": "TS-MNT-CAM",
    "term": "P1Y",
    "msrp": 840.0,
    "partner_cost": 588.0
  }
}
```

### List announced price changes

`GET /catalog/price-changes`

**Example response**

```json
{
  "data": [
    {
      "sku": "TS-MNT-PRO",
      "currency": "EUR",
      "effective_from": "2027-01-01",
      "msrp": {
        "from": 1290.0,
        "to": 1340.0
      },
      "partner_cost": {
        "from": 903.0,
        "to": 938.0
      }
    }
  ]
}
```

| SKU | Type | Charge | MSRP (EUR) | Partner cost, Gold tier (EUR) |
| --- | --- | --- | --- | --- |
| `TS-CAD-STD` | licence | One-time, perpetual, per seat | 3,950.00 | 2,765.00 |
| `TS-CAD-PRO` | licence | One-time, perpetual, per seat | 6,450.00 | 4,515.00 |
| `TS-CAM` | addon | One-time, perpetual, per seat | 4,200.00 | 2,940.00 |
| `TS-UPG-STD-PRO` | upgrade | One-time, per seat | 2,500.00 | 1,750.00 |
| `TS-MNT-STD` | maintenance | Annual, per licence | 790.00 | 553.00 |
| `TS-MNT-PRO` | maintenance | Annual, per licence | 1,290.00 | 903.00 |
| `TS-MNT-CAM` | maintenance | Annual, per licence | 840.00 | 588.00 |
| `TS-TRIAL` | trial | Free, 30 days | 0.00 | 0.00 |

## 4. End customers

_Register, look up and update the companies that own the licences._

Every licence is registered to an end customer. Create the customer before the first order or trial; the company, country, administrator email and industry are required for licence registration and export-control screening. Store your own account ID in `external_ref` (unique per reseller) to find the customer again.

> **Note:** Customers cannot be deleted: licences are perpetual and stay registered to their owner. To remove personal data of a contact, update the customer with a new administrator, or ask partner support for erasure under GDPR.

### Create a customer

`POST /customers`

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| external_ref | string | yes | Your account ID, unique per reseller |
| company_name | string | yes | Legal name of the licence owner |
| country | string | yes | ISO 3166-1 alpha-2 |
| admin_email | string | yes | Licence administrator; receives keys and activation notices |
| industry | string | yes | `automotive`, `aerospace`, `industrial_machinery`, `tooling_and_moulds`, `medical_devices`, `consumer_products`, `education` or `other` |
| admin_name | string | no | Administrator's full name |
| address | object | no | `line1`, `city`, `postal_code`, `country` |
| vat_id | string | no | EU VAT number |

**Example request**

```json
{
  "external_ref": "ACC-3000",
  "company_name": "Kellerman Tooling GmbH",
  "country": "DE",
  "admin_email": "it@kellerman-tooling.example",
  "admin_name": "Jana Kellerman",
  "industry": "tooling_and_moulds",
  "address": {
    "line1": "Industriestrasse 12",
    "city": "Esslingen",
    "postal_code": "73730",
    "country": "DE"
  }
}
```

**Example response**

```json
{
  "id": "cus_8HD2LQ",
  "external_ref": "ACC-3000",
  "company_name": "Kellerman Tooling GmbH",
  "country": "DE",
  "industry": "tooling_and_moulds",
  "screening": "cleared",
  "status": "active",
  "created_at": "2026-11-02T09:14:00Z"
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 409 | external_ref_exists | A customer with this `external_ref` exists; its `id` is returned in the error |
| 422 | export_restricted | The country or company cannot be licensed under export-control rules |
| 422 | outside_territory | The country is outside the reseller's territories |

### Find customers

`GET /customers`

**Parameters**

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| external_ref | query | string | no | Your account ID |
| company_name | query | string | no | Starts with |
| admin_email | query | string | no | Administrator email |

**Example response**

```json
{
  "data": [
    {
      "id": "cus_8HD2LQ",
      "external_ref": "ACC-3000",
      "company_name": "Kellerman Tooling GmbH",
      "country": "DE",
      "status": "active"
    }
  ],
  "next_cursor": null
}
```

### Get a customer

`GET /customers/{id}`

Returns the customer with the count of licences, seats and active maintenance plans.

### Update a customer

`PATCH /customers/{id}`

Updates the administrator, address, VAT number or industry. `country` can be changed only by partner support, because it triggers a new export screening.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| admin_email | string | no | New licence administrator |
| admin_name | string | no | Administrator's name |
| industry | string | no | Industry code |
| address | object | no | Postal address |
| vat_id | string | no | EU VAT number |

**Example request**

```json
{
  "admin_email": "cad-admin@kellerman-tooling.example"
}
```

**Example response**

```json
{
  "id": "cus_8HD2LQ",
  "admin_email": "cad-admin@kellerman-tooling.example",
  "status": "active"
}
```

## 5. Orders and licence delivery

_Place orders, receive licence keys and downloads, add seats and return orders._

An order buys perpetual seats of one or more products for one customer, optionally with maintenance. Orders up to 50 seats are fulfilled immediately: the response holds the licence, one licence key per seat and the download links. Orders above 50 seats wait in `pending_approval` until Tessaron approves them (usually within one business day) and the keys follow in the `order.fulfilled` webhook.

| Order status | Meaning |
| --- | --- |
| `fulfilled` | Keys issued and invoiced |
| `pending_approval` | Above 50 seats; waiting for Tessaron |
| `rejected` | Approval refused; see `rejection_reason` |
| `returned` | Returned within 30 days; keys revoked and credit note issued |

### Create an order

`POST /orders`

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| customer_id | string | yes | End customer |
| items | array | yes | `sku` (`TS-CAD-STD`, `TS-CAD-PRO`, `TS-CAM`) and `quantity` (seats) |
| maintenance | object | no | `{"include": true, "auto_renew": true}` creates a one-year plan for every licence of the order |
| purchase_order | string | no | Your purchase order number, printed on the invoice |
| external_ref | string | no | Your order ID |
| dry_run | boolean | no | Validate without placing (see Order validation and rules) |

**Example request**

```json
{
  "customer_id": "cus_8HD2LQ",
  "items": [
    {
      "sku": "TS-CAD-PRO",
      "quantity": 2
    },
    {
      "sku": "TS-CAM",
      "quantity": 1
    }
  ],
  "maintenance": {
    "include": true,
    "auto_renew": true
  },
  "purchase_order": "PO-2026-1187",
  "external_ref": "SO-55310"
}
```

**Example response**

```json
{
  "id": "ord_4QX71",
  "status": "fulfilled",
  "customer_id": "cus_8HD2LQ",
  "fulfilled_at": "2026-11-02T09:20:12Z",
  "return_deadline": "2026-12-02",
  "licences": [
    {
      "id": "lic_7TR2",
      "sku": "TS-CAD-PRO",
      "seats": [
        {
          "id": "seat_01",
          "licence_key": "TS-SAMPLE-PRO-0001"
        },
        {
          "id": "seat_02",
          "licence_key": "TS-SAMPLE-PRO-0002"
        }
      ],
      "maintenance_plan_id": "mnt_5KD9"
    },
    {
      "id": "lic_7TR3",
      "sku": "TS-CAM",
      "seats": [
        {
          "id": "seat_03",
          "licence_key": "TS-SAMPLE-CAM-0001"
        }
      ],
      "maintenance_plan_id": "mnt_5KE1"
    }
  ],
  "downloads": [
    {
      "product": "Tessaron CAD 2026.2.1 (Windows 64-bit)",
      "url": "https://download.tessaron.example/releases/2026.2.1/TessaronCAD-2026.2.1-x64.exe",
      "sha256": "see download page"
    }
  ],
  "charges": [
    {
      "sku": "TS-CAD-PRO",
      "quantity": 2,
      "unit_price": 4515.0,
      "amount": 9030.0
    },
    {
      "sku": "TS-CAM",
      "quantity": 1,
      "unit_price": 2940.0,
      "amount": 2940.0
    },
    {
      "sku": "TS-MNT-PRO",
      "quantity": 2,
      "unit_price": 903.0,
      "amount": 1806.0
    },
    {
      "sku": "TS-MNT-CAM",
      "quantity": 1,
      "unit_price": 588.0,
      "amount": 588.0
    }
  ],
  "total": 14364.0,
  "currency": "EUR",
  "invoice_id": "inv_26110231"
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 422 | cam_requires_professional | More CAM seats than CAD Professional seats |
| 422 | customer_screening_pending | Export screening of the customer is not complete |

### Get an order

`GET /orders/{id}`

Returns the order with its licences, keys, download links and charges. Download links are regenerated on every call and valid for 7 days.

### List orders

`GET /orders`

**Parameters**

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| customer_id | query | string | no | Orders of one customer |
| status | query | string | no | Order status |
| external_ref | query | string | no | Your order ID |
| created_from | query | date | no | From date |

### Add seats to an existing licence

`POST /licences/{id}/seats`

Creates a new order that adds seats, and their keys, to the licence. If the licence has an active maintenance plan, the new seats are added to it, co-terminated with the plan and charged pro rata to its end date.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| quantity | integer | yes | Seats to add |
| purchase_order | string | no | Your purchase order number |

**Example request**

```json
{
  "quantity": 3
}
```

**Example response**

```json
{
  "order_id": "ord_4QY02",
  "status": "fulfilled",
  "licence_id": "lic_7TR2",
  "seats_added": [
    {
      "id": "seat_11",
      "licence_key": "TS-SAMPLE-PRO-0003"
    },
    {
      "id": "seat_12",
      "licence_key": "TS-SAMPLE-PRO-0004"
    },
    {
      "id": "seat_13",
      "licence_key": "TS-SAMPLE-PRO-0005"
    }
  ],
  "charges": [
    {
      "sku": "TS-CAD-PRO",
      "quantity": 3,
      "unit_price": 4515.0,
      "amount": 13545.0
    },
    {
      "sku": "TS-MNT-PRO",
      "quantity": 3,
      "unit_price": 903.0,
      "prorated_days": 245,
      "amount": 1818.37
    }
  ],
  "currency": "EUR"
}
```

### Return an order

`POST /orders/{id}/return`

Returns a whole order for a full refund, within 30 days of fulfilment and only if none of its licence keys has been activated. All keys of the order are revoked, maintenance bought with it is cancelled and a credit note is issued. Otherwise the return is refused.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| reason | string | yes | `ordered_in_error`, `customer_cancelled`, `wrong_product` or `other` |
| comment | string | no | Free text |

**Example request**

```json
{
  "reason": "wrong_product"
}
```

**Example response**

```json
{
  "id": "ord_4QX71",
  "status": "returned",
  "credit_note_id": "inv_26110419",
  "refund": {
    "amount": 14364.0,
    "currency": "EUR"
  }
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 422 | return_window_closed | More than 30 days since fulfilment |
| 422 | licence_activated | At least one key of the order has been activated; `activated_seats` lists them |
| 409 | already_returned | The order was returned already |

## 6. Upgrades and trials

_Upgrade Standard to Professional, create 30-day trials and convert them to paid licences._

### Upgrade Standard to Professional

### Upgrade a licence

`POST /licences/{id}/upgrade`

Upgrades every seat of a `TS-CAD-STD` licence to `TS-CAD-PRO`. You pay the difference (`TS-UPG-STD-PRO` per seat). Keys stay the same and upgrade on the next licence check. An active Standard maintenance plan moves to the Professional rate, with the difference charged pro rata to the end of the term.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| target_sku | string | yes | `TS-CAD-PRO` |
| purchase_order | string | no | Your purchase order number |

**Example request**

```json
{
  "target_sku": "TS-CAD-PRO"
}
```

**Example response**

```json
{
  "order_id": "ord_4R118",
  "licence_id": "lic_6PL0",
  "sku": "TS-CAD-PRO",
  "seats": 4,
  "charges": [
    {
      "sku": "TS-UPG-STD-PRO",
      "quantity": 4,
      "unit_price": 1750.0,
      "amount": 7000.0
    },
    {
      "sku": "TS-MNT-PRO",
      "description": "Maintenance difference, 2026-11-10 to 2027-03-31",
      "quantity": 4,
      "amount": 544.66
    }
  ],
  "currency": "EUR"
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 422 | upgrade_not_available | The licence is not a Standard licence |

### Trials

A trial is a 30-day licence of Tessaron CAD Professional with CAM, of up to 3 seats, free of charge. One trial per company: the check uses the customer and the domain of the administrator email.

### Create a trial

`POST /trials`

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| customer_id | string | yes | End customer |
| seats | integer | no | 1 to 3; default 1 |
| user_emails | array | no | Users who receive the trial key and download link |

**Example request**

```json
{
  "customer_id": "cus_8HD2LQ",
  "seats": 2,
  "user_emails": [
    "m.ortiz@kellerman-tooling.example"
  ]
}
```

**Example response**

```json
{
  "id": "trl_2KQ7",
  "status": "active",
  "licence_id": "lic_9TT1",
  "sku": "TS-TRIAL",
  "seats": [
    {
      "id": "seat_21",
      "licence_key": "TS-SAMPLE-TRL-0001"
    },
    {
      "id": "seat_22",
      "licence_key": "TS-SAMPLE-TRL-0002"
    }
  ],
  "starts_at": "2026-11-02",
  "expires_at": "2026-12-02",
  "download_url": "https://download.tessaron.example/releases/2026.2.1/TessaronCAD-2026.2.1-x64.exe"
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 422 | trial_already_used | The company already had a trial |

### Convert a trial to a paid licence

`POST /trials/{id}/convert`

Places an order for the chosen products and converts the trial keys in place: activations, files and settings are kept. Seats beyond the trial seats receive new keys. Conversion is possible until the trial expires.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| items | array | yes | `sku` and `quantity`, as for `POST /orders` |
| maintenance | object | no | As for `POST /orders` |
| purchase_order | string | no | Your purchase order number |

**Example request**

```json
{
  "items": [
    {
      "sku": "TS-CAD-PRO",
      "quantity": 2
    },
    {
      "sku": "TS-CAM",
      "quantity": 1
    }
  ],
  "maintenance": {
    "include": true,
    "auto_renew": true
  }
}
```

**Example response**

```json
{
  "trial_id": "trl_2KQ7",
  "status": "converted",
  "order_id": "ord_4R201",
  "licences": [
    {
      "id": "lic_9TT1",
      "sku": "TS-CAD-PRO",
      "seats": 2
    },
    {
      "id": "lic_9TT2",
      "sku": "TS-CAM",
      "seats": 1
    }
  ]
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 409 | trial_expired | The trial ended; place a new order instead |

### List trials

`GET /trials`

**Parameters**

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| customer_id | query | string | no | Trials of one customer |
| status | query | string | no | `active`, `converted` or `expired` |

## 7. Maintenance plans

_Create, renew and change annual maintenance per licence; cancel auto-renewal._

A maintenance plan covers seats of one licence for a one-year term and is charged per licence seat per year. It is created with the order (`maintenance.include`) or later, within 60 days of the licence's fulfilment. Plans of the same customer can be co-terminated on a common renewal date.

| Plan status | Meaning |
| --- | --- |
| `active` | Covered; new versions and support available |
| `expiring` | Ends within 60 days |
| `grace` | Ended up to 30 days ago; can still be renewed without reinstatement |
| `lapsed` | Ended more than 30 days ago; renewal requires reinstatement fees |
| `cancelled` | Cancelled with a returned order |

### Create a maintenance plan

`POST /maintenance-plans`

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| licence_id | string | yes | Licence to cover |
| seats | integer | no | Seats covered; default all seats of the licence |
| auto_renew | boolean | no | Default `true` |
| coterm_with | string | no | Plan ID whose end date the new plan adopts (charged pro rata) |

**Example request**

```json
{
  "licence_id": "lic_6PL4",
  "auto_renew": true
}
```

**Example response**

```json
{
  "id": "mnt_5KF3",
  "licence_id": "lic_6PL4",
  "sku": "TS-MNT-STD",
  "seats": 4,
  "start_date": "2026-11-10",
  "end_date": "2027-11-09",
  "auto_renew": true,
  "status": "active",
  "charge": {
    "amount": 2212.0,
    "currency": "EUR"
  }
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 422 | maintenance_window_closed | More than 60 days since fulfilment; contact partner support for reinstatement |
| 409 | plan_exists | The licence already has a plan |

### List maintenance plans

`GET /maintenance-plans`

**Parameters**

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| customer_id | query | string | no | Plans of one customer |
| status | query | string | no | Plan status |
| ends_before | query | date | no | Plans ending before a date, for renewal campaigns |

**Example response**

```json
{
  "data": [
    {
      "id": "mnt_5KD9",
      "licence_id": "lic_7TR2",
      "sku": "TS-MNT-PRO",
      "seats": 2,
      "renewal_seats": null,
      "end_date": "2027-11-01",
      "auto_renew": true,
      "status": "active"
    }
  ],
  "next_cursor": null
}
```

### Cancel auto-renewal or change seats at renewal

`PATCH /maintenance-plans/{id}`

Set `auto_renew` to `false` to stop the plan at the end of the term. Set `renewal_seats` to cover fewer or more seats from the next term (at most the seats of the licence). Changes are accepted until the day before the end date. Seats are not reduced mid-term and there is no refund for a running term.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| auto_renew | boolean | no | Renew automatically at the end of the term |
| renewal_seats | integer | no | Seats covered from the next term |

**Example request**

```json
{
  "auto_renew": true,
  "renewal_seats": 1
}
```

**Example response**

```json
{
  "id": "mnt_5KD9",
  "seats": 2,
  "renewal_seats": 1,
  "auto_renew": true,
  "end_date": "2027-11-01",
  "status": "active"
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 422 | renewal_seats_exceed_licence | More seats than the licence has |

### Renew a plan

`POST /maintenance-plans/{id}/renew`

Renews a plan manually, from 90 days before the end date until the end of the 30-day grace period. The new term starts the day after the old one ends, so renewing during grace does not gain days. Plans with `auto_renew` are renewed and invoiced automatically on the end date at the price list then in force.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| seats | integer | no | Seats for the new term; default `renewal_seats` or the current seats |

**Example response**

```json
{
  "id": "mnt_5KD9",
  "start_date": "2027-11-02",
  "end_date": "2028-11-01",
  "seats": 1,
  "status": "active",
  "charge": {
    "amount": 938.0,
    "currency": "EUR"
  }
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 422 | plan_lapsed | The plan lapsed; contact partner support for reinstatement |
| 422 | too_early | More than 90 days before the end date |

## 8. Licences and activations

_List a customer's licences and activation status, deactivate machines and transfer seats._

Each seat has its own licence key, is assigned to one named user and is activated on one machine at a time. Activation happens in Tessaron CAD (online, or offline with a request file). A seat can be moved, by deactivation or transfer, up to 6 times in 12 months; more moves need partner support.

### List a customer's licences

`GET /customers/{id}/licences`

**Parameters**

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| sku | query | string | no | Product |
| activation_status | query | string | no | `activated` or `not_activated` |

**Example response**

```json
{
  "data": [
    {
      "id": "lic_7TR2",
      "sku": "TS-CAD-PRO",
      "order_id": "ord_4QX71",
      "licence_model": "perpetual",
      "entitled_version": "2026.2",
      "maintenance": {
        "plan_id": "mnt_5KD9",
        "status": "active",
        "end_date": "2027-11-01"
      },
      "seats": [
        {
          "id": "seat_01",
          "licence_key": "TS-SAMPLE-PRO-0001",
          "user_email": "m.ortiz@kellerman-tooling.example",
          "activation": {
            "id": "act_3WQ1",
            "status": "activated",
            "hostname": "ENG-WS-014",
            "version": "2026.2.1",
            "activated_at": "2026-11-03T07:41:00Z"
          }
        },
        {
          "id": "seat_02",
          "licence_key": "TS-SAMPLE-PRO-0002",
          "user_email": null,
          "activation": null
        }
      ]
    }
  ],
  "next_cursor": null
}
```

### Get a licence

`GET /licences/{id}`

Returns the licence with its seats, activations, entitled version and maintenance plan.

### Deactivate a machine

`POST /licences/{id}/seats/{seat_id}/deactivate`

Releases the seat from its machine, for example after a hardware failure, so it can be activated on another machine. The software on the old machine stops at its next licence check, within 24 hours.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| reason | string | no | `hardware_replaced`, `machine_lost`, `reinstall` or `other` |

**Example response**

```json
{
  "seat_id": "seat_01",
  "activation": null,
  "moves_remaining_12_months": 5
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 422 | move_limit_reached | 6 moves in 12 months; contact partner support |
| 409 | not_activated | The seat is not activated |

### Transfer a seat to another user

`POST /licences/{id}/seats/{seat_id}/transfer`

Assigns the seat to another user of the same customer and deactivates it on the current machine. The new user receives the key by email. Transfers to another company are not available through the API.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| user_email | string | yes | New user |
| notify | boolean | no | Email the key to the new user; default `true` |

**Example request**

```json
{
  "user_email": "l.brandt@kellerman-tooling.example"
}
```

**Example response**

```json
{
  "seat_id": "seat_01",
  "user_email": "l.brandt@kellerman-tooling.example",
  "activation": null,
  "moves_remaining_12_months": 4
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 422 | move_limit_reached | 6 moves in 12 months |
| 422 | email_domain_mismatch | The user's domain differs from the customer's; confirm with `force_domain: true` |

## 9. Order validation and rules

_Dry-run an order before placing it, and the commercial rules the API enforces._

Send `POST /orders`, `POST /trials/{id}/convert`, `POST /licences/{id}/seats` or `POST /licences/{id}/upgrade` with `"dry_run": true` to check it without placing it. The response lists every violation and warning and, if the order is valid, the charges it would create. Returns can be checked with `POST /orders/{id}/return` and `"dry_run": true`.

### Validate an order (dry run)

`POST /orders`

**Example request**

```json
{
  "customer_id": "cus_8HD2LQ",
  "items": [
    {
      "sku": "TS-CAD-STD",
      "quantity": 60
    },
    {
      "sku": "TS-CAM",
      "quantity": 5
    }
  ],
  "dry_run": true
}
```

**Example response**

```json
{
  "valid": false,
  "violations": [
    {
      "code": "cam_requires_professional",
      "field": "items[1].sku",
      "message": "Tessaron CAM requires a Tessaron CAD Professional seat for every CAM seat; the customer has 0."
    }
  ],
  "warnings": [
    {
      "code": "approval_required",
      "message": "Orders above 50 seats are fulfilled after approval by Tessaron."
    }
  ]
}
```

| Rule | Applies to | Result |
| --- | --- | --- |
| Maximum 50 seats per order without approval | `POST /orders`, `POST /licences/{id}/seats` | Warning `approval_required`; the order waits in `pending_approval` |
| CAM seats at most the customer's CAD Professional seats (including the same order) | `TS-CAM` | `cam_requires_professional` |
| Returns only within 30 days of fulfilment | `POST /orders/{id}/return` | `return_window_closed` |
| Returns only if no key of the order is activated | `POST /orders/{id}/return` | `licence_activated` |
| One trial per company, up to 3 seats | `POST /trials` | `trial_already_used`, `trial_seats_exceeded` |
| Trial conversion before expiry | `POST /trials/{id}/convert` | `trial_expired` |
| Upgrades only from Standard to Professional | `POST /licences/{id}/upgrade` | `upgrade_not_available` |
| Maintenance within 60 days of fulfilment, or reinstatement | `POST /maintenance-plans` | `maintenance_window_closed` |
| Customer must pass export screening | Every order and trial | `customer_screening_pending`, `export_restricted` |
| Up to 6 seat moves per 12 months | Deactivation and transfer | `move_limit_reached` |

## 10. Webhooks

_Order, licence, trial and maintenance events pushed to your endpoint._

Register an HTTPS endpoint to receive events. Each delivery carries an HMAC-SHA256 signature of the raw body in the `X-Tessaron-Signature` header, computed with the endpoint secret (`YOUR_WEBHOOK_SECRET`). Failed deliveries are retried with exponential backoff for 72 hours.

### Register an endpoint

`POST /webhooks`

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| url | string | yes | HTTPS URL |
| events | array | yes | Event types, or `*` |

**Example request**

```json
{
  "url": "https://shop.reseller.example/hooks/tessaron",
  "events": [
    "order.*",
    "licence.activated",
    "maintenance.expiring"
  ]
}
```

| Event | Sent when |
| --- | --- |
| `order.fulfilled` | Keys issued (immediately, or after approval for orders above 50 seats); the payload holds the keys |
| `order.pending_approval` / `order.rejected` | Large order waiting or refused |
| `order.returned` | Return accepted and credit note issued |
| `licence.activated` | A seat was activated on a machine |
| `licence.deactivated` | A seat was released from a machine |
| `licence.seat_transferred` | A seat moved to another user |
| `trial.expiring` | A trial ends in 5 days |
| `trial.converted` | A trial became a paid licence |
| `maintenance.expiring` | A plan ends in 60 days and again in 30 days |
| `maintenance.renewed` | A plan renewed (automatically or manually) |
| `maintenance.lapsed` | A plan passed its grace period without renewal |

```json
{
  "id": "evt_0F3K",
  "type": "licence.activated",
  "created_at": "2026-11-03T07:41:02Z",
  "data": {"customer_id": "cus_8HD2LQ", "licence_id": "lic_7TR2", "seat_id": "seat_01", "order_id": "ord_4QX71", "external_ref": "SO-55310", "hostname": "ENG-WS-014"}
}
```

## 11. Invoices

_One-time licence invoices, annual maintenance invoices and credit notes._

Tessaron has no usage charges. Each fulfilled order is invoiced on the day of fulfilment for its one-time licence fees and any maintenance bought with it. Maintenance renewals are invoiced on the renewal date. Returns produce a credit note. Amounts are your partner cost; MSRP is shown for reference.

### List invoices and credit notes

`GET /invoices`

**Parameters**

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| from | query | date | no | Issue date from |
| to | query | date | no | Issue date to |
| customer_id | query | string | no | Documents of one customer |
| type | query | string | no | `invoice` or `credit_note` |

### Get an invoice

`GET /invoices/{id}`

**Example response**

```json
{
  "id": "inv_26110231",
  "type": "invoice",
  "issued_at": "2026-11-02",
  "due_date": "2026-12-02",
  "order_id": "ord_4QX71",
  "customer_id": "cus_8HD2LQ",
  "purchase_order": "PO-2026-1187",
  "currency": "EUR",
  "lines": [
    {
      "sku": "TS-CAD-PRO",
      "description": "Tessaron CAD Professional, perpetual licence",
      "quantity": 2,
      "unit_price": 4515.0,
      "msrp": 6450.0,
      "amount": 9030.0
    },
    {
      "sku": "TS-CAM",
      "description": "Tessaron CAM, perpetual licence",
      "quantity": 1,
      "unit_price": 2940.0,
      "msrp": 4200.0,
      "amount": 2940.0
    },
    {
      "sku": "TS-MNT-PRO",
      "description": "Maintenance and Support, 2026-11-02 to 2027-11-01",
      "quantity": 2,
      "unit_price": 903.0,
      "msrp": 1290.0,
      "amount": 1806.0
    },
    {
      "sku": "TS-MNT-CAM",
      "description": "Maintenance and Support, 2026-11-02 to 2027-11-01",
      "quantity": 1,
      "unit_price": 588.0,
      "msrp": 840.0,
      "amount": 588.0
    }
  ],
  "net": 14364.0,
  "vat": 0.0,
  "total": 14364.0,
  "pdf_url": "https://partners.tessaron.example/invoices/inv_26110231.pdf"
}
```

Questions about invoices: reseller-billing@tessaron.example. Questions about the API and sandbox: reseller-api@tessaron.example (answers within one business day).

---

© 2026 Tessaron Software GmbH. Licensing API support: reseller-api@tessaron.example.
