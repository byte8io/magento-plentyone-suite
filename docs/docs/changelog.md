---
sidebar_position: 98
title: Changelog
description: Release history for Mage2Plenty connector
---

# Changelog

All notable changes to the Mage2Plenty connector. This project follows [Semantic Versioning](https://semver.org/).

:::tip Latest Release
**v4.8.0** - 2026-12-22 | limit how often the same error is emailed in batch summaries
:::













































































































## module-profile-notification v3.1.0

**Released:** 2026-12-22

### ✨ New Features

- limit how often the same error is emailed in batch summaries

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v3.1.0)

---

## module-plenty-order v3.4.1

**Released:** 2026-12-22

### 🐛 Bug Fixes

- remove order items that PlentyONE no longer returns on re-collect

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v3.4.1)

---

## module-profile v4.1.1

**Released:** 2026-12-16

### 🐛 Bug Fixes

- schedule the profile history cleanup cron again

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v4.1.1)

---

## module-plenty-order v3.4.0

**Released:** 2026-12-16

### ✨ New Features

- detect orders shipped in PlentyONE that have no Magento shipment
- add per-payment-method payment-received invoice rules to order import

### 🐛 Bug Fixes

- turn the collected-payment cancellation guard off by default
- do not block cancellation for payments that were only authorised
- add missing retry settings to the order import profile form
- book order export payments by method of payment instead of last row

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v3.4.0)

---

## module-plenty-attribute v3.0.3

**Released:** 2026-12-16

### 🐛 Bug Fixes

- declare SoftCommerce alias on DeleteManufacturerDataAfterCasingFix

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v3.0.3)

---

## module-core v3.6.0

**Released:** 2026-12-16

### ✨ New Features

- mask credentials and personal data in connector logs

### 🐛 Bug Fixes

- mask personal data inside serialised request and response bodies in logs
- seed patch_list with Byte8 patch names before legacy-aliased patches run

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v3.6.0)

---

## module-profile-notification v3.0.1

**Released:** 2026-11-16

### 🐛 Bug Fixes

- move notification cleanup cron off the 02:00 slot

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v3.0.1)

---

## module-profile v4.1.0

**Released:** 2026-11-16

### ✨ New Features

- add BatchResetInterface for services that accumulate per-batch state

### 🐛 Bug Fixes

- pass the schedule mass status to the resource as a string
- Performance: suppress frontend cache identities on backend-only entities
- compare full timestamp in canRunOnetimeProcess

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v4.1.0)

---

## module-plenty-stock v3.2.0

**Released:** 2026-11-16

### ✨ New Features

- make stock status reconcile SKU logging configurable

### 🐛 Bug Fixes

- stop scheduling disabled stock cron jobs and move defaults off busy slots
- Performance: suppress frontend cache identities on backend-only entities
- stop stock export queue metadata growing unbounded

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v3.2.0)

---

## module-plenty-property v3.1.1

**Released:** 2026-11-16

### 🐛 Bug Fixes

- Performance: suppress frontend cache identities on backend-only entities

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v3.1.1)

---

## module-plenty-order v3.3.0

**Released:** 2026-11-16

### ✨ New Features

- add order attribute filter guard to order export

### 🐛 Bug Fixes

- show the result of the Create Referrer modal instead of failing silently
- queue large admin mass exports instead of running them in the request
- harden order export against paging loops, rate limits and repeated cancellations
- reset order repository registry after processor failure and defer shipment on unsaved order state
- stop scheduling disabled order cron jobs and move defaults off busy slots
- restore order to persisted state after processor failure and defer failed captures
- do not let a run error mask DEFERRED marking of retryable documents
- Performance: suppress frontend cache identities on backend-only entities

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v3.3.0)

---

## module-plenty-item v4.3.0

**Released:** 2026-11-16

### ✨ New Features

- keep localized child names for stores a name property does not translate
- localize child product names per store view with Magento option label fallback
- expose stored product visibility on the product data registry
- detect and block Magento products that share one PlentyONE variation
- keep store-level url key and rewrites when a store gets no key from the import
- expose store-level url_key overrides on the product data registry
- check url key collisions against url_rewrite, per store view

### 🐛 Bug Fixes

- reset the stock item and bundle option title caches at every item import batch boundary
- reset reserved url keys at every item import batch boundary
- unwrap nested request visibility values fully when resolving effective visibility
- resolve url rewrite visibility from the value the import persists
- append option values to generated child names without reordering the variation name
- **import**: fall back to the parent product's attribute set for child variations
- clear the PlentyONE mapping on duplicated products and restore the product observers
- load configurable children with all attributes and never send an empty barcode
- mark a product with any failed batch as error instead of warning
- stop item export looping on existing products, rate limits and untouched queue rows
- stop url rewrite conflict retry deleting live product rewrites
- stop scheduling disabled item cron jobs and move defaults off busy slots
- defer category-product and stock indexers to schedule mode
- Performance: suppress frontend cache identities on backend-only entities
- stop item import force-reindexing unchanged products

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v4.3.0)

---

## module-plenty-customer v3.0.2

**Released:** 2026-11-16

### 🐛 Bug Fixes

- Performance: suppress frontend cache identities on backend-only entities

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v3.0.2)

---

## module-plenty-core v3.2.0

**Released:** 2026-11-16

### ✨ New Features

- install ping, daily heartbeat retry and licence status in the admin
- record session usage reported by the PlentyONE login response
- honour app/etc/env.php for license key and client credentials

### 🐛 Bug Fixes

- report the installed suite release as extension_version
- create referrers from the admin form, which posts the name as `name`
- skip non-numeric option ids in normalized attribute option index
- move default cron schedules off busy slots
- fall back to credential login when refresh issues scope-less tokens
- Performance: suppress frontend cache identities on backend-only entities
- share refreshed tokens across processes and lock the auth step

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v3.2.0)

---

## module-plenty-category v4.0.2

**Released:** 2026-11-16

### 🐛 Bug Fixes

- read the exported category id from the column the category export writes
- Performance: suppress frontend cache identities on backend-only entities

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v4.0.2)

---

## module-plenty-attribute v3.0.2

**Released:** 2026-11-16

### 🐛 Bug Fixes

- Performance: suppress frontend cache identities on backend-only entities

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v3.0.2)

