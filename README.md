# **[php-vcard](https://github.com/RumenDamyanov/php-vcard) package**

[![CI](https://github.com/RumenDamyanov/php-vcard/actions/workflows/ci.yml/badge.svg)](https://github.com/RumenDamyanov/php-vcard/actions/workflows/ci.yml)
[![Analyze](https://github.com/RumenDamyanov/php-vcard/actions/workflows/analyze.yml/badge.svg)](https://github.com/RumenDamyanov/php-vcard/actions/workflows/analyze.yml)
[![Style](https://github.com/RumenDamyanov/php-vcard/actions/workflows/style.yml/badge.svg)](https://github.com/RumenDamyanov/php-vcard/actions/workflows/style.yml)
[![CodeQL](https://github.com/RumenDamyanov/php-vcard/actions/workflows/github-code-scanning/codeql/badge.svg)](https://github.com/RumenDamyanov/php-vcard/actions/workflows/github-code-scanning/codeql)
[![Dependabot](https://github.com/RumenDamyanov/php-vcard/actions/workflows/dependabot/dependabot-updates/badge.svg)](https://github.com/RumenDamyanov/php-vcard/actions/workflows/dependabot/dependabot-updates)
[![codecov](https://codecov.io/gh/RumenDamyanov/php-vcard/branch/master/graph/badge.svg)](https://codecov.io/gh/RumenDamyanov/php-vcard)

A framework-agnostic PHP package to generate vCard files (compatible with iPhone, Android, Gmail, iCloud, etc.), with out-of-the-box support for Laravel and Symfony.

## 📦 Part of the vCard Family

- 🐘 **[php-vcard](https://github.com/RumenDamyanov/php-vcard)** - PHP 8.4+ implementation (this package)
- 🔷 **[go-vcard](https://github.com/RumenDamyanov/go-vcard)** - Go implementation
- 🦀 **[rust-vcard](https://github.com/RumenDamyanov/rust-vcard)** - Rust implementation

## 🔗 Recommended Projects

- 📅 **[php-calendar](https://github.com/RumenDamyanov/php-calendar)** - RFC 5545 calendar files for Laravel, Symfony, and plain PHP
- 🤖 **[php-chatbot](https://github.com/RumenDamyanov/php-chatbot)** - AI chat completions for PHP applications
- 📰 **[php-feed](https://github.com/RumenDamyanov/php-feed)** - RSS and Atom feeds
- 🌍 **[php-geolocation](https://github.com/RumenDamyanov/php-geolocation)** - Cloudflare visitor country, language, and client headers
- 🔍 **[php-seo](https://github.com/RumenDamyanov/php-seo)** - Meta tags, structured data, and SEO helpers
- 🗺️ **[php-sitemap](https://github.com/RumenDamyanov/php-sitemap)** - XML, HTML, text, and Google News sitemaps
- 🧮 **[php-assign](https://github.com/RumenDamyanov/php-assign)** - linear assignment for rectangular cost tables
- 🔤 **[php-langid](https://github.com/RumenDamyanov/php-langid)** - language detection for text and files

## Features

- Generate vCard files as static files or HTTP responses
- Compatible with major contact managers (iOS, Android, Gmail, iCloud, etc.)
- Simple, extensible API
- 100% test coverage with Pest
- MIT License

## Installation

Requires **PHP 8.4** or newer.

```bash
composer require rumenx/php-vcard
```

Text values are escaped for vCard 3.0. Commas, semicolons, backslashes, and newlines in a name, note, or other text field stay inside that field. URLs reject control characters instead of being rewritten.

## Usage

### Basic Usage

```php
use Rumenx\PhpVcard\VCard;

$vcard = new VCard();
$vcard->addName('Jon', 'Snow');
$vcard->addEmail('jon@example.com');
$vcard->addPhone('+1234567890');
$vcard->addAddress('123 Main St', 'City', 'State', '12345', 'Country');

// Save to file
$vcard->saveToFile('jon_snow.vcf');

// Or get as string
$content = $vcard->toString();
```

### Laravel Example

```php
use Rumenx\PhpVcard\VCard;

Route::get('/vcard', function () {
    $vcard = new VCard();
    $vcard->addName('Arya', 'Stark');
    $vcard->addEmail('arya@example.com');
    $vcard->addPhone('+1987654321');

    return response($vcard->toString(), 200, [
        'Content-Type' => 'text/vcard',
        'Content-Disposition' => 'attachment; filename="arya_stark.vcf"',
    ]);
});
```

### Symfony Example

```php
use Rumenx\PhpVcard\VCard;
use Symfony\Component\HttpFoundation\Response;

// ...
$vcard = new VCard();
$vcard->addName('Alice', 'Brown');
$vcard->addEmail('alice@example.com');
$vcard->addPhone('+1122334455');
$response = new Response(
    $vcard->toString(),
    200,
    [
        'Content-Type' => 'text/vcard',
        'Content-Disposition' => 'attachment; filename="alice_brown.vcf"',
    ]
);
```

## Framework Integration

This package follows a **simple, framework-agnostic approach** by design. Unlike packages that require special adapters, service providers, or complex integrations, php-vcard works out-of-the-box with any PHP framework or plain PHP project.

**Why no special adapters?**
- **Simplicity**: Just instantiate `new VCard()` - no magic, no hidden complexity
- **Universal compatibility**: Works with Laravel, Symfony, CodeIgniter, or any PHP framework
- **Easy debugging**: No framework-specific layers to troubleshoot
- **Minimal maintenance**: No need to maintain separate adapters for different frameworks
- **Standard PHP**: Uses only basic PHP features (strings, arrays, file operations)

This approach makes the package more reliable, easier to understand, and ensures it will continue working across different framework versions without requiring updates.

## Testing

```bash
# Run tests
composer test

# Run tests with coverage
composer coverage

# Generate an HTML coverage report
composer coverage-html

# Run static analysis
composer analyze

# Check code style
composer style

# Fix code style
composer fix

# Run tests, analysis, and style
composer quality
```

## Contributing

Please see [CONTRIBUTING.md](CONTRIBUTING.md) for details on how to contribute to this project.

## Security

For security vulnerabilities, please see our [Security Policy](SECURITY.md).

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for release history and changes.

## Support

If you find this package useful, please consider:
- ⭐ Starring the repository
- 💖 [Sponsoring the project](FUNDING.md)
- 🐛 Reporting issues
- 📖 Contributing to documentation

## License

This project is licensed under the [MIT License](LICENSE.md).
