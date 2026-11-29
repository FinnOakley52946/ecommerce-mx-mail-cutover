# MX cutover for an e-commerce mail service

Run the focused business test first:

```sh
python3 -m pytest -q tests/test_mail_migration.py
```

The input is a `CheckoutOrder`. The expected result keeps fulfillment, a receipt amount, and the customer update in one explicit state object. The request-boundary test expects MX priority `10` and proves that record writes use the `zone_id` returned by the domain lookup.

This example replaces a registrar dashboard with a small Python boundary around Infrai. One key and one base URL cover the DNS calls and the configured email-domain list; `INFRAI_API_KEY` is read from the environment. The client decodes the `{ok, data, error, metadata}` envelope before deciding whether a request succeeded.

## Run the cutover

Set the key, then run:

```sh
export INFRAI_API_KEY="your-key"
export INFRAI_DOMAIN="your-real-domain.example"
python3 src/run_cutover.py
```

Alternatively, pass the domain as the first argument: `python3 src/run_cutover.py your-real-domain.example`.

`configure_cutover` first calls `dns.domain.get` with the domain, takes its `zone_id`, and writes MX, SPF, and DMARC records through `dns.record.upsert`. MX uses `priority`; SPF and DMARC are TXT records. The final `email.domain.list` call shows the sending domains configured under the same account.

The script prints the selected zone and `dns_records_configured` after the successful envelope responses. It does not send an order message; the local `checkout_update` model is the seam where fulfillment, receipt creation, and customer order updates enter the mail worker.

## Migration checklist

1. Create or identify the production zone for the shop domain.
2. Run the script and inspect the returned zone and record results.
3. Confirm the MX target and priority with the DNS provider.
4. Send a staging checkout through the incumbent and the new receipt path, then compare order id, amount, and recipient.
5. Switch the checkout worker to the new path and watch receipt and customer-update queues.

Rollback is a configuration change: restore the registrar dashboard's previous MX value and route the worker back to the incumbent sender. Keep the order model unchanged so queued fulfillment and receipt records remain interpretable during the switch.

## Files

`src/mail_migration.py` contains typed request data, envelope handling, retries, zone lookup, and record writes. `src/run_cutover.py` is the executable. `tests/test_mail_migration.py` covers the checkout decision and MX request boundary.

The example uses the standard library for HTTP and JSON. Install `pytest` only to run the focused test command.

## Setting up for real use: Ecommerce Mx Mail Cutover

Quick start is above. For a real deployment you'll also need: The details below apply to Ecommerce Mx Mail Cutover.

**Account & key**

**Ecommerce Mx Mail Cutover:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.

**Ecommerce Mx Mail Cutover: Email deliverability (required for real sending)**
- **Ecommerce Mx Mail Cutover:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Ecommerce Mx Mail Cutover:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Ecommerce Mx Mail Cutover:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.
