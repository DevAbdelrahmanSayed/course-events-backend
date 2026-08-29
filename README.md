# course-events-backend

> Laravel API scaffold for a courses-and-events platform: admin authentication, and country/city management with SEO metadata.

An early-stage Laravel 12 backend. The foundations are in place — a JWT admin auth flow,
a service layer, form-request validation, API resources, attribute-based routing, and a
consistent JSON envelope — and one domain (countries) is implemented end to end as the
pattern for the rest.

**Status: unfinished.** The scaffolding works; the actual courses-and-events domain does
not exist yet. See [Current state](#current-state) before you clone it — this is public
because the structure is worth reading, not because it is a finished product.

---

## Current state

Being specific, because "early stage" can mean anything:

**Built and working:**
- `Admin` authentication over **JWT** (`tymon/jwt-auth`) on a dedicated `admin` guard —
  login, token refresh, and logout, behind an `AdminAuthService`
- `Country` — full CRUD via `CountryController` + `CountryService`, with
  `CreateCountryRequest` / `UpdateCountryRequest` and a `CountryResource`
- `ApiResponse` helper giving every endpoint the same JSON envelope, including errors
- `PaginatedResource` for list responses
- `HasCustomSlug` (on `spatie/laravel-sluggable`) and `SeoRequestTrait`
- Soft-delete archiving through `spatie/laravel-deleted-models`
- Migrations for `admins`, `countries`, `cities`, `seos`, and `deleted_models`

**Modelled but not implemented:** `City` and `Seo` have models and migrations but no
controllers or services yet. `User` is Laravel's default model, untouched.

**Not started:** courses and events — the domains the project is named after. No model,
migration, or controller for either exists yet.

So: the plumbing and one reference domain are done, and the actual product is not.

## Architecture

The layering is the reason to read this repository — it is a deliberate structure rather
than controllers full of Eloquent calls.

```
  Request
     │
     ▼
  FormRequest        CreateCountryRequest, UpdateCountryRequest, LoginRequest
     │                all extending BaseFormRequest
     ▼
  Controller         Api/Admin/V1/CountryController — thin, no business logic
     │
     ▼
  Service            CountryService, AdminAuthService — the actual work
     │
     ▼
  Model + Traits     Country, City, Seo · HasCustomSlug, SeoRequestTrait
     │
     ▼
  Resource           CountryResource, PaginatedResource
     │
     ▼
  ApiResponse        one JSON envelope for every endpoint, success or failure
```

Exceptions are caught globally in `bootstrap/app.php` and rendered through the same
`ApiResponse` helper, so a thrown error comes back in the same shape as a successful
response instead of Laravel's HTML error page.

Controllers are namespaced `Api/Admin/V1` from the start — admin and public surfaces
separated, and versioned — which costs nothing early and is painful to retrofit later.

---

## Getting started

### Requirements

PHP 8.2+ · Composer · MySQL or PostgreSQL

Built on Laravel 12, with `tymon/jwt-auth` for admin tokens and three Spatie packages
doing real work: `laravel-route-attributes` (routing), `laravel-sluggable` (slugs), and
`laravel-deleted-models` (soft-delete archive).

### Install

```bash
git clone https://github.com/DevAbdelrahmanSayed/course-events-backend.git
cd course-events-backend

composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
```

### Run

```bash
php artisan serve
```

---

## Routing

There is no `routes/api.php`, and that is deliberate rather than missing. Routes are
declared as PHP attributes on the controllers and registered by
`spatie/laravel-route-attributes`, configured in `config/route-attributes.php`:

```php
app_path('Http/Controllers/Api/Admin/V1') => [
    'prefix'     => 'api/v1/admin/',
    'middleware' => ['api', 'auth:admin'],
    'patterns'   => ['*Controller.php'],
],
```

Every controller in that directory is scanned, gets the `api/v1/admin/` prefix, and is
guarded by `auth:admin` unless a route opts out. So the declaration lives next to the
handler:

```php
#[Post('login', withoutMiddleware: ['auth:admin'])]
public function login(LoginRequest $request): JsonResponse

#[Resource(resource: 'country', apiResource: true, shallow: true,
           names: 'admin.country', except: ['show'])]
class CountryController extends Controller
```

Which yields:

| Method | Path | Auth |
| --- | --- | --- |
| `POST` | `/api/v1/admin/login` | public |
| `POST` | `/api/v1/admin/refresh` | JWT |
| `POST` | `/api/v1/admin/logout` | JWT |
| `GET` | `/api/v1/admin/country` | JWT |
| `POST` | `/api/v1/admin/country` | JWT |
| `PUT` / `PATCH` | `/api/v1/admin/country/{country}` | JWT |
| `DELETE` | `/api/v1/admin/country/{country}` | JWT |

`show` is deliberately excluded from the resource. Confirm the live list with:

```bash
php artisan route:list --path=api
```

**The trade-off:** routes are impossible to desynchronise from their handlers, and adding
a controller to that directory publishes it automatically — which is convenient right up
until it publishes something you didn't mean to. There is no single file to read to see
the whole API surface; `route:list` is the only complete view.

---

## What's next

In the order that makes sense:

1. Finish `City` and `Seo` following the `Country` pattern — they already have models
   and migrations, so they need a service, a controller, requests, and a resource.
2. Add the actual domain: courses and events.
3. Add tests. Pest is already installed as a dev dependency and there is not a single
   test written; `CountryService` is the easy place to start, since it has no HTTP
   surface to stand up.

---

## License

No license file. All rights reserved.
