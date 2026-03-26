---
name: ac-api
description: Create Adobe Commerce REST API endpoints or GraphQL schema/resolvers. Use when asked to expose data via API, create endpoints, add GraphQL queries/mutations, or build service contracts for external access.
argument-hint: [rest|graphql] [resource-path or query-name] [Vendor/Module]
---

# Create Adobe Commerce API: $ARGUMENTS

Create REST endpoints and/or GraphQL schema following Adobe Commerce best practices.

## Steps

### 1. Parse arguments from `$ARGUMENTS`
- **Type**: `rest`, `graphql`, or `both`
- **Resource/Query name**: e.g. `vendor/entities` or `vendorEntities`
- **Module**: `Vendor\Module`

If type is unclear, ask the user.

---

## REST API

### Step R1 — Define interface and implementation

All REST endpoints must expose a **service contract interface** from `Api/`:

```php
// Api/EntityManagementInterface.php
<?php
declare(strict_types=1);

namespace Vendor\Module\Api;

use Vendor\Module\Api\Data\EntityInterface;
use Magento\Framework\Api\SearchCriteriaInterface;
use Magento\Framework\Api\SearchResultsInterface;

/**
 * @api
 */
interface EntityManagementInterface
{
    /**
     * @param int $id
     * @return \Vendor\Module\Api\Data\EntityInterface
     * @throws \Magento\Framework\Exception\NoSuchEntityException
     */
    public function get(int $id): EntityInterface;

    /**
     * @param \Magento\Framework\Api\SearchCriteriaInterface $searchCriteria
     * @return \Magento\Framework\Api\SearchResultsInterface
     */
    public function getList(SearchCriteriaInterface $searchCriteria): SearchResultsInterface;

    /**
     * @param \Vendor\Module\Api\Data\EntityInterface $entity
     * @return \Vendor\Module\Api\Data\EntityInterface
     */
    public function save(EntityInterface $entity): EntityInterface;

    /**
     * @param int $id
     * @return bool
     */
    public function deleteById(int $id): bool;
}
```

> All parameter and return types on `@api` interfaces **must** be annotated with `@param`/`@return` using fully-qualified class names — the REST framework uses these for serialization/deserialization.

### Step R2 — etc/webapi.xml

```xml
<?xml version="1.0"?>
<routes xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:noNamespaceSchemaLocation="urn:magento:module:Magento_Webapi:etc/webapi.xsd">

    <!-- GET single entity -->
    <route url="/V1/vendor/entities/:id" method="GET">
        <service class="Vendor\Module\Api\EntityManagementInterface" method="get"/>
        <resources>
            <resource ref="Vendor_Module::entity"/>
        </resources>
    </route>

    <!-- GET list with search criteria -->
    <route url="/V1/vendor/entities" method="GET">
        <service class="Vendor\Module\Api\EntityManagementInterface" method="getList"/>
        <resources>
            <resource ref="Vendor_Module::entity"/>
        </resources>
    </route>

    <!-- POST create -->
    <route url="/V1/vendor/entities" method="POST">
        <service class="Vendor\Module\Api\EntityManagementInterface" method="save"/>
        <resources>
            <resource ref="Vendor_Module::entity"/>
        </resources>
    </route>

    <!-- PUT update -->
    <route url="/V1/vendor/entities/:id" method="PUT">
        <service class="Vendor\Module\Api\EntityManagementInterface" method="save"/>
        <resources>
            <resource ref="Vendor_Module::entity"/>
        </resources>
    </route>

    <!-- DELETE -->
    <route url="/V1/vendor/entities/:id" method="DELETE">
        <service class="Vendor\Module\Api\EntityManagementInterface" method="deleteById"/>
        <resources>
            <resource ref="Vendor_Module::entity"/>
        </resources>
    </route>

    <!-- Public endpoint (no auth) — use only when truly public -->
    <route url="/V1/vendor/entities/public/:id" method="GET">
        <service class="Vendor\Module\Api\EntityManagementInterface" method="get"/>
        <resources>
            <resource ref="anonymous"/>
        </resources>
    </route>
</routes>
```

ACL resources: use `anonymous` (no auth), `self` (authenticated customer), or a module ACL resource for admin.

### Step R3 — Register preference in di.xml

```xml
<preference for="Vendor\Module\Api\EntityManagementInterface"
            type="Vendor\Module\Model\EntityRepository"/>
```

---

## GraphQL API

### Step G1 — etc/schema.graphqls