---

## module-core v3.5.0

**Released:** 2026-11-16

### ✨ New Features

- render server messages in ajax modal insert forms

### 🐛 Bug Fixes

- accept an int status in AbstractResource::updateStatus

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v3.5.0)

---

## module-plenty-stock v3.1.1

**Released:** 2026-09-29

### 🐛 Bug Fixes

- correct InventoryReservation model namespace to Model

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v3.1.1)

---

## module-plenty-core v3.1.1

**Released:** 2026-09-29

### 🐛 Bug Fixes

- correct SetupWizard CollectionFactory namespace to Model

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v3.1.1)

---

## module-core v3.3.0

**Released:** 2026-09-29

### ✨ New Features

- redesign Installed Modules admin panel with tiered add-on discovery

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v3.3.0)

---

## module-plenty-item v4.2.1

**Released:** 2026-09-29

### 🐛 Bug Fixes

- define isForceUpdate() on item-import service context

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v4.2.1)

---

## module-plenty-core v3.1.0

**Released:** 2026-09-29

### ✨ New Features

- expose license key field in admin configuration

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v3.1.0)

---

## module-plenty-core v3.0.4

**Released:** 2026-09-24

### 🐛 Bug Fixes

- honour Retry-After and treat HTTP 429 as throttling on retry

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v3.0.4)

---

## module-plenty-order v3.2.1

**Released:** 2026-09-24

### 🐛 Bug Fixes

- drop conflicting verbose option from plenty:order:validate
- prevent order collect "Invalid data for insert" on mixed externalOrderId batch

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v3.2.1)

---

## module-plenty-item v4.2.0

**Released:** 2026-09-24

### ✨ New Features

- clear removed sales price on product import

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v4.2.0)

---

## module-plenty-core v3.0.3

**Released:** 2026-09-24

### 🐛 Bug Fixes

- drop conflicting verbose option from plenty:profile:status

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v3.0.3)

---

## module-plenty-stock v3.1.0

**Released:** 2026-09-14

### ✨ New Features

- add stock-status reconciliation (indexed status vs actual salability)

### 🐛 Bug Fixes

- aggregate reservation qty in stock-status reconcile detection query
- make stock-consistency queries table-prefix aware
- heal derived stock-status drift stranded by qty-unchanged skip guard

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v3.1.0)

---

## module-plenty-order v3.2.0

**Released:** 2026-09-14

### ✨ New Features

- add --no-force option to plenty:order:export

### 🐛 Bug Fixes

- ship delivery-order lines without warehouse via reservation fallback
- guard already-exported orders against address re-export churn
- bypass order-settling deferral for admin-triggered order exports
- match PO order line by SKU when variation lookup fails on import
- cap credit memo shipping refund to Magento refundable shipping
- stop re-inserting shipment tracking numbers on import
- skip unsupported and unresolvable orders on import
- assign order import status per-order to prevent batch contamination

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v3.2.0)

---

## module-plenty-item v4.1.1

**Released:** 2026-09-14

### 🐛 Bug Fixes

- collect manufacturers using their own watermark

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v4.1.1)

---

## module-plenty-core v3.0.2

**Released:** 2026-09-14

### 🐛 Bug Fixes

- fall back to credential login when token refresh fails with HTTP 400

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v3.0.2)

---

## module-plenty-category v4.0.1

**Released:** 2026-09-14

_Internal changes and maintenance updates._

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v4.0.1)

---

## module-core v3.2.0

**Released:** 2026-09-14

### ✨ New Features

- add per-entity overall status resolution to MessageCollector

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v3.2.0)

---

## module-profile v4.0.1

**Released:** 2026-08-30

_Internal changes and maintenance updates._

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v4.0.1)

---

## module-plenty-stock v3.0.1

**Released:** 2026-08-30

### 🐛 Bug Fixes

- ignore phantom stock drift where Magento floors at 0 vs negative Plenty
- correct %S to %s in bookIncomingItems stock URI
- exclude Manage-Stock-disabled SKUs from stock drift detection
- make stock mapping CLI Adobe Commerce staging aware
- prevent plenty_stock_export_queue deadlocks and gate enqueue on schedule

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v3.0.1)

---

## module-plenty-property v3.1.0

**Released:** 2026-08-30

### ✨ New Features

- add structured log metadata and collected_at indexes to property sync

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v3.1.0)

---

## module-plenty-order v3.1.0

**Released:** 2026-08-30

### ✨ New Features

- add external order ID column to plenty order listing grid
- add channel description tooltip to sales order grid
- flip plenty_sales_channel to exported referrer on order export
- preserve original external order id in plenty_order_entity
- defer order import documents on transient Magento blockers
- gate order import by PlentyONE status and creation date
- default Export Bundle Components to enabled
- export Magento bundle orders to PlentyONE as linked sets
- import PlentyONE bundle orders as Magento bundle products

### 🐛 Bug Fixes

- return literal 0 from Order::getReferrerId for manual-entry channel
- keep real sales channel through export gate and order import
- pin increment_id to Magento increment once order is linked
- save plenty_order_entity.increment_id on order import create path
- allow channel 0 (manual entry) and -2 orders through export channel filter
- prevent duplicate PlentyONE orders via external-id idempotency search on retry
- drop product-alert backend model from cron schedule fields
- persist imported order properties via saveAttribute
- use quote store for product MSI stock check on order import

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v3.1.0)

---

## module-plenty-item v4.1.0

**Released:** 2026-08-30

### ✨ New Features

- scheduled & on-demand product mapping, plus import fixes

### 🐛 Bug Fixes

- skip empty external_id in item mapping integrity check
- make item mapping CLI Adobe Commerce staging aware
- guard null manufacturer country id in attribute import

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v4.1.0)

---

## module-plenty-customer v3.0.1

**Released:** 2026-08-30

_Internal changes and maintenance updates._

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v3.0.1)

---

## module-plenty-core v3.0.1

**Released:** 2026-08-30

### 🐛 Bug Fixes

- prevent duplicate attribute options via normalized label matching
- skip null language in getLocaleLanguages to fix property group export
- bind DomainManagerInterface so image import works without Magento_Downloadable

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v3.0.1)

---

## module-plenty-category v4.0.0

**Released:** 2026-08-30

