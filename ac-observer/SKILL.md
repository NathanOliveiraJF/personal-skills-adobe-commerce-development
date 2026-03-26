---
name: ac-observer
description: Create a Magento 2 observer for a dispatched event. Use when asked to listen to events, react to actions, or create event-driven logic in Adobe Commerce.
argument-hint: [event_name] [Vendor/Module] [ObserverName]
---

# Create Adobe Commerce Observer: $ARGUMENTS

Create a Magento 2 event observer following best practices.

## Steps

### 1. Parse arguments from `$ARGUMENTS`
- **Event name**: snake_case event identifier (e.g. `catalog_product_save_after`)
- **Module**: `Vendor\Module` where the observer lives
- **Observer name**: PascalCase class name (e.g. `UpdateProductCache`)

If missing, ask before proceeding.

### 2. Determine event scope

| File location | Scope |
|--------------|-------|
| `etc/events.xml` | All areas (frontend + adminhtml + crontab + etc.) |
| `etc/frontend/events.xml` | Frontend only |
| `etc/adminhtml/events.xml` | Admin panel only |
| `etc/crontab/events.xml` | Cron context only |

Ask the user which scope if not obvious from context.

### 3. Identify event data

Look up what data is available on the event's `$observer` object:
- `$observer->getEvent()->getData('key')` — generic
- `$observer->getEvent()->getProduct()` — typed getter (preferred)

Common event data patterns:
- `catalog_product_save_after` → `$observer->getEvent()->getProduct()` returns `ProductInterface`
- `checkout_cart_add_product_complete` → `$observer->getEvent()->getProduct()`, `getRequest()`, `getResponse()`
- `customer_login` → `$observer->getEvent()->getCustomer()` returns `CustomerInterface`
- `sales_order_place_after` → `$observer->getEvent()->getOrder()` returns `OrderInterface`

### 4. Generate Observer class

**Path**: `{ModulePath}/Observer/{ObserverName}.php`

```php
<?php
declare(strict_types=1);

namespace Vendor\Module\Observer;

use Magento\Framework\Event\Observer;
use Magento\Framework\Event\ObserverInterface;
use Magento\Catalog\Api\Data\ProductInterface;
use Psr\Log\LoggerInterface;

class UpdateProductCache implements ObserverInterface
{
    public function __construct(
        private readonly LoggerInterface $logger,
        // Inject only what you need; keep observers lean
    ) {}

    public function execute(Observer $observer): void
    {
        /** @var ProductInterface $product */
        $product = $observer->getEvent()->getProduct();

        if ($product === null) {
            return;
        }

        try {
            // Business logic here — keep it focused on ONE responsibility
            $this->logger->info('Product saved', ['sku' => $product->getSku()]);
        } catch (\Exception $e) {
            // Log but do NOT rethrow unless you intentionally want to block the event
            $this->logger->error('Observer error: ' . $e->getMessage());
        }
    }
}
```

### 5. Register in etc/events.xml

```xml
<?xml version="1.0"?>
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:noNamespaceSchemaLocation="urn:magento:framework:Event/etc/events.xsd">
    <event name="catalog_product_save_after">
        <observer name="vendor_module_update_product_cache"
                  instance="Vendor\Module\Observer\UpdateProductCache"/>
    </event>
</config>
```

**Naming convention for observer `name`**: `{vendor}_{module}_{observer_class_snake_case}`

### 6. Dispatching a custom event (if creating a new one)

```php
// In your model/service class, inject EventManagerInterface
use Magento\Framework\Event\ManagerInterface as EventManager;

public function __construct(
    private readonly EventManager $eventManager,
) {}

public function doSomething(EntityInterface $entity): void
{
    // Dispatch before
    $this->eventManager->dispatch('vendor_module_entity_save_before', [
        'entity' => $entity,
    ]);

    // ... save logic ...

    // Dispatch after
    $this->eventManager->dispatch('vendor_module_entity_save_after', [
        'entity' => $entity,
    ]);
}
```

### 7. Observer best practices checklist

- [ ] Observer implements `ObserverInterface` (single `execute(Observer $observer): void`)
- [ ] Narrow scope (`etc/frontend/events.xml` vs global) — don't run in all areas needlessly
- [ ] Exception is caught and logged — never let an observer break the main flow unintentionally
- [ ] Single responsibility — one observer = one concern
- [ ] Observer is **stateless** between calls (observers are singletons)
- [ ] No heavy blocking operations (queue them instead)
- [ ] If logic is complex, delegate to a service class — keep observer thin
- [ ] Observer `name` in XML is unique across the module

### 8. When to use Observer vs Plugin

| Scenario | Use |
|---------|-----|
| React to something that already happened | **Observer** |
| Modify method input/output | **Plugin** |
| The event is already dispatched | **Observer** |
| You need the return value of a method | **Plugin (after)** |
| Cross-cutting concern across many classes | **Observer** |

For examples see [examples.md](examples.md).