```graphql
type Query {
    vendorEntity(id: Int! @doc(description: "Entity ID")): VendorEntity
        @resolver(class: "Vendor\\Module\\Model\\Resolver\\EntityResolver")
        @doc(description: "Get a single entity by ID")
        @cache(cacheIdentity: "Vendor\\Module\\Model\\Resolver\\EntityIdentity")

    vendorEntities(
        filter: VendorEntityFilterInput
        pageSize: Int = 20 @doc(description: "Max items per page")
        currentPage: Int = 1
    ): VendorEntitySearchResult
        @resolver(class: "Vendor\\Module\\Model\\Resolver\\EntitiesResolver")
        @doc(description: "Search entities")
}

type Mutation {
    saveVendorEntity(input: VendorEntityInput!): VendorEntityOutput
        @resolver(class: "Vendor\\Module\\Model\\Resolver\\SaveEntityResolver")
        @doc(description: "Create or update an entity")
}

type VendorEntity {
    entity_id: Int @doc(description: "Entity ID")
    name: String @doc(description: "Entity name")
    status: Int @doc(description: "Status (1=enabled, 0=disabled)")
}

type VendorEntitySearchResult {
    items: [VendorEntity] @doc(description: "Matched entities")
    page_info: SearchResultPageInfo @doc(description: "Pagination info")
    total_count: Int @doc(description: "Total matches")
}

input VendorEntityFilterInput {
    name: FilterEqualTypeInput
    status: FilterEqualTypeInput
}

input VendorEntityInput {
    entity_id: Int
    name: String!
    status: Int
}

type VendorEntityOutput {
    entity: VendorEntity
}
```

### Step G2 — Query Resolver

```php
<?php
declare(strict_types=1);

namespace Vendor\Module\Model\Resolver;

use Magento\Framework\Exception\NoSuchEntityException;
use Magento\Framework\GraphQl\Config\Element\Field;
use Magento\Framework\GraphQl\Exception\GraphQlInputException;
use Magento\Framework\GraphQl\Exception\GraphQlNoSuchEntityException;
use Magento\Framework\GraphQl\Query\ResolverInterface;
use Magento\Framework\GraphQl\Schema\Type\ResolveInfo;
use Vendor\Module\Api\EntityRepositoryInterface;

class EntityResolver implements ResolverInterface
{
    public function __construct(
        private readonly EntityRepositoryInterface $entityRepository,
    ) {}

    public function resolve(
        Field $field,
        mixed $context,
        ResolveInfo $info,
        ?array $value = null,
        ?array $args = null,
    ): array {
        if (empty($args['id'])) {
            throw new GraphQlInputException(__('Entity id is required'));
        }

        try {
            $entity = $this->entityRepository->getById((int) $args['id']);
        } catch (NoSuchEntityException $e) {
            throw new GraphQlNoSuchEntityException(__($e->getMessage()));
        }

        return [
            'entity_id' => $entity->getEntityId(),
            'name'      => $entity->getName(),
            'status'    => $entity->getStatus(),
            'model'     => $entity, // pass model for child resolvers
        ];
    }
}
```

### Step G3 — Mutation Resolver

```php
<?php
declare(strict_types=1);

namespace Vendor\Module\Model\Resolver;

use Magento\Framework\GraphQl\Config\Element\Field;
use Magento\Framework\GraphQl\Exception\GraphQlAuthorizationException;
use Magento\Framework\GraphQl\Exception\GraphQlInputException;
use Magento\Framework\GraphQl\Query\ResolverInterface;
use Magento\Framework\GraphQl\Schema\Type\ResolveInfo;
use Vendor\Module\Api\Data\EntityInterfaceFactory;
use Vendor\Module\Api\EntityRepositoryInterface;

class SaveEntityResolver implements ResolverInterface
{
    public function __construct(
        private readonly EntityRepositoryInterface $entityRepository,
        private readonly EntityInterfaceFactory $entityFactory,
    ) {}

    public function resolve(
        Field $field,
        mixed $context,
        ResolveInfo $info,
        ?array $value = null,
        ?array $args = null,
    ): array {
        // Auth check
        if (false === $context->getExtensionAttributes()->getIsCustomer()) {
            throw new GraphQlAuthorizationException(__('Authentication required.'));
        }

        $input = $args['input'] ?? [];
        if (empty($input['name'])) {
            throw new GraphQlInputException(__('Name is required'));
        }

        $entity = $this->entityFactory->create();
        $entity->setName($input['name']);
        $entity->setStatus((int) ($input['status'] ?? 1));

        $saved = $this->entityRepository->save($entity);

        return ['entity' => ['entity_id' => $saved->getEntityId(), 'name' => $saved->getName()]];
    }
}
```

### Step G4 — GraphQL checklist

- [ ] All types have `@doc(description: "...")` annotations
- [ ] Resolvers throw `GraphQl*Exception` types (not base PHP exceptions)
- [ ] Queries that return lists use pagination (`pageSize`, `currentPage`, `total_count`)
- [ ] Cache identity class implements `IdentityInterface` for cacheable queries
- [ ] Auth-required mutations check `$context->getExtensionAttributes()->getIsCustomer()`
- [ ] `model` key passed in array for nested resolvers to avoid N+1

For more examples see [templates.md](templates.md).