### ⚠️ Breaking Changes

:::danger Important
- rename category console commands for consistency
:::

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v4.0.0)

---

## module-plenty-attribute v3.0.1

**Released:** 2026-08-30

### 🐛 Bug Fixes

- preserve PlentyONE manufacturer name casing on import

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v3.0.1)

---

## module-core v3.1.0

**Released:** 2026-08-30

### ✨ New Features

- add DEFERRED status for order import deferral

[View Release on GitHub](https://github.com/byte8io/magento-plentyone-suite/releases/tag/v3.1.0)

---

## module-plenty-stock-profile v2.6.2

**Released:** 2026-07-27

### 🐛 Bug Fixes

- exclude Manage-Stock-disabled SKUs from stock drift detection

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.6.2)

---

## module-plenty-order-profile v2.10.0

**Released:** 2026-07-27

### ✨ New Features

- flip plenty_sales_channel to exported referrer on order export
- preserve original external order id in plenty_order_entity
- defer order import documents on transient Magento blockers

### 🐛 Bug Fixes

- keep real sales channel through export gate and order import
- pin increment_id to Magento increment once order is linked
- save plenty_order_entity.increment_id on order import create path
- allow channel 0 (manual entry) and -2 orders through export channel filter
- prevent duplicate PlentyONE orders via external-id idempotency search on retry

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.10.0)

---

## module-plenty-order v2.4.0

**Released:** 2026-07-27

### ✨ New Features

- add external order ID column to plenty order listing grid
- add channel description tooltip to sales order grid
- allow UpdateSalesOrderStatus to stamp plenty_sales_channel
- preserve original external order id in plenty_order_entity
- add order metadata column for deferred-retry sync

### 🐛 Bug Fixes

- return literal 0 from Order::getReferrerId for manual-entry channel
- render manual-entry channel 0 in order grid sales channel column

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.4.0)

---

## module-plenty-item-profile v3.6.1

**Released:** 2026-07-27

### 🐛 Bug Fixes

- skip empty external_id in item mapping integrity check

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v3.6.1)

---

## module-core v2.6.0

**Released:** 2026-07-27

### ✨ New Features

- add DEFERRED status for order import deferral

### 🐛 Bug Fixes

- rebrand admin menu and configuration tab from Soft Commerce to Byte8

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.6.0)

---

## module-plenty-order-profile v2.9.0

**Released:** 2026-06-25

### ✨ New Features

- gate order import by PlentyONE status and creation date

### 🐛 Bug Fixes

- drop product-alert backend model from cron schedule fields
- persist imported order properties via saveAttribute
- use quote store for product MSI stock check on order import

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.9.0)

---

## module-plenty-item-profile v3.6.0

**Released:** 2026-06-25

### ✨ New Features

- scheduled & on-demand product mapping, plus import fixes

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v3.6.0)

---

## module-plenty-attribute v2.0.6

**Released:** 2026-06-25

### 🐛 Bug Fixes

- preserve PlentyONE manufacturer name casing on import

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.6)

---

## module-core v2.5.1

**Released:** 2026-06-25

### 🐛 Bug Fixes

- prevent duplicate attribute options via normalized label matching

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.5.1)

---

## module-plenty-stock-profile v2.6.1

**Released:** 2026-06-18

### 🐛 Bug Fixes

- make stock mapping CLI Adobe Commerce staging aware

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.6.1)

---

## module-plenty-order-profile v2.8.0

**Released:** 2026-06-18

### ✨ New Features

- default Export Bundle Components to enabled
- export Magento bundle orders to PlentyONE as linked sets
- import PlentyONE bundle orders as Magento bundle products

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.8.0)

---

## module-plenty-order v2.3.0

**Released:** 2026-06-18

### ✨ New Features

- export Magento bundle orders to PlentyONE as linked sets

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.3.0)

---

## module-plenty-item-profile v3.5.1

**Released:** 2026-06-18

### 🐛 Bug Fixes

- make item mapping CLI Adobe Commerce staging aware

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v3.5.1)

---

## module-plenty-client v2.1.6

**Released:** 2026-06-18

### 🐛 Bug Fixes

- skip null language in getLocaleLanguages to fix property group export

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.1.6)

---

## module-profile-schedule v2.0.4

**Released:** 2026-06-17

_Internal changes and maintenance updates._

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.4)

---

## module-profile-queue v2.0.2

**Released:** 2026-06-17

### 🐛 Bug Fixes

- batch profile queue cleanup

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.2)

---

## module-profile-notification v2.2.0

**Released:** 2026-06-17

### ✨ New Features

- add stock physical-drift report email

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.2.0)

---

## module-profile-history v2.0.2

**Released:** 2026-06-17

### 🐛 Bug Fixes

- batch profile history cleanup and index created_at

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.2)

---

## module-plenty-stock-profile v2.6.0

**Released:** 2026-06-17

### ✨ New Features

- add stock drift detection, reporting and orphan cleanup

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.6.0)

---

## module-plenty-stock v2.2.2

**Released:** 2026-06-17

### 🐛 Bug Fixes

- prevent plenty_stock_export_queue deadlocks and gate enqueue on schedule
- Performance: index collected_at on stock mirror table

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.2.2)

---

## module-plenty-property v2.0.6

**Released:** 2026-06-17

### 🐛 Bug Fixes

- Performance: index collected_at on property mirror tables

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.6)

---

## module-plenty-profile v2.2.2

**Released:** 2026-06-17

### 🐛 Bug Fixes

- Performance: limit GetLastCollectedAt watermark query to a single row

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.2.2)

---

## module-plenty-order-profile v2.7.1

**Released:** 2026-06-17

_Internal changes and maintenance updates._

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.7.1)

---

## module-plenty-order v2.2.1

**Released:** 2026-06-17

### 🐛 Bug Fixes

- Performance: index collected_at on order mirror table

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.2.1)

---

## module-plenty-log v2.0.3

**Released:** 2026-06-17

### 🐛 Bug Fixes

- Performance: index collected_at on log table

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.3)

---

## module-plenty-item-profile v3.5.0

**Released:** 2026-06-17

### ✨ New Features

- add Magento-deleted item orphan cleanup cron

### 🐛 Bug Fixes

