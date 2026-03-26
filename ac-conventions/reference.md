# Adobe Commerce — Detailed Patterns Reference

## Module File Structure

```
app/code/Vendor/Module/
├── registration.php
├── composer.json
├── etc/
│   ├── module.xml
│   ├── di.xml
│   ├── events.xml
│   ├── webapi.xml
│   ├── acl.xml
│   ├── db_schema.xml
│   ├── db_schema_whitelist.json
│   └── adminhtml/
│       ├── routes.xml
│       └── menu.xml
├── Api/
│   ├── Data/
│   │   └── EntityInterface.php
│   └── EntityRepositoryInterface.php
├── Model/
│   ├── Entity.php
│   ├── EntityRepository.php
│   ├── ResourceModel/
│   │   ├── Entity.php
│   │   └── Entity/
│   │       └── Collection.php
│   └── Data/
│       └── Entity.php
├── Plugin/
├── Observer/
├── Controller/
│   ├── Adminhtml/
│   └── Index/
├── Block/
├── view/
│   ├── frontend/
│   │   ├── layout/
│   │   ├── templates/
│   │   └── web/
│   │       ├── css/
│   │       └── js/
│   └── adminhtml/
│       ├── layout/
│       └── templates/
└── Setup/
    └── Patch/
        ├── Data/
        └── Schema/
```

## registration.php

```php
<?php
declare(strict_types=1);

use Magento\Framework\Component\ComponentRegistrar;

ComponentRegistrar::register(
    ComponentRegistrar::MODULE,
    'Vendor_Module',
    __DIR__
);
```

## etc/module.xml

```xml
<?xml version="1.0"?>
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:noNamespaceSchemaLocation="urn:magento:framework:Module/etc/module.xsd">
    <module name="Vendor_Module" setup_version="1.0.0">
        <sequence>
            <module name="Magento_Catalog"/>
        </sequence>
    </module>
</config>
```

## Data Object (Api/Data/EntityInterface.php + Model/Data/Entity.php)

```php
// Interface
<?php
declare(strict_types=1);
namespace Vendor\Module\Api\Data;

interface EntityInterface
{
    public const ENTITY_ID = 'entity_id';
    public const NAME = 'name';
    public const STATUS = 'status';

    public function getEntityId(): ?int;
    public function getName(): string;
    public function setName(string $name): self;
    public function getStatus(): int;
    public function setStatus(int $status): self;
}

// Implementation (Model/Data/Entity.php)
<?php
declare(strict_types=1);
namespace Vendor\Module\Model\Data;

use Magento\Framework\DataObject;
use Vendor\Module\Api\Data\EntityInterface;

class Entity extends DataObject implements EntityInterface
{
    public function getEntityId(): ?int
    {
        return $this->getData(self::ENTITY_ID) !== null
            ? (int) $this->getData(self::ENTITY_ID)
            : null;
    }

    public function getName(): string
    {
        return (string) $this->getData(self::NAME);
    }

    public function setName(string $name): self
    {
        return $this->setData(self::NAME, $name);
    }

    public function getStatus(): int
    {
        return (int) $this->getData(self::STATUS);
    }

    public function setStatus(int $status): self
    {
        return $this->setData(self::STATUS, $status);
    }
}
```

## ResourceModel (Model/ResourceModel/Entity.php)

```php
<?php
declare(strict_types=1);
namespace Vendor\Module\Model\ResourceModel;

use Magento\Framework\Model\ResourceModel\Db\AbstractDb;

class Entity extends AbstractDb
{
    protected function _construct(): void
    {
        $this->_init('vendor_module_entity', 'entity_id');
    }
}
```

## Collection (Model/ResourceModel/Entity/Collection.php)

```php
<?php
declare(strict_types=1);
namespace Vendor\Module\Model\ResourceModel\Entity;

use Magento\Framework\Model\ResourceModel\Db\Collection\AbstractCollection;
use Vendor\Module\Model\Data\Entity;
use Vendor\Module\Model\ResourceModel\Entity as EntityResource;

class Collection extends AbstractCollection
{
    protected function _construct(): void
    {
        $this->_init(Entity::class, EntityResource::class);
    }
}
```

## Repository (Model/EntityRepository.php)

