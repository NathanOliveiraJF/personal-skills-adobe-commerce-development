---
name: ac-conventions
description: Adobe Commerce (Magento 2+) and PHP 8+ conventions. Automatically apply when writing or reviewing any Magento module, plugin, observer, controller, model, repository, API, or PHP file in this project.
user-invocable: false
---

# Adobe Commerce — Conventions & Best Practices

Always apply these rules when writing or reviewing Adobe Commerce (Magento 2+) code.

## PHP 8+ Mandatory Rules

```php
<?php
declare(strict_types=1); // required in every file

namespace Vendor\Module\Model;

class MyService
{
    public function __construct(
        private readonly RepositoryInterface $repository,  // constructor promotion + readonly
        private readonly LoggerInterface $logger,
    ) {}

    public function resolve(string $type): string
    {
        return match ($type) {              // match > switch
            'a' => 'Alpha',
            'b' => 'Beta',
            default => throw new \InvalidArgumentException("Unknown: $type"),
        };
    }
}
```

**Always use:**
- `declare(strict_types=1)` in every PHP file
- Constructor property promotion with `readonly` for injected dependencies
- Full type hints: params, return types, properties — no `mixed` without reason
- `match` over `switch` when returning a value
- Named arguments for calls with 3+ non-obvious params
- Enums (`enum Status: string`) for fixed value sets
- `?Type` for nullable — never omit the type hint

## Dependency Injection

- Constructor injection **only** — never `ObjectManager::getInstance()` in production code
- Type-hint **interfaces**, never concrete classes
- Use `Proxy` (`Model\Foo\Proxy`) for rarely-used or heavy dependencies
- Register everything in `etc/di.xml` (preferences, plugins, virtual types)

## Extensibility Priority (least invasive → most invasive)

1. **Event/Observer** — react to something that happened (no side effects)
2. **Plugin After** — alter method output
3. **Plugin Before** — alter method input
4. **Plugin Around** — only when you need flow control (use sparingly)
5. **Preference** — last resort; breaks other extensions' ability to extend

## Repository Pattern

```php
// Interface (Api/EntityRepositoryInterface.php)
interface EntityRepositoryInterface
{
    public function getById(int $id): EntityInterface;
    public function save(EntityInterface $entity): EntityInterface;
    public function delete(EntityInterface $entity): bool;
    public function getList(SearchCriteriaInterface $criteria): SearchResultsInterface;
}
```
- `Api/` → service contracts (interfaces only, `@api` annotated)
- `Api/Data/` → data object interfaces
- `Model/` → concrete implementations
- `Model/ResourceModel/` → DB layer
- Never expose ResourceModel outside the module

## Database

- DDL changes → `etc/db_schema.xml` (declarative schema) + `etc/db_schema_whitelist.json`
- DML/seed data → `Setup/Patch/Data/MyPatch.php` implementing `DataPatchInterface`
- **Never** use `InstallSchema`, `UpgradeSchema`, `InstallData`, `UpgradeData`

## Output & Security

```php
// In templates (.phtml)
echo $block->escapeHtml($value);
echo $block->escapeUrl($url);
echo $block->escapeJs($js);
echo $block->escapeHtmlAttr($attr);
```
- Escape **all** output — no raw `echo $var` in templates
- Validate/sanitize all user input at controller level
- Use ACL resources for every admin controller and API endpoint
- Use `\Magento\Framework\Math\Random` for secure tokens

## Naming Conventions

| Item | Pattern | Example |
|------|---------|---------|
| Module | `Vendor_Module` | `Acme_Catalog` |
| Interface | `*Interface` | `ProductRepositoryInterface` |
| Table | `vendor_module_entity` | `acme_catalog_product` |
| Event | `module_entity_action` | `catalog_product_save_after` |
| Layout handle | `module_controller_action` | `catalog_product_view` |
| Route | `vendor_module` | `acme_catalog` |

## Performance

- Implement `IdentityInterface` on cacheable blocks
- Use `Proxy` in constructors for optional/heavy deps
- Use `SearchCriteria` with filters — never load full collections to count
- Cache expensive results via `\Magento\Framework\App\CacheInterface`
- Avoid `afterLoad()` in collections for individual item processing

## Supporting Reference

For detailed templates and patterns see [reference.md](reference.md).