- guard null manufacturer country id in attribute import

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v3.5.0)

---

## module-plenty-item v2.4.3

**Released:** 2026-06-17

### 🐛 Bug Fixes

- Performance: index collected_at on item mirror tables

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.4.3)

---

## module-plenty-customer v2.1.4

**Released:** 2026-06-17

### 🐛 Bug Fixes

- Performance: index collected_at on customer mirror tables

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.1.4)

---

## module-plenty-client v2.1.5

**Released:** 2026-06-17

### 🐛 Bug Fixes

- Performance: index collected_at on client config table

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.1.5)

---

## module-plenty-category v2.2.3

**Released:** 2026-06-17

### 🐛 Bug Fixes

- Performance: index collected_at on category mirror table

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.2.3)

---

## module-plenty-attribute v2.0.5

**Released:** 2026-06-17

### 🐛 Bug Fixes

- Performance: index collected_at on attribute mirror tables

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.5)

---

## module-core v2.5.0

**Released:** 2026-06-17

### ✨ New Features

- add BatchPurgeTrait for batched DB cleanup

### 🐛 Bug Fixes

- bind DomainManagerInterface so image import works without Magento_Downloadable

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.5.0)

---

## module-plenty-stock-profile v2.5.0

**Released:** 2026-06-11

### ✨ New Features

- add plenty:stock:location:correct CLI to drain orphaned storage-location stock

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.5.0)

---

## module-plenty-order-profile v2.7.0

**Released:** 2026-06-11

### ✨ New Features

- add configurable new-order email gate for order import
- defer order export until settling period elapses to avoid unpaid sync

### 🐛 Bug Fixes

- inject order-profile schedule config factory so settling-period guard engages

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.7.0)

---

## module-plenty-stock-profile v2.4.0

**Released:** 2026-06-08

### ✨ New Features

- skip stock import for products with Manage Stock disabled

### 🐛 Bug Fixes

- Performance: add sku index to inventory_reservation table
- log and skip unsupported stock types in source assignment

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.4.0)

---

## module-plenty-order-profile v2.6.0

**Released:** 2026-06-08

### ✨ New Features

- gate PlentyONE-imported payments to offline capture

### 🐛 Bug Fixes

- fall back to order item properties for shipping profile ID

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.6.0)

---

## module-plenty-stock v2.2.1

**Released:** 2026-06-05

### 🐛 Bug Fixes

- correct sprintf format specifier in book incoming items URL

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.2.1)

---

## module-plenty-order-profile v2.5.1

**Released:** 2026-06-05

### 🐛 Bug Fixes

- normalize order import payment method code to lowercase
- fall back to line-item shipping profile on order import

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.5.1)

---

## module-plenty-order v2.2.0

**Released:** 2026-06-05

### ✨ New Features

- add order property type management helper
- add order tag constants to REST API interface

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.2.0)

---

## module-plenty-stock-profile v2.3.0

**Released:** 2026-05-30

### ✨ New Features

- delta correction mode with channel-safe bootstrap policies
- stock export queue producers, MQ consumer, cron, and drift reconciler

### 🐛 Bug Fixes

- persist processed_at and per-SKU status in stock export SaveEntity

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.3.0)

---

## module-plenty-stock v2.2.0

**Released:** 2026-05-30

### ✨ New Features

- explicit --all / --older-than flags on stock export queue CLI
- stock export queue + Plenty booking endpoints for delta corrections

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.2.0)

---

## module-plenty-item-profile v3.4.1

**Released:** 2026-05-30

### 🐛 Bug Fixes

- disable gc_collect_cycles in item import batch cleanup

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v3.4.1)

---

## module-plenty-customer-profile v2.1.3

**Released:** 2026-05-30

### 🐛 Bug Fixes

- disable gc_collect_cycles in customer service batch cleanup

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.1.3)

---

## module-plenty-stock-profile v2.2.0

**Released:** 2026-05-20

### ✨ New Features

- stock data integrity hardening — self-healing pre-processors, variation rename cascade, source-assignment notice, reconcile command, variation_id-anchored orphan cleanup

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.2.0)

---

## module-plenty-stock v2.1.0

**Released:** 2026-05-20

### ✨ New Features

- add invalidateMappingByVariationIds helper to Inventory resource

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.1.0)

---

## module-plenty-item-profile v3.4.0

**Released:** 2026-05-20

### ✨ New Features

- configurable placeholder SKU quarantine + use variation.number across import pipeline

### 🐛 Bug Fixes

- use '0' instead of null for None option value in price attribute dropdown

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v3.4.0)

---

## module-plenty-item v2.4.2

**Released:** 2026-05-20

_Internal changes and maintenance updates._

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.4.2)

---

## module-plenty-stock-profile v2.1.0

**Released:** 2026-05-13

### ✨ New Features

- prune stale plenty_stock_entity rows after one-time full collect

### 🐛 Bug Fixes

- always create inventory_source_item row on initial stock import even at qty 0
- detect orphaned client reservations from unassigned warehouses

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.1.0)

---

## module-plenty-order-profile v2.5.0

**Released:** 2026-05-13

### ✨ New Features

- add scheduled cleanup for plenty_order_entity storage

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.5.0)

---

## module-plenty-item-profile v3.3.0

**Released:** 2026-05-13

### ✨ New Features

- add scheduled item-mapping data integrity check
- add plenty:item:purge-orphans CLI command

### 🐛 Bug Fixes

- align export response to commands by SKU/externalId, not array index
- drain plenty_item_export_queue and honour process_batch_size

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v3.3.0)

---

## module-plenty-client v2.1.4

**Released:** 2026-05-13

### 🐛 Bug Fixes

- advance REQUEST_INDEX per response item in non-associative batch bodies

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.1.4)

---

## module-plenty-stock-profile v2.0.8

**Released:** 2026-04-22

### 🐛 Bug Fixes

- propagate profile ID to collect service in StockCollect

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.8)

---

## module-plenty-profile v2.2.1

**Released:** 2026-04-22

### 🐛 Bug Fixes

- honor per-mapping locale in StoreConfig::buildStoreData

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.2.1)

---

## module-plenty-order-profile v2.4.4

**Released:** 2026-04-22

### 🐛 Bug Fixes

