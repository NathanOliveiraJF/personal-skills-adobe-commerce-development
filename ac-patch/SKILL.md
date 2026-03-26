---
name: ac-patch
description: Create Adobe Commerce data patches or schema patches. Use when asked to seed data, migrate data, add/modify database columns, create EAV attributes, or perform one-time setup operations.
argument-hint: [data|schema] [PatchName] [Vendor/Module]
---

# Create Adobe Commerce Patch: $ARGUMENTS

Create a `DataPatchInterface` or `SchemaPatchInterface` following best practices.

## Rules

- **NEVER** create `InstallSchema`, `UpgradeSchema`, `InstallData`, or `UpgradeData` — these are deprecated.
- DDL changes (columns, tables, indexes) → **Schema Patch** or `db_schema.xml`
- DML changes (insert/update data, EAV attributes) → **Data Patch**
- Each patch runs **exactly once** and is tracked in `patch_list` table.
- Patch class name must be **globally unique** within the module.

## Decision: Schema Patch vs db_schema.xml

| Use | When |
|-----|------|
| `db_schema.xml` | New tables or columns you control from scratch |
| Schema Patch | Complex DDL that can't be expressed declaratively (e.g. data-dependent column changes) |

Prefer `db_schema.xml` for most DDL. Use Schema Patch only when needed.

---

## Data Patch

### Path: `Setup/Patch/Data/{PatchName}.php`

```php
<?php
declare(strict_types=1);

namespace Vendor\Module\Setup\Patch\Data;

use Magento\Framework\Setup\ModuleDataSetupInterface;
use Magento\Framework\Setup\Patch\DataPatchInterface;
use Magento\Framework\Setup\Patch\PatchRevertableInterface;

class AddInitialCategories implements DataPatchInterface, PatchRevertableInterface
{
    public function __construct(
        private readonly ModuleDataSetupInterface $moduleDataSetup,
    ) {}

    public function apply(): self
    {
        $this->moduleDataSetup->startSetup();

        $connection = $this->moduleDataSetup->getConnection();
        $table      = $this->moduleDataSetup->getTable('vendor_module_category');

        $connection->insertMultiple($table, [
            ['name' => 'Category A', 'status' => 1],
            ['name' => 'Category B', 'status' => 1],
        ]);

        $this->moduleDataSetup->endSetup();

        return $this;
    }

    public function revert(): void
    {
        $this->moduleDataSetup->startSetup();
        $this->moduleDataSetup->getConnection()
            ->delete($this->moduleDataSetup->getTable('vendor_module_category'));
        $this->moduleDataSetup->endSetup();
    }

    public static function getDependencies(): array
    {
        // List patch class names this patch depends on
        return [];
    }

    public function getAliases(): array
    {
        // Old class names this patch replaces (for migrations)
        return [];
    }
}
```

---

## Data Patch: Create EAV Attribute

```php
<?php
declare(strict_types=1);

namespace Vendor\Module\Setup\Patch\Data;

use Magento\Customer\Model\Customer;
use Magento\Customer\Setup\CustomerSetupFactory;
use Magento\Eav\Model\Entity\Attribute\SetFactory as AttributeSetFactory;
use Magento\Framework\Setup\ModuleDataSetupInterface;
use Magento\Framework\Setup\Patch\DataPatchInterface;

class AddCustomerSubscriptionAttribute implements DataPatchInterface
{
    public function __construct(
        private readonly ModuleDataSetupInterface $moduleDataSetup,
        private readonly CustomerSetupFactory $customerSetupFactory,
        private readonly AttributeSetFactory $attributeSetFactory,
    ) {}

    public function apply(): self
    {
        $this->moduleDataSetup->startSetup();

        $customerSetup    = $this->customerSetupFactory->create(['setup' => $this->moduleDataSetup]);
        $customerEntity   = $customerSetup->getEavConfig()->getEntityType(Customer::ENTITY);
        $attributeSetId   = $customerEntity->getDefaultAttributeSetId();
        $attributeSet     = $this->attributeSetFactory->create();
        $attributeGroupId = $attributeSet->getDefaultGroupId($attributeSetId);

        $customerSetup->addAttribute(Customer::ENTITY, 'vendor_subscription_level', [
            'type'              => 'varchar',
            'label'             => 'Subscription Level',
            'input'             => 'select',
            'source'            => \Magento\Eav\Model\Entity\Attribute\Source\Table::class,
            'required'          => false,
            'default'           => '',
            'visible'           => true,
            'user_defined'      => true,
            'position'          => 100,
            'system'            => false,
            'option'            => ['values' => ['Basic', 'Standard', 'Premium']],
        ]);

        $attribute = $customerSetup->getEavConfig()
            ->getAttribute(Customer::ENTITY, 'vendor_subscription_level')
            ->addData([
                'attribute_set_id'   => $attributeSetId,
                'attribute_group_id' => $attributeGroupId,
                'used_in_forms'      => ['adminhtml_customer', 'customer_account_edit'],
            ]);

        $attribute->save();

        $this->moduleDataSetup->endSetup();

        return $this;
    }

    public static function getDependencies(): array
    {
        return [];
    }

    public function getAliases(): array
    {
        return [];
    }
}
```

