---
name: ac-plugin
description: Create a Magento 2 plugin (interceptor) for a class method. Use when asked to intercept, modify, or extend the behavior of an existing Magento class method using before/after/around plugins.
argument-hint: [TargetClass::method] [plugin-type] [Vendor/Module]
---

# Create Adobe Commerce Plugin: $ARGUMENTS

Create a Magento 2 plugin (interceptor) following best practices.

## Steps

### 1. Parse arguments from `$ARGUMENTS`
- **Target**: e.g. `Magento\Catalog\Model\Product::getName`
- **Type**: `before`, `after`, or `around` (default: `after`)
- **Module**: `Vendor\Module` where the plugin lives

If target or module is missing, ask before proceeding.

### 2. Choose the correct plugin type

| Type | When to use | Return |
|------|------------|--------|
| `before` | Modify input arguments before method executes | `array` of new args (or `null` to keep original) |
| `after` | Modify/inspect the method's return value | Modified `$result` |
| `around` | Need full control: skip, retry, or wrap execution | Result of `$proceed(...$args)` |

**Prefer `after` or `before`** — `around` carries the full call overhead of every request even when doing nothing.

### 3. Generate the Plugin class

**Plugin class path**: `{ModulePath}/Plugin/{TargetShortName}Plugin.php`

#### Before Plugin
```php
<?php
declare(strict_types=1);

namespace Vendor\Module\Plugin;

use Magento\Catalog\Model\Product;

class ProductPlugin
{
    /**
     * Modify arguments passed to Product::setName
     *
     * @param Product $subject
     * @param string  $name
     * @return array{0: string}
     */
    public function beforeSetName(Product $subject, string $name): array
    {
        // Modify $name before it reaches the original method
        return [trim($name)];
    }
}
```

#### After Plugin
```php
<?php
declare(strict_types=1);

namespace Vendor\Module\Plugin;

use Magento\Catalog\Model\Product;

class ProductPlugin
{
    /**
     * Modify return value of Product::getName
     *
     * @param Product $subject  The intercepted object
     * @param string  $result   The original method's return value
     * @return string
     */
    public function afterGetName(Product $subject, string $result): string
    {
        // Modify or decorate $result
        return strtoupper($result);
    }
}
```

#### Around Plugin (use sparingly)
```php
<?php
declare(strict_types=1);

namespace Vendor\Module\Plugin;

use Magento\Catalog\Model\Product;

class ProductPlugin
{
    /**
     * Wrap Product::save — use ONLY when you need to control execution flow.
     *
     * @param Product  $subject
     * @param callable $proceed  Call this to invoke the original (and subsequent plugins)
     * @return Product
     */
    public function aroundSave(Product $subject, callable $proceed): Product
    {
        // Code before original method
        $result = $proceed(); // always call $proceed unless intentionally skipping
        // Code after original method
        return $result;
    }
}
```

### 4. Register in etc/di.xml

```xml
<type name="Magento\Catalog\Model\Product">
    <plugin name="vendor_module_product_plugin"
            type="Vendor\Module\Plugin\ProductPlugin"
            sortOrder="10"
            disabled="false"/>
</type>
```

**`sortOrder`**: lower numbers run first for `before`, last for `after`. Set 10–100 to allow room for others.

### 5. Validation checklist

Before finishing, verify:
- [ ] Plugin only on **public** methods (never `protected`, `final`, or `static`)
- [ ] Plugin class has **no constructor state** that differs between calls (plugins are singletons)
- [ ] `around` plugin **always calls `$proceed`** unless intentionally short-circuiting
- [ ] Plugin does not create circular dependencies (plugin on a class that it also injects)
- [ ] `before` method returns `array` (list of args) or `null`
- [ ] `after` method signature matches: `(SubjectType $subject, ReturnType $result, ...originalArgs): ReturnType`
- [ ] Method is NOT in a `final` class

### 6. Reference

For more examples and advanced patterns see [examples.md](examples.md).
