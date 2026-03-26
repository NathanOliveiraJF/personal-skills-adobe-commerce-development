---
name: ac-review
description: Review Adobe Commerce (Magento 2+) code for best practices, security, performance, and PHP 8+ standards. Use when asked to review, audit, or check Magento module code quality.
argument-hint: [file-or-directory-path]
context: fork
agent: Explore
allowed-tools: Read, Grep, Glob
---

# Adobe Commerce Code Review: $ARGUMENTS

Review the specified files or directory for Adobe Commerce and PHP 8+ best practices.

## Target

If `$ARGUMENTS` is provided, review those files/directories.
If empty, review recently modified PHP/XML files in the current directory.

## Review Process

### 1. Discover files
Use Glob to find PHP and XML files in the target path. Prioritize:
- `Plugin/`, `Observer/`, `Model/`, `Controller/`, `Api/`, `Setup/`
- `etc/di.xml`, `etc/webapi.xml`, `etc/events.xml`

### 2. Read and analyze each file
For each file found, check the categories below.

---

## PHP 8+ Checklist

- [ ] `declare(strict_types=1)` present in every PHP file
- [ ] Constructor uses **property promotion** for injected dependencies
- [ ] Injected properties are `readonly`
- [ ] All parameters and return types are declared — no missing type hints
- [ ] `match` used instead of `switch` for value-returning expressions
- [ ] No deprecated `null` default without nullable type (`?Type`)
- [ ] Enums used where a fixed set of string/int values is present
- [ ] No unnecessary `mixed` types

---

## Dependency Injection Checklist

- [ ] No `ObjectManager::getInstance()` in any class (except Factory/Test classes)
- [ ] Constructor injects **interfaces**, not concrete classes
- [ ] Heavy/optional deps use `Proxy` pattern
- [ ] No circular dependency patterns
- [ ] All `di.xml` preferences/plugins registered correctly

---

## Architecture Checklist

- [ ] No `InstallSchema`, `UpgradeSchema`, `InstallData`, `UpgradeData` — use patches
- [ ] Repository pattern: `Api/` interfaces → `Model/` implementations → `Model/ResourceModel/`
- [ ] No direct `ResourceModel` usage outside the repository
- [ ] No raw SQL — uses `$connection->select()` / `$connection->insertMultiple()` etc.
- [ ] Plugins only on `public` methods — not `final`, `static`, or `protected`
- [ ] `around` plugins always call `$proceed()`
- [ ] Observer methods don't rethrow exceptions (would break the original flow)

---

## Security Checklist

- [ ] Template files use `$block->escapeHtml()`, `escapeUrl()`, `escapeJs()`, `escapeHtmlAttr()`
- [ ] No raw `echo $var` or `echo $_GET[...]` in templates
- [ ] Admin controllers check ACL: `const ADMIN_RESOURCE = 'Vendor_Module::action'`
- [ ] API endpoints have proper ACL resource (`anonymous`, `self`, or module resource)
- [ ] User inputs validated before use (type casting, filter_var, etc.)
- [ ] No plain-text sensitive data storage — use encrypted config (`\Magento\Framework\Encryption\EncryptorInterface`)
- [ ] No `eval()`, `exec()`, `shell_exec()`, `system()` with user data
- [ ] Mass-assignment using only whitelisted attributes

---

## Performance Checklist

- [ ] Cacheable blocks implement `IdentityInterface` with `getIdentities()`
- [ ] Collections use `addAttributeToFilter` / `addFieldToFilter` before loading
- [ ] No `getSize()` called after `load()` — resets query
- [ ] No `load()` inside loops
- [ ] Heavy deps in constructors use `Proxy`
- [ ] No full collection loads when only count or IDs needed
- [ ] Event observers don't do heavy sync work — queue instead

---

## XML Config Checklist

- [ ] `etc/di.xml` preferences use interface → concrete pattern
- [ ] Plugin `name` in `di.xml` is unique and descriptive
- [ ] `etc/webapi.xml` routes follow `/V1/vendor/resource` naming
- [ ] `etc/db_schema.xml` tables prefixed with `vendor_module_`
- [ ] No deprecated `<config version="...">` in XML files

---

## Output Format

For each issue found, report:

```
FILE: path/to/file.php (line N)
SEVERITY: critical | warning | suggestion
CATEGORY: Security | Performance | Architecture | PHP8 | Convention
ISSUE: Description of the problem
FIX: Concrete recommendation or corrected code snippet
```

After listing all issues, provide a **Summary** section:

```
## Summary
- Critical: N issues
- Warnings: N issues
- Suggestions: N issues

### Top priorities:
1. ...
2. ...
3. ...
```

If no issues found in a category, state "No issues found in [Category]."

## Reference

See [checklist.md](checklist.md) for the extended checklist with examples of each violation.