---

## Data Patch: Create Product Attribute (catalog_product)

```php
<?php
declare(strict_types=1);

namespace Vendor\Module\Setup\Patch\Data;

use Magento\Catalog\Setup\CategorySetupFactory;
use Magento\Eav\Setup\EavSetupFactory;
use Magento\Framework\Setup\ModuleDataSetupInterface;
use Magento\Framework\Setup\Patch\DataPatchInterface;

class AddProductWarrantyAttribute implements DataPatchInterface
{
    public function __construct(
        private readonly ModuleDataSetupInterface $moduleDataSetup,
        private readonly EavSetupFactory $eavSetupFactory,
    ) {}

    public function apply(): self
    {
        $eavSetup = $this->eavSetupFactory->create(['setup' => $this->moduleDataSetup]);

        $eavSetup->addAttribute(
            \Magento\Catalog\Model\Product::ENTITY,
            'vendor_warranty_months',
            [
                'type'                    => 'int',
                'label'                   => 'Warranty (months)',
                'input'                   => 'text',
                'required'                => false,
                'sort_order'              => 100,
                'global'                  => \Magento\Eav\Model\Entity\Attribute\ScopedAttributeInterface::SCOPE_STORE,
                'visible'                 => true,
                'user_defined'            => true,
                'used_in_product_listing' => true,
                'visible_on_front'        => true,
                'group'                   => 'General',
            ]
        );

        return $this;
    }

    public static function getDependencies(): array
    {
        return [];
    }

    public function getAliases(): array
    {
        return [];
    }
}
```

---

## Schema Patch

Use only for complex DDL that `db_schema.xml` cannot handle declaratively.

### Path: `Setup/Patch/Schema/{PatchName}.php`

```php
<?php
declare(strict_types=1);

namespace Vendor\Module\Setup\Patch\Schema;

use Magento\Framework\DB\Ddl\Table;
use Magento\Framework\Setup\SchemaSetupInterface;
use Magento\Framework\Setup\Patch\SchemaPatchInterface;

class AddIndexToLegacyTable implements SchemaPatchInterface
{
    public function __construct(
        private readonly SchemaSetupInterface $schemaSetup,
    ) {}

    public function apply(): self
    {
        $this->schemaSetup->startSetup();

        $connection = $this->schemaSetup->getConnection();
        $tableName  = $this->schemaSetup->getTable('legacy_external_table');

        if ($connection->isTableExists($tableName)) {
            $connection->addIndex(
                $tableName,
                $this->schemaSetup->getIdxName($tableName, ['customer_id', 'status']),
                ['customer_id', 'status']
            );
        }

        $this->schemaSetup->endSetup();

        return $this;
    }

    public static function getDependencies(): array
    {
        return [];
    }

    public function getAliases(): array
    {
        return [];
    }
}
```

---

## Patch checklist

- [ ] Class implements `DataPatchInterface` or `SchemaPatchInterface`
- [ ] `apply()` returns `$this` (self)
- [ ] `startSetup()` / `endSetup()` wrap all DB operations
- [ ] `getDependencies()` lists patches that must run first
- [ ] Implement `PatchRevertableInterface` + `revert()` if rollback is needed
- [ ] **No** `InstallData`, `UpgradeData`, `InstallSchema`, `UpgradeSchema`
- [ ] Class name is unique within the module (will conflict if duplicate)
