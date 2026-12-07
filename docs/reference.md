# GoCardless integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `gocardless`
- Class: `Modules\PaymentGateways\Gocardless\GocardlessGateway`
- Installed path: `modules/payment-gateways/gocardless/GocardlessGateway.php`

## Features

- `webhooks` — signed webhook notifications

## Settings

- `access_token` (password), required — Access Token. Create a read-write access token in the GoCardless dashboard under Developers > Create > Access token. Use a sandbox token with test mode on and a live token with test mode off.
- `webhook_secret` (password), required — Webhook Secret. Create a webhook endpoint in Developers > Create > Webhook endpoint pointing to /webhooks/gocardless on this site, then paste its secret here. Payments are only marked paid once GoCardless confirms them, usually a few working days later.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
