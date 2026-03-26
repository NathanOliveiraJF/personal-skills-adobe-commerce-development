# API Templates & Advanced Patterns

## GraphQL Cache Identity

```php
<?php
declare(strict_types=1);

namespace Vendor\Module\Model\Resolver;

use Magento\Framework\GraphQl\Query\Resolver\IdentityInterface;

class EntityIdentity implements IdentityInterface
{
    private const CACHE_TAG = 'vendor_module_entity';

    public function getIdentities(array $resolvedData): array
    {
        $ids = [];

        if (!empty($resolvedData['entity_id'])) {
            $ids[] = sprintf('%s_%s', self::CACHE_TAG, $resolvedData['entity_id']);
        }

        // For list queries
        if (!empty($resolvedData['items'])) {
            foreach ($resolvedData['items'] as $item) {
                if (!empty($item['entity_id'])) {
                    $ids[] = sprintf('%s_%s', self::CACHE_TAG, $item['entity_id']);
                }
            }
        }

        return $ids;
    }
}
```

## REST: SearchCriteria response format

The REST framework automatically maps `SearchResultsInterface` to:
```json
{
    "items": [...],
    "search_criteria": { "filter_groups": [...], "page_size": 20, "current_page": 1 },
    "total_count": 42
}
```

## REST: Data object with extension attributes

```php
// Api/Data/EntityInterface.php — add extension attributes getter/setter
use Magento\Framework\Api\ExtensibleDataInterface;

interface EntityInterface extends ExtensibleDataInterface
{
    public function getExtensionAttributes(): ?\Vendor\Module\Api\Data\EntityExtensionInterface;
    public function setExtensionAttributes(\Vendor\Module\Api\Data\EntityExtensionInterface $extensionAttributes): self;
}

// etc/extension_attributes.xml
<?xml version="1.0"?>
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:noNamespaceSchemaLocation="urn:magento:framework:Api/etc/extension_attributes.xsd">
    <extension_attributes for="Vendor\Module\Api\Data\EntityInterface">
        <attribute code="extra_field" type="string"/>
    </extension_attributes>
</config>
```

## GraphQL: Context for customer queries

```php
// Check if user is logged in
$customerId = $context->getUserId();
$isCustomer = $context->getExtensionAttributes()->getIsCustomer();

if (!$isCustomer || !$customerId) {
    throw new GraphQlAuthorizationException(__('Customer authentication required.'));
}

// Get store from context
$store = $context->getExtensionAttributes()->getStore();
$storeId = (int) $store->getId();
```

## GraphQL: List resolver with SearchCriteria

```php
<?php
declare(strict_types=1);

namespace Vendor\Module\Model\Resolver;

use Magento\Framework\Api\SearchCriteriaBuilder;
use Magento\Framework\GraphQl\Config\Element\Field;
use Magento\Framework\GraphQl\Query\ResolverInterface;
use Magento\Framework\GraphQl\Schema\Type\ResolveInfo;
use Vendor\Module\Api\EntityRepositoryInterface;

class EntitiesResolver implements ResolverInterface
{
    public function __construct(
        private readonly EntityRepositoryInterface $entityRepository,
        private readonly SearchCriteriaBuilder $searchCriteriaBuilder,
    ) {}

    public function resolve(Field $field, mixed $context, ResolveInfo $info, ?array $value = null, ?array $args = null): array
    {
        $pageSize    = $args['pageSize'] ?? 20;
        $currentPage = $args['currentPage'] ?? 1;

        $this->searchCriteriaBuilder->setPageSize($pageSize);
        $this->searchCriteriaBuilder->setCurrentPage($currentPage);

        // Apply filters from args
        if (!empty($args['filter']['status']['eq'])) {
            $this->searchCriteriaBuilder->addFilter('status', $args['filter']['status']['eq']);
        }

        $searchCriteria = $this->searchCriteriaBuilder->create();
        $results        = $this->entityRepository->getList($searchCriteria);

        $items = [];
        foreach ($results->getItems() as $entity) {
            $items[] = [
                'entity_id' => $entity->getEntityId(),
                'name'      => $entity->getName(),
                'status'    => $entity->getStatus(),
                'model'     => $entity,
            ];
        }

        return [
            'total_count' => $results->getTotalCount(),
            'items'       => $items,
            'page_info'   => [
                'page_size'    => $pageSize,
                'current_page' => $currentPage,
                'total_pages'  => (int) ceil($results->getTotalCount() / $pageSize),
            ],
        ];
    }
}
```

## REST: Authentication via Integration Token

```bash
# Get admin token
curl -X POST https://domain.com/rest/V1/integration/admin/token \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"password"}'

# Use token
curl -X GET https://domain.com/rest/V1/vendor/entities/1 \
  -H "Authorization: Bearer <token>"
```