- key order item discount gross-up on catalog price basis
- widen order export claim to block only processing status
- resolve discount_tax config at store scope in Promotion generator
- respect Magento discount_tax config when grossing up order item discount
- prevent duplicate order export via atomic claim
- propagate profile ID to collect service in OrderCollect

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.4.4)

---

## module-plenty-order v2.1.0

**Released:** 2026-04-22

### ✨ New Features

- add claim() method with negative predicate for order status

### 🐛 Bug Fixes

- add atomic compare-and-swap to UpdateSalesOrderStatus

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.1.0)

---

## module-plenty-item-profile v3.2.0

**Released:** 2026-04-22

### ✨ New Features

- add None option to Magento price attribute dropdown

### 🐛 Bug Fixes

- guard null name in ConfigAttribute child product name generation
- propagate profile ID to collect services in schedule queue processors
- resolve image ID lookup failures during variation image assignment
- resolve DELETE batch validation errors on PIM variation endpoints

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v3.2.0)

---

## module-plenty-category-profile v2.0.4

**Released:** 2026-04-22

### 🐛 Bug Fixes

- propagate profile ID to collect service in CategoryCollect

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.4)

---

## module-profile-notification v2.1.2

**Released:** 2026-04-02

### 🐛 Bug Fixes

- resolve email template rendering crash and broken conditional directives

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.1.2)

---

## module-plenty-stock-profile v2.0.7

**Released:** 2026-04-02

### 🐛 Bug Fixes

- prevent json_extract errors on corrupt inventory_reservation metadata

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.7)

---

## module-plenty-order-profile v2.4.3

**Released:** 2026-04-02

### 🐛 Bug Fixes

- clean up shipment generator and fix CLI option conflict
- use total PlentyONE variation qty for shipment item quantity
- resolve back-shipment stock deficit for duplicate SKU order lines
- allow follow-up shipments when conditional rules are active

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.4.3)

---

## module-plenty-order v2.0.7

**Released:** 2026-04-02

### 🐛 Bug Fixes

- add JSON_VALID guard to inventory_reservation metadata queries

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.7)

---

## module-plenty-item-profile v3.1.1

**Released:** 2026-04-02

### 🐛 Bug Fixes

- preserve parent request data for post-processors in configurable import

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v3.1.1)

---

## module-profile-notification v2.1.1

**Released:** 2026-03-24

### 🐛 Bug Fixes

- improve notification not found error message with ID context
- resolve MySQL Error 1093 in notification cleanup batch delete
- respect "Enable Notifications" config toggle for all write operations
- resolve notification table bloat causing disk exhaustion and cleanup failure

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.1.1)

---

## module-profile v3.0.5

**Released:** 2026-03-24

_Internal changes and maintenance updates._

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v3.0.5)

---

## module-plenty-stock-profile v2.0.6

**Released:** 2026-03-24

### 🐛 Bug Fixes

- Performance: add sleep interval to stock reservation queue consumer

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.6)

---

## module-plenty-stock v2.0.2

**Released:** 2026-03-24

_Internal changes and maintenance updates._

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.2)

---

## module-plenty-property v2.0.5

**Released:** 2026-03-24

### 🐛 Bug Fixes

- Performance: add sleep interval to message queue consumers

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.5)

---

## module-plenty-profile v2.2.0

**Released:** 2026-03-24

### ✨ New Features

- add agnostic action handler pool for setup message queue consumer

### 🐛 Bug Fixes

- add missing composer dependency on module-profile-notification
- Performance: add sleep interval to setup queue consumers

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.2.0)

---

## module-plenty-order-profile v2.4.2

**Released:** 2026-03-24

### 🐛 Bug Fixes

- prevent cancellation of orders with existing credit notes in PlentyONE
- Performance: add sleep interval to order collect queue consumer
- resolve creditmemo not created for canceled orders with status condition

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.4.2)

---

## module-plenty-order v2.0.6

**Released:** 2026-03-24

_Internal changes and maintenance updates._

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.6)

---

## module-plenty-item-profile v3.1.0

**Released:** 2026-03-24

### ✨ New Features

- auto-create missing attribute values and skip variations with unresolved values
- move media checksum computation to async message queue handler

### 🐛 Bug Fixes

- inject variationId into dedicated endpoint payload items
- surface batch execution errors to CLI and UI via message collector
- prevent memory leak in retry registry and harden SKU availability check
- add circuit breaker to prevent infinite relation link reprocessing loop
- allow post-processors to save error results when SKU is available
- Performance: add sleep interval to item collect queue consumer

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v3.1.0)

---

## module-plenty-item v2.4.1

**Released:** 2026-03-24

_Internal changes and maintenance updates._

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.4.1)

---

## module-plenty-customer v2.1.3

**Released:** 2026-03-24

_Internal changes and maintenance updates._

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.1.3)

---

## module-plenty-client v2.1.3

**Released:** 2026-03-24

### 🐛 Bug Fixes

- exclude request payload from API error logs unless verbose mode is enabled

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.1.3)

---

## module-plenty-category v2.2.2

**Released:** 2026-03-24

_Internal changes and maintenance updates._

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.2.2)

---

## module-plenty-attribute v2.0.4

**Released:** 2026-03-24

### 🐛 Bug Fixes

- Performance: add sleep interval to message queue consumers

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.4)

---

## module-core v2.4.1

**Released:** 2026-03-24

_Internal changes and maintenance updates._

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.4.1)

---

## module-plenty-item-profile-staging v2.0.1

**Released:** 2026-03-16

_Internal changes and maintenance updates._

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.1)

---

## module-plenty-category-profile-staging v2.0.1

**Released:** 2026-03-16

_Internal changes and maintenance updates._

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.1)

---

## module-profile-schedule v2.0.3

**Released:** 2026-03-13

_Internal changes and maintenance updates._

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.3)

---

## module-profile-queue v2.0.1

**Released:** 2026-03-13

_Internal changes and maintenance updates._

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.1)

---

## module-profile-notification v2.1.0

**Released:** 2026-03-13

### ✨ New Features

- include notification details in batch summary email

### 🐛 Bug Fixes

- improve notification batching and context enrichment
- suppress duplicate batch notification emails

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.1.0)

---

## module-profile-history v2.0.1

**Released:** 2026-03-13

