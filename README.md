<p align="center">
  <a href="https://larazeus.com/replies">
    <img src="https://larazeus.com/images/lara-zeus-replies.webp?v=1" alt="Lara Zeus Replies" />
  </a>
</p>

<h3 align="center">Add nested comments and replies to any model in your FilamentPHP application.</h3>

<p align="center">
  <a href="https://demo.larazeus.com">Live Demo</a>
  ·
  <a href="https://larazeus.com/docs/replies">Documentation</a>
  ·
  <a href="https://discord.com/channels/883083792112300104/1345513165122834472">Discord</a>
  ·
  <a href="https://github.com/lara-zeus/replies/issues">Report Issue</a>
</p>

<p align="center">

[![Latest Version on Packagist](https://img.shields.io/packagist/v/lara-zeus/replies.svg?style=flat-square)](https://packagist.org/packages/lara-zeus/replies)
[![Tests](https://img.shields.io/github/actions/workflow/status/lara-zeus/replies/run-tests.yml?label=tests&style=flat-square&branch=3.x)](https://github.com/lara-zeus/replies/actions?query=workflow%3Arun-tests+branch%3A3.x)
[![Code Style](https://img.shields.io/github/actions/workflow/status/lara-zeus/replies/fix-php-code-style-issues.yml?label=code-style&style=flat-square&branch=3.x)](https://github.com/lara-zeus/replies/actions?query=workflow%3Afix-php-code-style-issues+branch%3A3.x)
[![Total Downloads](https://img.shields.io/packagist/dt/lara-zeus/replies.svg?style=flat-square)](https://packagist.org/packages/lara-zeus/replies)
[![Total Stars](https://img.shields.io/github/stars/lara-zeus/replies?style=flat-square)](https://github.com/lara-zeus/replies)
[![Plumb score](https://plumbphp.dev/badges/lara-zeus/replies/composite.svg)](https://plumbphp.dev/lara-zeus/replies)

</p>

<p align="center">
  <em>If you find Replies useful, please consider giving it a star ⭐</em>
</p>

---

## Table of Contents

- [Overview](#overview)
- [Support Filament](#support-filament)
- [Features](#features)
- [Compatibility & Requirements](#compatibility--requirements)
- [Quick Start](#quick-start)
- [Testing & Quality Checks](#testing--quality-checks)
- [Support & Community](#support--community)
- [Contributing & Security](#contributing--security)
- [Credits & License](#credits--license)

---

## Overview

**Lara Zeus Replies** is built on the [TALL stack](https://tallstack.dev/) and [Filament](https://filamentphp.com). It lets you attach comments and nested replies to any Eloquent model, complete with approval workflows and an included Livewire component.

---

## Support Filament

<a href="https://github.com/sponsors/danharrin">
  <img alt="Sponsor Filament" src="https://larazeus.com/images/filament-sponsor-banner.webp" />
</a>

---

## Features

- **Polymorphic Comments** — Associate comments and replies with any Eloquent model in your application.
- **Nested & Approved Replies** — Supports threaded, nested replies with optional approval moderation.
- **Included Livewire Component** — Drop-in Livewire component ready to render and manage replies.
- **Multi-Tenancy Ready** — Publishable migrations make it easy to add tenant columns when needed.

---

## Compatibility & Requirements

| Replies Version | Filament Version |
| :--- | :--- |
| `v3.x` | `v5.x` |
| `v2.x` | `v3.x` |
| `v1.x` | `v2.x` |

- **PHP**: `^8.1`

---

## Quick Start

> [!TIP]
> Want a pre-configured starter project? Check out the [Zeus Starter Kit](https://github.com/lara-zeus/zeus).

### 1. Install via Composer

```bash
composer require lara-zeus/replies
php artisan replies:install
```

### 2. Register the Plugin in Your Filament Panel

Add `RepliesPlugin::make()` to your panel provider (e.g. `AdminPanelProvider`):

```php
use LaraZeus\Replies\RepliesPlugin;

->plugins([
    RepliesPlugin::make(),
])
```

For configuration, publishing migrations, and usage options, see the **[Full Documentation](https://larazeus.com/docs/replies)**.

---

## Testing & Quality Checks

To run the test suite, static analysis, and code-style checks locally:

```bash
# Run Pest test suite and PHPStan
composer test

# Run Pest test suite only
composer test:pest

# Run PHPStan / Larastan static analysis
composer test:phpstan

# Check & format code style with Laravel Pint
composer pint
```

---

## Support & Community

- **Documentation**: [larazeus.com/docs/replies](https://larazeus.com/docs/replies)
- **Live Demo**: [demo.larazeus.com](https://demo.larazeus.com)
- **Discord**: [Join our Discord channel](https://discord.com/channels/883083792112300104/1345513165122834472)
- **GitHub Issues**: [Open an issue](https://github.com/lara-zeus/replies/issues)
- **Contact**: [larazeus.com/contact-us](https://larazeus.com/contact-us)

---

## Contributing & Security

- **Changelog**: See [CHANGELOG.md](CHANGELOG.md) for recent releases and changes.
- **Contributing**: See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on submitting pull requests.
- **Security**: If you discover a security vulnerability, please email `info@larazeus.com` instead of using the public issue tracker.

---

## Credits & License

- [Lara Zeus](https://github.com/atmonshi)
- [All Contributors](../../contributors)

Licensed under the **MIT License**. See [LICENSE.md](LICENSE.md) for details.
