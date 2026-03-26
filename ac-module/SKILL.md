---
name: ac-module
description: Scaffold a new Adobe Commerce (Magento 2+) module with proper structure, registration, di.xml, and boilerplate. Use when asked to create a new Magento module.
argument-hint: [Vendor] [Module] [description]
disable-model-invocation: true
allowed-tools: Read, Write, Bash(mkdir *)
---

# Create Adobe Commerce Module: $ARGUMENTS

Scaffold a complete Adobe Commerce (Magento 2+) module following best practices.

## Steps

### 1. Parse arguments
Extract from `$ARGUMENTS`:
- **Vendor**: first word (PascalCase) — default `Acme` if not given
- **Module**: second word (PascalCase) — required
- **Description**: remaining words — used in composer.json

If the module name is unclear, ask before proceeding.

### 2. Determine base path
Check if `app/code/` exists in the current working directory. If so, use:
```
app/code/{Vendor}/{Module}/
```
Otherwise create at:
```
{Vendor}/{Module}/
```

### 3. Create directory structure
```
{Vendor}/{Module}/
├── registration.php
├── composer.json
├── etc/
│   ├── module.xml
│   └── di.xml
└── (additional dirs per feature flags below)
```

### 4. Generate each file

**registration.php**
```php
<?php
declare(strict_types=1);

use Magento\Framework\Component\ComponentRegistrar;

ComponentRegistrar::register(
    ComponentRegistrar::MODULE,
    '{Vendor}_{Module}',
    __DIR__
);
```

**etc/module.xml**
```xml
<?xml version="1.0"?>
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:noNamespaceSchemaLocation="urn:magento:framework:Module/etc/module.xsd">
    <module name="{Vendor}_{Module}"/>
</config>
```

**etc/di.xml**
```xml
<?xml version="1.0"?>
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:noNamespaceSchemaLocation="urn:magento:framework:ObjectManager/etc/config.xsd">
</config>
```

**composer.json**
```json
{
    "name": "{vendor-lowercase}/{module-lowercase}",
    "description": "{description}",
    "type": "magento2-module",
    "version": "1.0.0",
    "require": {
        "php": ">=8.2",
        "magento/framework": "*"
    },
    "autoload": {
        "files": ["registration.php"],
        "psr-4": {
            "{Vendor}\\{Module}\\": ""
        }
    }
}
```

### 5. Ask about optional components

After generating the base files, ask the user which optional components to add:

- **Model/Repository**: `Api/Data/EntityInterface.php`, `Model/Data/Entity.php`, `Model/ResourceModel/Entity.php`, `Model/ResourceModel/Entity/Collection.php`, `Model/EntityRepository.php`, `Api/EntityRepositoryInterface.php`
- **Declarative Schema**: `etc/db_schema.xml`, `etc/db_schema_whitelist.json`
- **REST API**: `etc/webapi.xml`
- **Events**: `etc/events.xml`
- **Admin Controller**: `etc/adminhtml/routes.xml`, `etc/adminhtml/menu.xml`, `etc/acl.xml`, `Controller/Adminhtml/` structure
- **Frontend Controller**: `etc/frontend/routes.xml`, `Controller/Index/Index.php`
- **Data Patch**: `Setup/Patch/Data/InitialData.php`

Generate only the selected components. For templates of each component see [templates.md](templates.md).

### 6. Post-scaffold reminder

After creating files, remind the user to run:
```bash
bin/magento module:enable {Vendor}_{Module}
bin/magento setup:upgrade
bin/magento cache:flush
```