_Internal changes and maintenance updates._

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.1)

---

## module-profile v3.0.4

**Released:** 2026-03-13

_Internal changes and maintenance updates._

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v3.0.4)

---

## module-plenty-stock-profile v2.0.5

**Released:** 2026-03-13

_Internal changes and maintenance updates._

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.5)

---

## module-plenty-stock v2.0.1

**Released:** 2026-03-13

_Internal changes and maintenance updates._

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.1)

---

## module-plenty-property v2.0.4

**Released:** 2026-03-13

_Internal changes and maintenance updates._

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.4)

---

## module-plenty-profile v2.1.2

**Released:** 2026-03-13

_Internal changes and maintenance updates._

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.1.2)

---

## module-plenty-order-profile v2.4.1

**Released:** 2026-03-13

### 🐛 Bug Fixes

- resolve order export pagination infinite loop
- add name fallback for guest orders with missing customer name
- mark non-retryable error orders as SKIPPED in database

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.4.1)

---

## module-plenty-order v2.0.5

**Released:** 2026-03-13

_Internal changes and maintenance updates._

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.5)

---

## module-plenty-log v2.0.2

**Released:** 2026-03-13

_Internal changes and maintenance updates._

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.2)

---

## module-plenty-item-profile v3.0.2

**Released:** 2026-03-13

### 🐛 Bug Fixes

- prevent post-processors from running when type processor fails or is skipped

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v3.0.2)

---

## module-plenty-item v2.4.0

**Released:** 2026-03-13

### ✨ New Features

- add plenty_variation_entity lookup for SKU to variation ID resolution

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.4.0)

---

## module-plenty-customer-profile v2.1.2

**Released:** 2026-03-13

### 🐛 Bug Fixes

- resolve customer class ID from group mapping during contact export

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.1.2)

---

## module-plenty-customer v2.1.2

**Released:** 2026-03-13

_Internal changes and maintenance updates._

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.1.2)

---

## module-plenty-client v2.1.2

**Released:** 2026-03-13

_Internal changes and maintenance updates._

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.1.2)

---

## module-plenty-category-profile v2.0.3

**Released:** 2026-03-13

_Internal changes and maintenance updates._

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.3)

---

## module-plenty-category v2.2.1

**Released:** 2026-03-13

_Internal changes and maintenance updates._

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.2.1)

---

## module-plenty-attribute v2.0.3

**Released:** 2026-03-13

_Internal changes and maintenance updates._

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.3)

---

## module-core v2.4.0

**Released:** 2026-03-13

### ✨ New Features

- add rebrand notice and update copyright headers to Byte8 Ltd

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.4.0)

---

## module-plenty-item-profile v3.0.1

**Released:** 2026-02-16

### 🐛 Bug Fixes

- skip new non-visible child products from export queue in observer

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v3.0.1)

---

## module-profile-notification v2.0.1

**Released:** 2026-02-16

### 🐛 Bug Fixes

- remove @media-common guard from adminhtml LESS

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.1)

---

## module-profile v3.0.3

**Released:** 2026-02-16

### 🐛 Bug Fixes

- remove @media-common guard from adminhtml LESS

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v3.0.3)

---

## module-plenty-stock-profile v2.0.4

**Released:** 2026-02-16

### 🐛 Bug Fixes

- remove @media-common guard from adminhtml LESS

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.4)

---

## module-plenty-property v2.0.3

**Released:** 2026-02-16

### 🐛 Bug Fixes

- skip redundant property group export when groups already exist
- save property data immediately after export for product export availability

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.3)

---

## module-plenty-profile v2.1.1

**Released:** 2026-02-16

### 🐛 Bug Fixes

- improve system property setup command output and status tracking

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.1.1)

---

## module-plenty-order-profile v2.4.0

**Released:** 2026-02-16

### ✨ New Features

- add configurable retry limits and email notifications for failed order exports
- add partial amount refund and shipping support for credit memo import
- add sales_order duplicate detection to detect-duplicates command

### 🐛 Bug Fixes

- correct label typo in creditmemo order status field
- require credit note order type as prerequisite for creditmemo creation
- always aggregate batch messages and clean up memory during order import
- remove unreliable external order lookup on export failure
- resolve order export infinite loop caused by SearchCriteria caching
- use null-safe operator for customer extension attributes
- return null early when shipping package ID is zero
- add validation to prevent duplicate plenty_order_id assignment

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.4.0)

---

## module-plenty-order v2.0.4

**Released:** 2026-02-16

### 🐛 Bug Fixes

- resolve incorrect null return for zero quantity in order item model

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.4)

---

## module-plenty-item-profile v3.0.0

**Released:** 2026-02-16

### ⚠️ Breaking Changes

:::danger Important
- redesign product export with command-based architecture
:::

### ✨ New Features

- redesign product export with command-based architecture

### 🐛 Bug Fixes

- align CLI progress bar with export service callback events
- use existing Magento SKU when product found during custom attribute mapping

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v3.0.0)

---

## module-plenty-item v2.3.0

**Released:** 2026-02-16

### ✨ New Features

- add selective cache removal and dimension field mapping to data providers
- add "Select All" support for product export queue admin grid
- resolve parent configurable products when adding children to export queue
- add plenty_item_id and plenty_variation_id to configurable product variations grid

### 🐛 Bug Fixes

- disable broken export row action in queue listing
- correct shipping profile query filter and code style
- resolve order import failure when custom attribute mapping is enabled

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.3.0)

---

## module-plenty-client v2.1.1

**Released:** 2026-02-16

### 🐛 Bug Fixes

- update setup command default timeouts to match API client defaults
- set sensible default API timeouts instead of unlimited

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.1.1)

---

## module-plenty-attribute v2.0.2

**Released:** 2026-02-16

### 🐛 Bug Fixes

- save attribute data immediately after export to PlentyONE

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.2)

---

## module-core v2.3.0

**Released:** 2026-02-16

### ✨ New Features

- add email notification service for admin alerts

### 🐛 Bug Fixes

- remove @media-common guard from adminhtml LESS

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.3.0)

---

## module-plenty-item-profile v3.0.0

**Released:** 2026-02-15

### ⚠️ Breaking Changes

