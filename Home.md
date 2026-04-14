Routing is the part of an application that decides which code should handle an incoming HTTP request.

## What this library provides

- `BaseRouter`, which finds matching callback methods on your provided router class
- Route attributes such as `#[Get]`, `#[Post]` and `#[Any]`
- Content negotiation using the request's `Accept` header
- `Assembly` objects for ordered logic and view file lists
- Path-matching helpers for static files, magic files and dynamic paths
- `DynamicPath`, which exposes placeholder values from matched routes
- `Redirects`, which reads redirect rules from a CSV file
- `LogicStreamWrapper`, which makes path-mapped plain PHP files safe to load together

## Where this library fits in

For WebEngine projects, most of the wiring is already done. WebEngine creates the request, router, path matcher, dispatcher and response pipeline, then uses this repository as its routing layer.

When using this package directly, we can still build our own router class, pass in a PSR-7 request and decide what to do with the resulting assemblies.

## A minimal example

```php
use GT\Routing\BaseRouter;
use GT\Routing\Method\Get;
use GT\Routing\Method\Post;
use GT\Http\Request;
use GT\Http\Uri;

class AppRouter extends BaseRouter {
	#[Get(path: "/")]
	public function home():void {
		$this->addToViewAssembly("page/index.html");
	}

	#[Post(path: "/contact", accept: "text/html")]
	public function submitContactForm():void {
		$this->addToLogicAssembly("page/contact.php");
		$this->addToViewAssembly("page/contact.html");
	}
}

$router = new AppRouter();
$request = new Request("GET", new Uri("/"));
$router->route($request);

foreach($router->getViewAssembly() as $path) {
	echo $path, PHP_EOL;
}
```

The router callback decides what belongs to the request. Another part of the application can then load the files in the order we assembled.

---

Start with the [[quick start guide]] to build a minimal router, then continue with [[understanding routing]] to see how the pieces fit together.
