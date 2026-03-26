# Extended Review Checklist with Violation Examples

## Critical Violations (must fix)

### 1. ObjectManager direct use
```php
// BAD — critical security/architecture violation
$product = \Magento\Framework\App\ObjectManager::getInstance()
    ->get(\Magento\Catalog\Model\Product::class);

// GOOD
public function __construct(private readonly ProductRepositoryInterface $productRepository) {}
```

### 2. Missing output escaping in templates
```php
// BAD — XSS vulnerability
echo $product->getName();
echo $_GET['q'];

// GOOD
echo $block->escapeHtml($product->getName());
echo $block->escapeHtml($this->getRequest()->getParam('q'));
```

### 3. Deprecated setup scripts
```php
// BAD — never create these
class InstallData implements InstallDataInterface { ... }
class UpgradeSchema implements UpgradeSchemaInterface { ... }

// GOOD
class MyPatch implements DataPatchInterface { ... }
```

### 4. Missing ACL in admin controller
```php
// BAD — anyone with admin access can execute
class Index extends Action
{
    public function execute() { ... }
}

// GOOD
class Index extends Action
{
    public const ADMIN_RESOURCE = 'Vendor_Module::entity';
    public function execute() { ... }
}
```

### 5. Raw SQL with user input
```php
// BAD — SQL injection risk
$connection->query("SELECT * FROM table WHERE id = " . $id);

// GOOD
$connection->select()->from('table')->where('id = ?', (int) $id);
```

---

## Warnings (should fix)

### 6. Missing strict_types
```php
// BAD
<?php
namespace Vendor\Module\Model;

// GOOD
<?php
declare(strict_types=1);
namespace Vendor\Module\Model;
```

### 7. Missing type hints
```php
// BAD
public function process($id, $data)
{
    return $this->repo->getById($id);
}

// GOOD
public function process(int $id, array $data): EntityInterface
{
    return $this->repo->getById($id);
}
```

### 8. Around plugin calling proceed always
```php
// BAD — $proceed never called when condition fails
public function aroundExecute(Subject $subject, callable $proceed): Result
{
    if ($this->shouldSkip()) {
        return $this->resultFactory->create(ResultFactory::TYPE_REDIRECT); // forgot $proceed
    }
    return $proceed();
}

// GOOD — explicit intent documented
public function aroundExecute(Subject $subject, callable $proceed): Result
{
    if ($this->shouldBlock()) {
        // Intentionally not calling $proceed — short circuit with redirect
        return $this->resultFactory->create(ResultFactory::TYPE_REDIRECT);
    }
    return $proceed();
}
```

### 9. Concrete class injected instead of interface
```php
// BAD
public function __construct(private readonly ProductRepository $productRepository) {}

// GOOD
public function __construct(private readonly ProductRepositoryInterface $productRepository) {}
```

### 10. Collection loaded inside loop
```php
// BAD — N+1 queries
foreach ($orderIds as $orderId) {
    $itemCollection = $this->itemCollectionFactory->create()
        ->addFieldToFilter('order_id', $orderId)
        ->load(); // query per iteration!
}

// GOOD — load all at once
$itemCollection = $this->itemCollectionFactory->create()
    ->addFieldToFilter('order_id', ['in' => $orderIds])
    ->load();
```

---

## Suggestions (nice to fix)

### 11. Switch → match
```php
// SUGGESTION
switch ($type) {
    case 'a': return 'Alpha';
    case 'b': return 'Beta';
    default: return 'Unknown';
}

// BETTER
return match ($type) {
    'a' => 'Alpha',
    'b' => 'Beta',
    default => 'Unknown',
};
```

### 12. Constructor promotion
```php
// SUGGESTION
private LoggerInterface $logger;
private RepositoryInterface $repo;

public function __construct(LoggerInterface $logger, RepositoryInterface $repo)
{
    $this->logger = $logger;
    $this->repo   = $repo;
}

// BETTER
public function __construct(
    private readonly LoggerInterface $logger,
    private readonly RepositoryInterface $repo,
) {}
```

### 13. Cacheable block missing IdentityInterface
```php
// SUGGESTION — block is not invalidated when data changes
class ProductList extends Template {}

// BETTER
class ProductList extends Template implements IdentityInterface
{
    public function getIdentities(): array
    {
        return [\Magento\Catalog\Model\Product::CACHE_TAG];
    }
}
```

### 14. Enum instead of class constants string set
```php
// SUGGESTION
class Status
{
    public const ENABLED = 'enabled';
    public const DISABLED = 'disabled';
    public const PENDING = 'pending';
}

// BETTER (PHP 8.1+)
enum Status: string
{
    case Enabled  = 'enabled';
    case Disabled = 'disabled';
    case Pending  = 'pending';
}
```

---

## Severity Matrix

| Issue | Severity |
|-------|---------|
| XSS / SQL injection | Critical |
| Missing ACL | Critical |
| ObjectManager use | Critical |
| Deprecated setup scripts | Critical |
| `around` plugin not calling `$proceed` | Warning |
| Missing type hints | Warning |
| Concrete class injection | Warning |
| N+1 query in loop | Warning |
| Missing `strict_types` | Warning |
| Block missing IdentityInterface | Warning |
| Switch instead of match | Suggestion |
| No constructor promotion | Suggestion |
| Missing Proxy for heavy dep | Suggestion |
