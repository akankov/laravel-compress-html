[![CI](https://github.com/akankov/laravel-compress-html/actions/workflows/ci.yml/badge.svg)](https://github.com/akankov/laravel-compress-html/actions/workflows/ci.yml)
[![Latest Stable Version](http://poser.pugx.org/akankov/laravel-compress-html/v)](https://packagist.org/packages/akankov/laravel-compress-html)
[![Monthly Downloads](http://poser.pugx.org/akankov/laravel-compress-html/d/monthly)](https://packagist.org/packages/akankov/laravel-compress-html)
[![Dependents](http://poser.pugx.org/akankov/laravel-compress-html/dependents)](https://packagist.org/packages/akankov/laravel-compress-html)
[![License](http://poser.pugx.org/akankov/laravel-compress-html/license)](https://packagist.org/packages/akankov/laravel-compress-html)

# laravel-compress-html

Laravel integration for [`akankov/html-min`](https://packagist.org/packages/akankov/html-min) — adds a Blade `@htmlmin` block directive, an opt-in HTML response middleware, and a publishable config-driven service provider.

## Requirements

- PHP `8.3.* || 8.4.* || 8.5.*`
- Laravel `^12.74` or `^13.44.1`
- `akankov/html-min` `^2.9`

## Install

```sh
composer require akankov/laravel-compress-html
```

The service provider is registered automatically via Laravel's package auto-discovery (`extra.laravel.providers` in `composer.json`); no manual `config/app.php` edit is needed.

Optionally publish the config file to tune the 29 minifier toggles:

```sh
php artisan vendor:publish --tag=htmlmin-config
```

This drops `config/htmlmin.php` into your application — every key defaults to the engine's default, so you only need to edit the ones you want to flip.

## Blade directive

```blade
@htmlmin
<div>
    <p>{{ $user->name }}</p>
</div>
@endhtmlmin
```

The block captures rendered output, then minifies it. Variables interpolated via `{{ $expr }}` are escaped by Blade *before* the buffer reaches the minifier, so it's safe to interpolate user data inside.

## Response middleware

Opt-in: the service provider does **not** push the middleware onto the global stack — register it explicitly where you want it.

Globally, in `bootstrap/app.php` (Laravel 12+):

```php
use Akankov\LaravelCompressHtml\Http\MinifyHtmlResponseMiddleware;
use Illuminate\Foundation\Configuration\Middleware;

return Application::configure(basePath: dirname(__DIR__))
    // …
    ->withMiddleware(function (Middleware $middleware): void {
        $middleware->append(MinifyHtmlResponseMiddleware::class);
    })
    // …
    ->create();
```

Or per-route / per-group:

```php
use Akankov\LaravelCompressHtml\Http\MinifyHtmlResponseMiddleware;

Route::middleware(MinifyHtmlResponseMiddleware::class)
    ->group(function (): void {
        // routes whose responses should be minified
    });
```

The middleware only touches `Illuminate\Http\Response` instances whose `Content-Type` first segment is `text/html`. JSON, streamed, and binary responses pass through unchanged.

What "pass through" covers, precisely:

- **Streamed responses** (`StreamedResponse`, `BinaryFileResponse`) are never
  buffered or minified — anything that is not a plain `Illuminate\Http\Response`
  is returned as-is.
- **Partial content** (`206` responses to range requests) is skipped by the
  same mechanism in practice — range responses are produced as binary-file or
  streamed responses; minifying a byte range of HTML would corrupt it.
- **ESI/SSI fragments** assembled by a proxy are minified per-fragment only if
  the proxy requests them as ordinary routes through this middleware — in
  that case each fragment is valid standalone HTML and minifies safely.

## Configuration

Every key in `config/htmlmin.php` is a snake_case mirror of a property on `Akankov\HtmlMin\Config\MinifierOptions`. The provider converts them with `Str::camel()` when constructing the options object, so:

```php
'remove_comments'    => true,    // → MinifierOptions::$removeComments
'sum_up_whitespace'  => true,    // → MinifierOptions::$sumUpWhitespace
'optimize_attributes' => true,   // → MinifierOptions::$optimizeAttributes
```

See the published config file for the full list of 29 keys with their defaults.

## Artisan command

`html-min:check` minifies a file **in memory** and reports the byte savings — a CI/dev smoke-check for "did this template change inflate the page?" without writing anything to disk:

```sh
php artisan html-min:check resources/views/rendered/home.html
# Reduced from 48.2 KB to 41.7 KB (-13.5%)
```

It exits `0` on success and `1` if the file cannot be read.

## Versioning

This package follows [Semantic Versioning](https://semver.org/). From **1.0.0** onward the public surface — the `@htmlmin` directive, the `MinifyHtmlResponseMiddleware`, the `html-min:check` command, the published `config/htmlmin.php` keys, and the service-provider bindings — is stable; breaking changes are reserved for a new major version. The underlying engine is tracked via a caret constraint (`akankov/html-min: ^2.9`), so it picks up engine minor/patch releases automatically.

## Tests

```sh
composer install
vendor/bin/phpunit
make ci         # cs-check + phpstan + rector-check + test
make coverage   # line coverage + 100% floor (needs pcov or xdebug)
```

The suite holds **100% line coverage**, enforced in CI.

## License

MIT
