---
sidebar_position: 3
title: Magento Version Compatibility
description: Detailed compatibility information for Mage2Plenty with Magento Open Source and Adobe Commerce
---

# Magento Version Compatibility

We maintain a regular release cycle to ensure compatibility with the latest Magento versions and to provide continuous improvements, bug fixes, and new features for the PlentyONE integration.

:::info Regular Updates
We carry out updates **every two weeks** to ensure you always have access to the latest features, security patches, and compatibility improvements.
:::

## Package Editions

Mage2Plenty is available in two editions tailored to your Magento installation:

| Edition | Package Name | Magento Version | PHP Versions |
|---------|-------------|-----------------|--------------|
| **Open Source** | `byte8/magento-plentyone-suite` | 2.4.6 – 2.4.9 | 8.1, 8.2, 8.3, 8.4, 8.5 |
| **Adobe Commerce** | `byte8/magento-plentyone-suite-ac` | 2.4.6 – 2.4.9 | 8.1, 8.2, 8.3, 8.4, 8.5 |

The PHP versions you can actually use depend on your Magento release; see the [compatibility matrix](#compatibility-matrix).

## Installation Commands

### Magento Open Source

For Magento Open Source (Community Edition):

```bash
composer require byte8/magento-plentyone-suite
```

### Adobe Commerce

For Adobe Commerce (Enterprise Edition):

```bash
composer require byte8/magento-plentyone-suite-ac
```

## Current Requirements

### Minimum Requirements

- **Magento**: 2.4.6 or higher (Open Source or Adobe Commerce)
- **PHP**: 8.1 or higher (PHP 8.1 is only available on Magento 2.4.6)
- **Composer**: 2.2 or higher

### Recommended Setup

- **Magento**: 2.4.9 (latest)
- **PHP**: 8.4
- **Database**: MySQL 8.0 or MariaDB 10.6
- **Search**: OpenSearch or Elasticsearch, in a version your Magento release supports
- **Cache**: Redis 6.2+
- **Queue**: RabbitMQ 3.9+

## Supported Magento Versions

One package supports every Magento release listed here; no version constraint per Magento release is needed.

```bash
# Open Source
composer require byte8/magento-plentyone-suite

# Adobe Commerce
composer require byte8/magento-plentyone-suite-ac
```

### Magento 2.4.6

**Status**: ✅ Supported (minimum)

- PHP 8.1, 8.2
- The oldest Magento release the connector supports

### Magento 2.4.7

**Status**: ✅ Supported

- PHP 8.2, 8.3
- PHP 8.1 is not supported by Magento 2.4.7

### Magento 2.4.8

**Status**: ✅ Supported

- PHP 8.3, 8.4

### Magento 2.4.9

**Status**: ✅ Supported & Recommended

- PHP 8.3, 8.4, 8.5
- Latest Magento release, recommended for new installations

## PHP Version Support

| PHP | Connector | Available on Magento |
|-----|-----------|----------------------|
| 8.1 | ✅ Minimum required | 2.4.6 |
| 8.2 | ✅ Supported | 2.4.6, 2.4.7 |
| 8.3 | ✅ Fully supported | 2.4.7, 2.4.8, 2.4.9 |
| 8.4 | ✅ Fully supported | 2.4.8, 2.4.9 |
| 8.5 | ✅ Fully supported | 2.4.9 |

## Legacy Versions (Not Supported)

:::warning Not supported
The current connector does not support the following Magento versions.
:::

### Magento 2.4.4 and 2.4.5

- **Status**: ❌ Not supported
- **Action Required**: Upgrade to Magento 2.4.6 or higher

### Magento 2.4.0 - 2.4.3

- **Status**: ❌ End of Life
- **Action Required**: Upgrade to Magento 2.4.6 or higher

### Magento 2.3.x

- **Status**: ❌ End of Life
- **Action Required**: Upgrade to Magento 2.4.6 or higher

## Compatibility Matrix

| Magento Version | PHP Versions | Status |
|-----------------|--------------|--------|
| 2.3.x | — | ❌ Not supported |
| 2.4.0 - 2.4.5 | — | ❌ Not supported |
| 2.4.6 | 8.1, 8.2 | ✅ Supported (minimum) |
| 2.4.7 | 8.2, 8.3 | ✅ Supported |
| 2.4.8 | 8.3, 8.4 | ✅ Supported |
| 2.4.9 | 8.3, 8.4, 8.5 | ✅ Recommended |

## Feature Availability by Version

| Feature | 1.0.x | 1.1.x | 1.13.x | 1.14.x | 1.15.x | Latest |
|---------|-------|-------|--------|--------|--------|--------|
| Basic Integration | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| MSI Support | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Async Processing | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Message Queue Support | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ |
| Advanced Logging | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Enhanced Error Handling | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ |
| PHP 8.3 Support | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ |
| PHP 8.4 Support | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| Initial Setup CLI | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ |
| Data Purge Tools | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ |
| GraphQL API | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |

## Upgrade Paths

### From Magento 2.4.5 or earlier

1. ⬆️ Upgrade PHP to a version your target Magento release supports (see the [compatibility matrix](#compatibility-matrix))
2. ⬆️ Upgrade to Magento 2.4.6 or higher
3. 📦 Install or update the connector

```bash
composer require byte8/magento-plentyone-suite  # or magento-plentyone-suite-ac
```

### Within Magento 2.4.6+

Update the connector to the latest release:

```bash
composer update byte8/magento-plentyone-suite --with-dependencies  # or magento-plentyone-suite-ac
bin/magento setup:upgrade
bin/magento setup:di:compile
bin/magento cache:flush
```

## Edition Differences

### Open Source vs Adobe Commerce

Both editions provide the same core functionality:

| Feature | Open Source | Adobe Commerce |
|---------|------------|----------------|
| Product Sync | ✅ | ✅ |
| Order Processing | ✅ | ✅ |
| Inventory Management | ✅ | ✅ |
| Customer Sync | ✅ | ✅ |
| MSI Support | ✅ | ✅ |
| B2B Features | ❌ | ✅ |
| Staging & Preview | ❌ | ✅ |
| Advanced Reporting | ❌ | ✅ |

:::tip Choosing the Right Edition
Always use the package that matches your Magento edition:
- Magento Open Source → `mage2plenty-os`
- Adobe Commerce → `mage2plenty-ac`

Using the wrong package may cause compatibility issues.
:::

## Release Schedule

We maintain an active development cycle with regular updates:

- **Bi-weekly Updates**: Every 2 weeks for bug fixes, improvements, and minor features
- **Minor Versions**: Monthly for new features and enhancements
- **Major Versions**: Annually or when new Magento major versions are released
- **Security Patches**: As needed, typically within 24-48 hours of discovery

### Staying Updated

Subscribe to updates:
1. Watch our [GitHub repository](https://github.com/byte8/mage2plenty)
2. Check the [Changelog](/blog) regularly
3. Enable notifications in your account dashboard

## Testing Compatibility

Before upgrading, always test in a staging environment:

```bash
# Check current versions
bin/magento --version
php -v
composer show byte8/magento-plentyone-suite  # or mage2plenty-ac

# Run system check
bin/magento plenty:system:check

# Test connection
bin/magento plenty:client:test
```

## Getting Help

If you need assistance with version compatibility:

- 📖 Check our [System Requirements](/docs/system-requirements)
- 📘 Review the [Installation Guide](/docs/installation/composer-installation)
- 📧 Contact support: support@byte8.io
- 📞 Call us: +44 2080 587 795 (GMT working hours)
- 🐛 Report issues: [GitHub Issues](https://github.com/byte8/mage2plenty/issues)

## Important Notes

:::warning Security Notice
Magento versions prior to 2.4.6 are not supported. Running older versions poses **significant security risks**. Please upgrade immediately.
:::

:::tip Best Practice
Always test upgrades in a staging environment before applying to production. This helps identify any compatibility issues before they affect your live store.
:::

:::info Performance Tip
For best performance and security, always use:
- Latest version of Magento (currently 2.4.9)
- Latest PHP version compatible with your Magento
- Latest Mage2Plenty version for your Magento edition
:::