```php
<?php
declare(strict_types=1);
namespace Vendor\Module\Model;

use Magento\Framework\Api\SearchCriteriaInterface;
use Magento\Framework\Api\SearchResultsInterfaceFactory;
use Magento\Framework\Api\SearchCriteria\CollectionProcessorInterface;
use Magento\Framework\Exception\NoSuchEntityException;
use Magento\Framework\Exception\CouldNotSaveException;
use Magento\Framework\Exception\CouldNotDeleteException;
use Vendor\Module\Api\Data\EntityInterface;
use Vendor\Module\Api\Data\EntityInterfaceFactory;
use Vendor\Module\Api\EntityRepositoryInterface;
use Vendor\Module\Model\ResourceModel\Entity as EntityResource;
use Vendor\Module\Model\ResourceModel\Entity\CollectionFactory;

class EntityRepository implements EntityRepositoryInterface
{
    public function __construct(
        private readonly EntityResource $resource,
        private readonly EntityInterfaceFactory $entityFactory,
        private readonly CollectionFactory $collectionFactory,
        private readonly SearchResultsInterfaceFactory $searchResultsFactory,
        private readonly CollectionProcessorInterface $collectionProcessor,
    ) {}

    public function getById(int $id): EntityInterface
    {
        $entity = $this->entityFactory->create();
        $this->resource->load($entity, $id);
        if (!$entity->getEntityId()) {
            throw new NoSuchEntityException(__('Entity with id "%1" does not exist.', $id));
        }
        return $entity;
    }

    public function save(EntityInterface $entity): EntityInterface
    {
        try {
            $this->resource->save($entity);
        } catch (\Exception $e) {
            throw new CouldNotSaveException(__($e->getMessage()));
        }
        return $entity;
    }

    public function delete(EntityInterface $entity): bool
    {
        try {
            $this->resource->delete($entity);
        } catch (\Exception $e) {
            throw new CouldNotDeleteException(__($e->getMessage()));
        }
        return true;
    }

    public function getList(SearchCriteriaInterface $criteria): \Magento\Framework\Api\SearchResultsInterface
    {
        $collection = $this->collectionFactory->create();
        $this->collectionProcessor->process($criteria, $collection);
        $searchResults = $this->searchResultsFactory->create();
        $searchResults->setSearchCriteria($criteria);
        $searchResults->setItems($collection->getItems());
        $searchResults->setTotalCount($collection->getSize());
        return $searchResults;
    }
}
```

## di.xml patterns

```xml
<?xml version="1.0"?>
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:noNamespaceSchemaLocation="urn:magento:framework:ObjectManager/etc/config.xsd">

    <!-- Preference (concrete implementation of interface) -->
    <preference for="Vendor\Module\Api\EntityRepositoryInterface"
                type="Vendor\Module\Model\EntityRepository"/>

    <!-- Plugin -->
    <type name="Magento\Catalog\Model\Product">
        <plugin name="vendor_module_product_plugin"
                type="Vendor\Module\Plugin\ProductPlugin"
                sortOrder="10"/>
    </type>

    <!-- Virtual Type (configuration variant) -->
    <virtualType name="Vendor\Module\Model\Import\Validator"
                 type="Magento\ImportExport\Model\Import\ErrorProcessing\ProcessingErrorAggregator">
        <arguments>
            <argument name="validationStrategy" xsi:type="string">validation-stop-on-errors</argument>
        </arguments>
    </virtualType>

    <!-- Proxy for heavy deps -->
    <type name="Vendor\Module\Model\MyService">
        <arguments>
            <argument name="heavyDep" xsi:type="object">Vendor\Module\Model\HeavyDep\Proxy</argument>
        </arguments>
    </type>
</config>
```

## Declarative Schema (etc/db_schema.xml)

```xml
<?xml version="1.0"?>
<schema xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:noNamespaceSchemaLocation="urn:magento:framework:Setup/Declaration/Schema/etc/schema.xsd">
    <table name="vendor_module_entity" resource="default" engine="innodb"
           comment="Vendor Module Entity">
        <column xsi:type="int" name="entity_id" padding="10" unsigned="true"
                nullable="false" identity="true" comment="Entity ID"/>
        <column xsi:type="varchar" name="name" nullable="false" length="255" comment="Name"/>
        <column xsi:type="smallint" name="status" unsigned="true" nullable="false"
                default="1" comment="Status"/>
        <column xsi:type="timestamp" name="created_at" on_update="false"
                nullable="false" default="CURRENT_TIMESTAMP" comment="Created At"/>
        <column xsi:type="timestamp" name="updated_at" on_update="true"
                nullable="false" default="CURRENT_TIMESTAMP" comment="Updated At"/>
        <constraint xsi:type="primary" referenceId="PRIMARY">
            <column name="entity_id"/>
        </constraint>
        <index referenceId="VENDOR_MODULE_ENTITY_STATUS" indexType="btree">
            <column name="status"/>
        </index>
    </table>
</schema>
```

## ACL (etc/acl.xml)

```xml
<?xml version="1.0"?>
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:noNamespaceSchemaLocation="urn:magento:framework:Acl/etc/acl.xsd">
    <acl>
        <resources>
            <resource id="Magento_Backend::admin">
                <resource id="Vendor_Module::module" title="Vendor Module" sortOrder="100">
                    <resource id="Vendor_Module::entity" title="Manage Entities" sortOrder="10"/>
                    <resource id="Vendor_Module::config" title="Configuration" sortOrder="20"/>
                </resource>
            </resource>
        </resources>
    </acl>
</config>
```