- Redesigned product export with command-based architecture replacing the legacy Generator/Processor pattern
- New Command/Collector/Executor pipeline for product data export
- Data builders for variation properties, sales prices, purchase prices, barcodes, images and categories
- Dry-run mode for previewing exports without making changes to PlentyONE
- SKU and status-based filtering for targeted exports
- Batch execution with configurable batch sizes

### 🐛 Bug Fixes

- Align CLI progress bar with export service callback events for real-time per-product progress tracking

---

## module-plenty-item v2.3.0

**Released:** 2026-02-15

### ✨ New Features

- Resolve parent configurable products when adding child products to export queue
- Add "Select All" support for product export queue admin grid mass actions
- Add selective cache removal and dimension field mapping to variation data providers

### 🐛 Bug Fixes

- Correct shipping profile query filter and improve code style consistency

---

## module-core v2.3.0

**Released:** 2026-02-15

### ✨ New Features

- Add email notification service for admin alerts via ProfileNotification integration

---

## module-plenty-order-profile v2.4.0

**Released:** 2026-02-15

### ✨ New Features

- Add configurable retry limits and email notifications for failed order exports (replaces hardcoded 12-hour retry window with configurable max attempts, default 3)

### 🔄 Refactoring

- Migrate integrity check email to centralized ProfileNotification service

### 🐛 Bug Fixes

- Remove unreliable external order lookup on export failure
- Always aggregate batch messages and clean up memory during order import

---

## module-plenty-attribute v2.0.2

**Released:** 2026-02-15

### 🔄 Refactoring

- Simplify attribute data cache reset to full-clear only

### 🐛 Bug Fixes

- Save attribute data immediately after export to PlentyONE for availability in subsequent operations

---

## module-plenty-client v2.1.1

**Released:** 2026-02-15

### 🐛 Bug Fixes

- Set sensible default API timeouts (60s connection, 120s request) instead of unlimited

---

## module-plenty-profile v2.1.1

**Released:** 2026-02-15

### 🐛 Bug Fixes

- Improve system property setup command output and status tracking

---

## module-plenty-property v2.0.3

**Released:** 2026-02-15

### 🔄 Refactoring

- Use shared REST API interfaces for property group collection

### 🐛 Bug Fixes

- Save property data immediately after export for product export availability
- Skip redundant property group export when groups already exist in PlentyONE

---







































## module-profile-schedule v2.0.2

**Released:** 2026-01-12

### 🐛 Bug Fixes

- add missing model property declaration in Save controller

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.2)

---

## module-profile v3.0.2

**Released:** 2026-01-12

_Internal changes and maintenance updates._

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v3.0.2)

---

## module-plenty-stock-profile v2.0.3

**Released:** 2026-01-12

_Internal changes and maintenance updates._

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.3)

---

## module-plenty-property v2.0.2

**Released:** 2026-01-12

### 🐛 Bug Fixes

- improve FlushData controller to properly delete property data

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.2)

---

## module-plenty-profile v2.1.0

**Released:** 2026-01-12

### ✨ New Features

- add TagOptions UI component and comprehensive documentation

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.1.0)

---

## module-plenty-order-profile v2.3.0

**Released:** 2026-01-12

### ✨ New Features

- add order tag management and enhance export configuration

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.3.0)

---

## module-plenty-order v2.0.3

**Released:** 2026-01-12

_Internal changes and maintenance updates._

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.3)

---

## module-plenty-item-profile v2.1.0

**Released:** 2026-01-12

### ✨ New Features

- add product export infrastructure and image checksum computation

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.1.0)

---

## module-plenty-item v2.2.0

**Released:** 2026-01-12

### ✨ New Features

- add ItemDataProvider, VariationDataProvider and batch response handling

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.2.0)

---

## module-plenty-customer-profile v2.1.1

**Released:** 2026-01-12

_Internal changes and maintenance updates._

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.1.1)

---

## module-plenty-customer v2.1.1

**Released:** 2026-01-12

_Internal changes and maintenance updates._

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.1.1)

---

## module-plenty-client v2.1.0

**Released:** 2026-01-12

### ✨ New Features

- add Tag management system for PlentyONE tags

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.1.0)

---

## module-plenty-category-profile v2.0.2

**Released:** 2026-01-12

### 🐛 Bug Fixes

- use getDefaultName for category path resolution

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.2)

---

## module-plenty-category v2.2.0

**Released:** 2026-01-12

### ✨ New Features

- add getDefaultName method to Category and improve CategoryIdCache

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.2.0)

---

## module-core v2.2.0

**Released:** 2026-01-12

### ✨ New Features

- add MediaChecksumComputeService and memory reset for MediaManagement

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.2.0)

---

## module-plenty-stock-profile v2.0.2

**Released:** 2025-12-19

### 🐛 Bug Fixes

- add explicit string cast for SKU in reservation processing

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.2)

---

## module-plenty-profile v2.0.2

**Released:** 2025-12-19

### 🐛 Bug Fixes

- correct time duration formatting for float values

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.2)

---

## module-plenty-order-profile v2.2.0

**Released:** 2025-12-19

### ✨ New Features

- improve order address handling and add diagnostic commands

### 🐛 Bug Fixes

- prevent order address entity_id mutation breaking PackStation plugin

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.2.0)

---

## module-plenty-order v2.0.2

**Released:** 2025-12-19

### 🐛 Bug Fixes

- improve type safety in order address and metadata handling

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.2)

---

## module-plenty-item v2.1.0

**Released:** 2025-12-19

### ✨ New Features

- add validated SKU to item/variation resolver

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.1.0)

---

## module-plenty-customer-profile v2.1.0

**Released:** 2025-12-19

### ✨ New Features

- refactor address relation enrichment and improve contact export

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.1.0)

---

## module-plenty-customer v2.1.0

**Released:** 2025-12-19

### ✨ New Features

- add order address ID support and fix address option constants

### 🐛 Bug Fixes

- improve address matching with street, company and normalization

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.1.0)

---

## module-core v2.1.0

**Released:** 2025-12-19

### ✨ New Features

- add CronHeartbeat service for monitoring cron system health

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.1.0)

---

## module-profile-schedule v2.0.1

**Released:** 2025-11-27

_Internal changes and maintenance updates._

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.1)

---

## module-profile v3.0.1

**Released:** 2025-11-27

