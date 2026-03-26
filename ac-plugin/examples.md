# Plugin Examples & Advanced Patterns

## 1. After plugin with injected dependency

```php
<?php
declare(strict_types=1);

namespace Vendor\Module\Plugin;

use Magento\Catalog\Api\Data\ProductInterface;
use Magento\Catalog\Api\ProductRepositoryInterface;
use Psr\Log\LoggerInterface;

class ProductRepositoryPlugin
{
    public function __construct(
        private readonly LoggerInterface $logger,
    ) {}

    public function afterGet(
        ProductRepositoryInterface $subject,
        ProductInterface $result,
    ): ProductInterface {
        $this->logger->debug('Product loaded', ['sku' => $result->getSku()]);
        return $result;
    }
}
```

## 2. Before plugin modifying multiple arguments

```php
<?php
declare(strict_types=1);

namespace Vendor\Module\Plugin;

use Magento\Catalog\Model\ResourceModel\Product\Collection;

class ProductCollectionPlugin
{
    /**
     * Add default filter before collection loads.
     * Return array must match the method's parameter order.
     */
    public function beforeLoad(
        Collection $subject,
        bool $printQuery = false,
        bool $logQuery = false,
    ): array {
        if (!$subject->isLoaded()) {
            $subject->addAttributeToFilter('visibility', ['neq' => 1]);
        }
        return [$printQuery, $logQuery];
    }
}
```

## 3. Around plugin used correctly (transaction wrapper)

```php
<?php
declare(strict_types=1);

namespace Vendor\Module\Plugin;

use Magento\Framework\DB\TransactionFactory;
use Magento\Sales\Api\OrderRepositoryInterface;
use Magento\Sales\Api\Data\OrderInterface;

class OrderSavePlugin
{
    public function __construct(
        private readonly TransactionFactory $transactionFactory,
    ) {}

    /**
     * Wrap order save in a DB transaction.
     * Around is justified here: we need to commit or rollback atomically.
     */
    public function aroundSave(
        OrderRepositoryInterface $subject,
        callable $proceed,
        OrderInterface $entity,
    ): OrderInterface {
        $transaction = $this->transactionFactory->create();
        try {
            $result = $proceed($entity);
            $transaction->save();
            return $result;
        } catch (\Exception $e) {
            $transaction->rollBack();
            throw $e;
        }
    }
}
```

## 4. Plugin on interface (preferred over concrete class)

```xml
<!-- di.xml: target the interface, not the concrete class -->
<type name="Magento\Catalog\Api\ProductRepositoryInterface">
    <plugin name="vendor_module_product_repo_plugin"
            type="Vendor\Module\Plugin\ProductRepositoryPlugin"
            sortOrder="20"/>
</type>
```

Targeting interfaces ensures the plugin applies regardless of which concrete class is used as preference.

## 5. Disabling a third-party plugin

```xml
<!-- di.xml: disable a conflicting plugin from another vendor -->
<type name="Magento\Catalog\Model\Product">
    <plugin name="other_vendor_conflicting_plugin" disabled="true"/>
</type>
```

## 6. sortOrder behavior

```
sortOrder:  10   20   30
before:     runs 10 → 20 → 30  (ascending)
after:      runs 30 → 20 → 10  (descending — wrapping model)
around:     before part: 10 → 20 → 30
            after part:  30 → 20 → 10
```

## Common mistakes to avoid

| Mistake | Fix |
|---------|-----|
| `around` for simple value modification | Use `after` instead |
| Plugin on `final` class method | Use event/observer or preference |
| Plugin on `protected` method | Not allowed — only `public` methods |
| Injecting plugin's target class into plugin constructor | Circular dependency — use a factory or accessor |
| Forgetting to call `$proceed` in `around` | Always call unless intentionally blocking execution |
| Plugin on `__construct` | Not supported in Magento |
