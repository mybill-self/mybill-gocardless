# GoCardless for MyBill

Bank payments through GoCardless: Pay by Bank for GBP and EUR, one-off Direct Debit for the other currencies. Bank debits take a few working days to confirm.

This is the official GoCardless payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- GoCardless website: https://gocardless.com
- GoCardless API documentation: https://docs.gocardless.com/docs/api-reference/billing-request

## What it does

- Signed webhook notifications

## Supported currencies

GBP, EUR, AUD, NZD, CAD, USD, SEK and DKK

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **GoCardless** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the GoCardless credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Access Token | password | Yes |
| Webhook Secret | password | Yes |

- **Access Token** — Create a read-write access token in the GoCardless dashboard under Developers > Create > Access token. Use a sandbox token with test mode on and a live token with test mode off.
- **Webhook Secret** — Create a webhook endpoint in Developers > Create > Webhook endpoint pointing to /webhooks/gocardless on this site, then paste its secret here. Payments are only marked paid once GoCardless confirms them, usually a few working days later.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-gocardless/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
