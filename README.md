[![Latest Stable Version](https://poser.pugx.org/avenyra/module-base/v)](https://packagist.org/packages/avenyra/module-base)
[![Total Downloads](https://poser.pugx.org/avenyra/module-base/downloads)](https://packagist.org/packages/avenyra/module-base)
[![License](https://poser.pugx.org/avenyra/module-base/license)](https://packagist.org/packages/avenyra/module-base)

# Avenyra Base Module

A Magento 2 base module that provides shared admin menu, ACL resource, and system configuration tab structure for Avenyra extensions.

## Features

- **Admin Menu**: Adds the top-level **Avenyra** menu item in Magento Admin
- **ACL Resource**: Defines `Avenyra_Base::avenyra` for role-based access control
- **Configuration Tab**: Registers the **Avenyra** tab under **Stores > Configuration**

## System Requirements

- **PHP**: 8.1+
- **Magento**: 2.4.5+

## Installation

### Via Composer (Recommended)

```bash
composer require avenyra/module-base
php bin/magento module:enable Avenyra_Base
php bin/magento setup:upgrade
php bin/magento setup:di:compile
php bin/magento cache:flush
```

## Support

Found a bug or issue? Please <a href="https://github.com/Avenyra/magento2-Base/issues">open an issue</a> on GitHub.

## Author

**Avenyra Solutions**

## License

This module is licensed under the [MIT License](https://opensource.org/licenses/MIT).
