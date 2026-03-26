# Observer Examples

## 1. Send notification after order placed

```php
<?php
declare(strict_types=1);

namespace Vendor\Module\Observer;

use Magento\Framework\Event\Observer;
use Magento\Framework\Event\ObserverInterface;
use Magento\Sales\Api\Data\OrderInterface;
use Vendor\Module\Service\NotificationService;
use Psr\Log\LoggerInterface;

class SendOrderNotification implements ObserverInterface
{
    public function __construct(
        private readonly NotificationService $notificationService,
        private readonly LoggerInterface $logger,
    ) {}

    public function execute(Observer $observer): void
    {
        /** @var OrderInterface $order */
        $order = $observer->getEvent()->getOrder();

        try {
            $this->notificationService->sendOrderConfirmation($order);
        } catch (\Exception $e) {
            $this->logger->error(
                'Failed to send order notification',
                ['order_id' => $order->getEntityId(), 'error' => $e->getMessage()]
            );
        }
    }
}
```

```xml
<!-- etc/events.xml -->
<event name="sales_order_place_after">
    <observer name="vendor_module_send_order_notification"
              instance="Vendor\Module\Observer\SendOrderNotification"/>
</event>
```

## 2. Add custom data to product before save

```php
<?php
declare(strict_types=1);

namespace Vendor\Module\Observer;

use Magento\Catalog\Api\Data\ProductInterface;
use Magento\Framework\Event\Observer;
use Magento\Framework\Event\ObserverInterface;

class EnrichProductBeforeSave implements ObserverInterface
{
    public function execute(Observer $observer): void
    {
        /** @var ProductInterface $product */
        $product = $observer->getEvent()->getProduct();

        // Only act on new products
        if (!$product->isObjectNew()) {
            return;
        }

        $product->setCustomAttribute('source', 'api');
    }
}
```

```xml
<!-- etc/adminhtml/events.xml (admin area only) -->
<event name="catalog_product_save_before">
    <observer name="vendor_module_enrich_product_before_save"
              instance="Vendor\Module\Observer\EnrichProductBeforeSave"/>
</event>
```

## 3. Dispatching and observing a custom event

```php
// In service: dispatch event with typed data object
$this->eventManager->dispatch('vendor_module_subscription_created', [
    'subscription' => $subscription, // SubscriptionInterface
    'customer'     => $customer,     // CustomerInterface
]);
```

```php
// Observer receiving the custom event
public function execute(Observer $observer): void
{
    $subscription = $observer->getEvent()->getSubscription();
    $customer     = $observer->getEvent()->getCustomer();
    // ...
}
```

## 4. Queue heavy work instead of doing it synchronously

```php
<?php
declare(strict_types=1);

namespace Vendor\Module\Observer;

use Magento\Framework\Event\Observer;
use Magento\Framework\Event\ObserverInterface;
use Magento\Framework\MessageQueue\PublisherInterface;

class PublishProductIndexJob implements ObserverInterface
{
    private const TOPIC = 'vendor.module.product.reindex';

    public function __construct(
        private readonly PublisherInterface $publisher,
    ) {}

    public function execute(Observer $observer): void
    {
        $product = $observer->getEvent()->getProduct();
        // Publish to queue instead of blocking the save request
        $this->publisher->publish(self::TOPIC, (string) $product->getId());
    }
}
```

## Common Magento Events Reference

| Event | When fired | Key data |
|-------|-----------|---------|
| `catalog_product_save_before` | Before product save | `product` |
| `catalog_product_save_after` | After product save | `product` |
| `catalog_product_delete_after` | After product delete | `product` |
| `checkout_cart_add_product_complete` | Item added to cart | `product`, `request`, `response` |
| `sales_order_place_after` | After order placed | `order` |
| `customer_login` | After customer login | `customer` |
| `customer_logout` | After customer logout | `customer` |
| `customer_register_success` | After registration | `customer`, `account_controller` |
| `adminhtml_customer_save_after` | After admin saves customer | `customer`, `request` |
| `cms_page_render` | CMS page rendered | `page`, `controller_action` |
| `controller_action_predispatch` | Before any controller | `controller_action`, `request` |
