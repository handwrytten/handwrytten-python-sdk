# Changelog

All notable changes to the Handwrytten Python SDK will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.8.0] - 2026-12-16

### Added

- **Box wraps**: `client.box_wraps.list(bundle_id=None)` returns the wraps your gift boxes can ship in, from `GET /box-wraps`. It returns a `BoxWrapCatalog` with `wraps`, a list of `BoxWrap` objects (`id`, `name`, `description`, `preview_url`, `bundle_ids`), and `defaults`, which maps each gift box ID to the wrap used when you don't pick one. `BoxWrap` and `BoxWrapCatalog` are exported from the package.
- `box_wrap_id` parameter on `client.orders.send()`, `client.orders.send_single()` and `client.basket.add_order()`. It requires `bundle_id`; without it, the gift box's default wrap is used.

## [1.7.1] - 2026-10-30

### Fixed

- `client.orders.get()` (and the `handwrytten orders get` CLI command) called `orders/get/{id}`, which does not exist. It now calls `GET orders/details?id=` and returns the order from its `order` envelope; the full API order (`card_name`, `address_from`, `price`, `childs`, etc.) is in `raw`. It also accepts an `int` ID, such as the `order_id` from `send_single()`.

## [1.7.0] - 2026-10-30

### Added

- `client.orders.send_single()` creates and pays for one order in a single call (`POST orders/singleStepOrder`) without using the account's shared basket. It takes `font_label` (the font's `label`) and one inline recipient.
- `HttpClient.post_non_idempotent()` for POSTs that must not be repeated.

### Changed

- **Order-creating calls are no longer retried after an ambiguous failure.** `orders.send()`, `orders.send_single()`, `basket.add_order()` and `basket.send()` now raise on the first 5xx, timeout or connection error instead of retrying up to `max_retries` times. The server may already have created or paid the order, and a retry could mail a duplicate card. A 429 is still retried. Other requests are unchanged.

## [1.6.0] - 2026-10-27

### Added

- **Gift boxes (bundles)**: `client.bundles.list()` returns the gift boxes (cookie boxes, etc.) available to your account, from `GET /bundles/list`. It returns an empty list if your account cannot purchase gift boxes.
- **Bundle model**: new `Bundle` dataclass (`id`, `name`, `description`, `price`, `delivery_cost`, `image_url`) exported from the package.
- `bundle_id` parameter on `client.orders.send()` and `client.basket.add_order()`. Gift boxes are US-only and cannot be combined with `insert_id` or `denomination_id`; the API rejects those orders.

## [1.5.0] - 2026-09-23

Note: 1.4.0 is recorded below but was never published to PyPI. Upgrading from 1.3.2 picks up both sets of changes.

### Changed

- **Minimum Python is now 3.10.** Python 3.8 and 3.9 are past end-of-life; dropping them removes the legacy license-metadata workaround and lets the type checker run on every supported version. Python 3.14 is now tested in CI.
- Tolerate non-numeric `credits`, gift-card `amount` and country `id`/`delivery_cost` values from the API instead of raising during model construction.
- Derive the `User-Agent` header from the package version instead of a hard-coded string.
- Pin ruff's rule set and clear all outstanding lint and type-check findings so CI enforces them again.

### Fixed

- Explicitly package the `py.typed` marker and declare license metadata as an SPDX expression.
- Preserve zero gift-card amounts and normalize numeric-string amounts and user credits to numbers, matching JavaScript.
- Preserve file contents across multipart upload retries.
- Add `DELIVERY_CONFIRMATION` and `CASS_VALIDATION` aliases shared with JavaScript.
- Expand shared regression fixtures to cover all 12 resources / 44 public methods and numeric response fields.
- Fix country-list envelope parsing and replace the nonexistent states endpoint with the selected country’s nested states.
- Fix card lookup endpoint and response unwrapping, retaining card dimensions.
- Fix category lookup endpoint/envelope while retaining dictionary results.
- Correct country codes and expose country ID, aliases and delivery cost.
- Support snake_case stamp envelopes, preserve QR raw responses, and avoid mutating basket inputs.

See [SDK-PARITY.md](SDK-PARITY.md) for the cross-SDK review and validation scope.

## [1.4.0] - 2026-04-22