### 🐛 Bug Fixes

- remove typed class constants for PHP 8.1/8.2 compatibility

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v3.0.1)

---

## module-plenty-stock-profile v2.0.1

**Released:** 2025-11-27

### 🐛 Bug Fixes

- remove typed class constants for PHP 8.1/8.2 compatibility
- **stock**: use resolved profile ID in stock collection queue handler

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.1)

---

## module-plenty-property v2.0.1

**Released:** 2025-11-27

### 🐛 Bug Fixes

- remove typed class constants for PHP 8.1/8.2 compatibility

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.1)

---

## module-plenty-profile v2.0.1

**Released:** 2025-11-27

### 🐛 Bug Fixes

- remove typed class constants for PHP 8.1/8.2 compatibility

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.1)

---

## module-plenty-order-profile v2.1.0

**Released:** 2025-11-27

### ✨ New Features

- **order**: add comprehensive order status change detection
- **order**: add automatic parent order status sync for credit notes
- **order**: enhance batch processing with comprehensive message tracking
- **order**: add intelligent status update system
- **order**: add incomplete order detection system
- **invoice**: add payment method filtering for invoice creation

### 🐛 Bug Fixes

- remove typed class constants for PHP 8.1/8.2 compatibility

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.1.0)

---

## module-plenty-order v2.0.1

**Released:** 2025-11-27

### 🐛 Bug Fixes

- remove typed class constants for PHP 8.1/8.2 compatibility
- Performance: **database**: add composite index for order detection queries

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.1)

---

## module-plenty-log v2.0.1

**Released:** 2025-11-27

### 🐛 Bug Fixes

- remove typed class constants for PHP 8.1/8.2 compatibility

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.1)

---

## module-plenty-item v2.0.1

**Released:** 2025-11-27

### 🐛 Bug Fixes

- remove typed class constants for PHP 8.1/8.2 compatibility

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.1)

---

## module-plenty-customer-profile v2.0.1

**Released:** 2025-11-27

### 🐛 Bug Fixes

- remove typed class constants for PHP 8.1/8.2 compatibility

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.1)

---

## module-plenty-customer v2.0.1

**Released:** 2025-11-27

### 🐛 Bug Fixes

- remove typed class constants for PHP 8.1/8.2 compatibility

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.1)

---

## module-plenty-client v2.0.1

**Released:** 2025-11-27

### 🐛 Bug Fixes

- remove typed class constants for PHP 8.1/8.2 compatibility

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.1)

---

## module-plenty-category-profile v2.0.1

**Released:** 2025-11-27

### 🐛 Bug Fixes

- remove typed class constants for PHP 8.1/8.2 compatibility
- Performance: **category-export**: optimize export process and improve status reporting

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.1)

---

## module-plenty-category v2.1.0

**Released:** 2025-11-27

### ✨ New Features

- **category**: add runtime cache and mapping for category IDs

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.1.0)

---

## module-plenty-attribute v2.0.1

**Released:** 2025-11-27

### 🐛 Bug Fixes

- remove typed class constants for PHP 8.1/8.2 compatibility

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.1)

---

## module-core v2.0.1

**Released:** 2025-11-27

### 🐛 Bug Fixes

- replace union type with mixed for laminas-code compatibility
- remove typed class constants for PHP 8.1/8.2 compatibility

[View Release on GitHub](https://github.com/byte8/mage2plenty/releases/tag/v2.0.1)

---

## [2.0.0] - 2025-11-07

### Added
- PHP 8.4 compatibility across all modules
- Comprehensive Admin Notification system with real-time grid and severity levels
- Setup integration system with CLI and Admin UI wizard
- Profile auto-configuration with intelligent mapping suggestions
- CLI progress bars with entity-level tracking
- Product identifier mapping via custom attributes (use any attribute instead of SKU for product matching)
- Display variation ID and source code in Sales Order items
- Support for importing shipments with tracking IDs
- Live cron schedule monitoring UI
- HTML email templates
- Improved stock reservation calculation with accurate quantity tracking
- PlentyONE Stock Sync Status in product view page showing import processing status and quantity changes
- Inventory Reservations panel in product view page displaying reserved quantity per source with on-hand summary
- Automatic retry for failed order exports (highly requested feature for handling PlentyONE server downtime)
- Comprehensive stock listing at Catalog → Inventory → Stocks with reservation details
- Comprehensive reservation listing at Catalog → Inventory → Reservations with source code assignments
- New CLI commands: Map order relations, map item relations, map stock relations, show profile status, purge PlentyONE data
- MessageCollector replacing MessageStorage
- ProductDataRegistry system replacing SkuPool

### Changed
- **BREAKING:** Minimum PHP version raised to 8.1
- **BREAKING:** Consolidated 15 modules into parent modules:
  - 9 REST API modules → parent modules
  - 4 Client modules → parent modules
  - 3 Schedule modules → profile modules
- **BREAKING:** API interfaces relocated to `Api/*` namespace (configuration interfaces specifically to `Api/Config`)
- **BREAKING:** MessageStorage deprecated in favor of MessageCollector
- Implemented PHP 8.3 constructor property promotion across all modules
- Enhanced type safety with readonly properties
- Improved dependency injection using interfaces
- Refactored to ProcessorGuard pattern in profile module

### Fixed
- Order cancellation synchronization with PlentyONE
- Notification system compatibility with MessageCollector
- URL rewrite conflicts during import
- Race conditions in batch processing
- Token refresh logic for expired refresh tokens

### Removed
- Deprecated Processor architecture from core module
- Old wizard configurator
- 15 consolidated modules (see Changed section)

## [1.15.1] - 2025-08-20

### Fixed
- Improved error messages for warehouse mapping issues
- Resolved one-to-many warehouse mapping for multi-warehouse shipments

## [1.15.0] - 2025-08-08

### Added
- Commands to create referrers (module-plenty-client)
- Commands to delete orders and payments (module-plenty-order-profile)
- Improved data collection commands for customer, item, order, stock, and log modules

## [1.14.0] - 2025-07-10

### Changed
- Enhanced client token refresh logic to check refresh token expiration before use (#72)

---

For detailed release information, see our [blog posts](/blog/tags/release) or [GitHub releases](https://github.com/byte8/mage2plenty/releases).