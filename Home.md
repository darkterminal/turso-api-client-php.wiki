# turso-api-client-php

> PHP SDK for the **Turso Platform API** — typed, resource-oriented, built against the pinned OpenAPI snapshot. Framework-independent: there is no Laravel dependency; it works in plain PHP and inside any framework.

[![CI](https://github.com/darkterminal/turso-api-client-php/actions/workflows/tests.yml/badge.svg)](https://github.com/darkterminal/turso-api-client-php/actions/workflows/tests.yml)
[![Version](https://img.shields.io/github/v/tag/darkterminal/turso-api-client-php?label=version&color=F05340)](https://github.com/darkterminal/turso-api-client-php/tags)

Latest release: **v2.1.0** (PHP 8.3+). v1.x was removed entirely in v2.0.0 — see the [CHANGELOG](https://github.com/darkterminal/turso-api-client-php/blob/main/CHANGELOG.md).

## Requirements

| Component | Version |
|---|---|
| PHP | 8.3+ |
| ext-curl | required |
| ext-json | required |
| PSR-18 HTTP client | optional — the SDK ships a `CurlTransport` default |

## Installation

```bash
composer require darkterminal/turso-api-client-php
```

## Quick start

```php
use Darkterminal\TursoPlatformAPI\Client\Client;

$client = Client::builder()
    ->withToken(getenv('TURSO_API_TOKEN'))
    ->withOrganization('acme')            // slug, for organization-scoped resources
    ->build();

$databases = $client->databases()->list();
$me        = $client->user()->get();
```

### Builder reference

| Method | Purpose |
|---|---|
| `withToken(string)` | Bearer token sent as `Authorization: Bearer …` |
| `withOrganization(string)` | Organization **slug** (e.g. `'acme'`) |
| `withOrganizationId(string)` | Organization **UUID** — required only for v3 recovery operations |
| `withBaseUrl(string)` | Custom base URL (default `https://api.turso.tech`) |
| `withTimeout(int)` | cURL timeout in seconds (default `20`) |
| `withTransport(Psr\Http\Client\ClientInterface)` | Inject any PSR-18 client |

## Integration: upload a SQLite dump

```php
use Darkterminal\TursoPlatformAPI\Integrations\DatabaseUploader;

// Host and token come from a database created with seed.type='database_upload'.
$uploader = new DatabaseUploader($hostname, $databaseToken);
$body = $uploader->uploadDump('/path/to/dump.db');  // WAL, page_size=4096, auto_vacuum=0, UTF-8
```

Verified end-to-end against Turso Cloud (see the host-side proof harness in `docker/upload-proof/`).

## Pages

- [[API-Map]] — every implemented operation, method/path, SDK call, and the contract quirks observed live
- [[Architecture]] — namespace tree, client pipeline, quality gates, proof harnesses
- [[Troubleshooting]] — pre-flight dump checklist, scalar-string delete envelope, env-gated proofs, GitHub `workflow` scope, common error classes

## Source of truth

- Repo: https://github.com/darkterminal/turso-api-client-php
- Coverage: 53/53 pinned OpenAPI operations are implemented and covered by tests; the frozen snapshot lives in `openapi/snapshots/` and the manifest in `openapi/coverage-manifest.yaml`.
- CI runs pest + PHPStan (level 6) on PHP 8.3/8.4/8.5.

Maintainership notes: this wiki is generated from the repo docs (`docs/`); if something drifts, the repo docs win — report it via issues.