### Added

- **Stamp options** — `client.shipping.stamp_options()` returns available postal stamp options (e.g. First Class vs. Presorted) from `GET /shipping/stampOptions`
- **StampOption model** — new `StampOption` dataclass exported from the package
- `stamp_option_id` parameter on `client.orders.send()` and `client.basket.add_order()` — applies to US mail; ignored for international
- **DeliveryConfirmation constants** — new `DeliveryConfirmation` class exported with `NONE` (0), `CONFIRMATION` (1), `CASS_ONLY` (2) for the widened `delivery_confirmation` parameter

### Changed

- `delivery_confirmation` on `client.orders.send()` and `client.basket.add_order()` now accepts an `int` (`0` none, `1` delivery confirmation, `2` CASS validation only) in addition to `bool`. Booleans remain backward compatible — `False` maps to `0`, `True` maps to `1`.
- `client.orders.send()` now rejects mixing saved-address IDs with full addresses in the `recipient` list. The API treats the two modes differently (top-level `message`/`wishes` for IDs, per-row for full addresses), so the SDK raises `ValueError` up front rather than producing undefined server behavior. Pass either all IDs or all full addresses.
- `client.basket.add_order()` now raises `ValueError` if both `addresses` and `address_ids` are passed, for the same reason.

## [1.2.0] - 2026-02-20

### Added

- **Gift card denominations** — `GiftCard` now includes a `denominations` list with price points (id, nominal value, price)
- **Denomination model** — new `Denomination` dataclass exported from the package
- **Signature model** — new `Signature` dataclass for saved handwriting signatures
- `client.auth.list_signatures()` — list the user's saved handwriting signatures
- `client.custom_cards.get(card_id)` — get details of a custom card
- `client.orders.list_past_baskets(page)` — list previously submitted baskets
- `client.address_book.delete_recipient(address_id, address_ids)` — delete saved recipient addresses (single or batch)
- `client.address_book.delete_sender(address_id, address_ids)` — delete saved sender addresses (single or batch)
- `client.inserts.list(include_historical)` — optional flag to include historical inserts

### Fixed

- Gift card list now correctly extracts items from `gcards` key in API response
- Inserts list now correctly extracts items from `inserts` key in API response

## [1.1.0] - 2026-02-18

### Added

- **Basket management methods** on `client.basket`:
  - `remove(basket_id)` — remove a single item from the basket (`basket/remove`)
  - `clear()` — remove all items from the basket (`basket/clear`)
  - `list()` — list all basket items with totals and pricing (`basket/allNew`)
  - `get_item(basket_id)` — fetch details for a single basket item (`basket/item`)
  - `count()` — get the number of items currently in the basket (`basket/count`)
- `examples/example.py` demonstrating the full basket workflow (inspect, remove, clear)

## [1.0.0] - 2025-02-13

### Added

- **Python SDK** with full Handwrytten API v2 coverage
  - Authentication (`client.auth`)
  - Cards and custom cards (`client.cards`, `client.custom_cards`)
  - Handwriting fonts (`client.fonts`)
  - Orders with single-step and batch sending (`client.orders`)
  - Gift cards, inserts, QR codes (`client.gift_cards`, `client.inserts`, `client.qr_codes`)
  - Address book with countries and states (`client.address_book`)
  - Basket workflow (`client.basket`)
  - Prospecting (`client.prospecting`)
- **CLI tool** (`handwrytten`) with commands:
  - `send` — send notes to single recipients or batch from CSV with `{{field}}` personalization
  - `cards list/get`, `fonts list`, `orders list/get` — browse API resources
  - `gift-cards list`, `inserts list` — browse accessories
  - `address countries/states` — address lookup
  - `account login/whoami/logout` — credential management
- Typed data models with `raw` dict access for unmapped fields
- Automatic retries with exponential backoff for 429s, 5xx, and connection errors
- Idempotency key support on all write operations
- Structured error hierarchy: `AuthenticationError`, `BadRequestError`, `NotFoundError`, `RateLimitError`, `ServerError`
- `--json` output flag on all CLI commands
- `--dry-run` mode for `send` command
- Smart CSV column name normalization (e.g. `first_name` → `firstName`)
- Freeform address string parsing
