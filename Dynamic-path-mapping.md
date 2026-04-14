Dynamic path mapping is how we move from a placeholder on disk to the real values from the request URI.

This repository uses `@` in filenames and directory names to mark dynamic path parts.

## Named placeholders

A named placeholder uses a single `@` prefix:

```text
page/shop/@category/@itemName.html
```

If the request URI is:

```text
/shop/phones/nexus-5
```

we can read the values through `DynamicPath`:

```php
use GT\Routing\Path\DynamicPath;

$dynamicPath = new DynamicPath("/shop/phones/nexus-5", $viewAssembly, $logicAssembly);

echo $dynamicPath->get("category"); // phones
echo $dynamicPath->get("itemName"); // nexus-5
```

## The deepest dynamic value

If we call `get()` with no argument, the deepest matching dynamic part is returned.

```php
echo $dynamicPath->get();
```

For `/shop/phones/nexus-5`, that returns `nexus-5`.

## Deeper paths with `@@`

Sometimes the route needs to match the start of a path and then leave the rest untouched. That is what the double-`@` form is for:

```text
page/shop/@category/@@itemName.php
```

For a URI such as:

```text
/shop/phones/nexus-5/128gb/refurbished
```

we get:

- `get("category")` => `phones`
- `get("itemName")` => `nexus-5`
- `getExtra()` => `128gb/refurbished`

`getExtra()` returns an `Extra` object, which can also expose individual path segments:

```php
$extra = $dynamicPath->getExtra();
echo $extra;             // 128gb/refurbished
echo $extra->getIndex(0); // 128gb
```

## Building a URL from a matched assembly

`DynamicPath::getUrl()` works in the other direction. It inspects the view assembly and returns the matched route pattern relative to a base path:

```php
echo $dynamicPath->getUrl("page/");
// /shop/@category/@itemName
```

This is useful when we want the route shape rather than the literal request URL.

`DynamicPath` reads the file paths that were actually added to the assemblies. That means it does not invent placeholder values itself; it only reflects the route that was already matched by the path-matching stage.

---

In many projects, it's useful to store redirected paths in the project - read [[redirects]] next.
