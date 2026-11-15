<p align="center">
  <img src="https://raw.githubusercontent.com/yzPeedro/laravel-openidea/main/docs/media/banner.webp" alt="Laravel OpenIDEA" width="100%">
</p>

# Laravel OpenIDEA wiki

The complete documentation of Laravel OpenIDEA, the Laravel toolkit for [OpenIDEA](https://github.com/l0ng-ai/openidea). There is one page per feature: what it does, where it works, where its data comes from, the settings and permissions it needs, and its edge cases. Every screenshot was taken in OpenIDEA 0.1.40 on a Laravel 13 demo shop.

New here? Start with [Installation](Installation), then open the [hub](Hub) and type `route('` in a controller.

## Getting started

| Page | What it covers |
| --- | --- |
| [Installation](Installation) | Requirements, installing the package, linking a checkout for development, updating |
| [Permissions](Permissions) | Every permission the plugin asks for, what needs it and what works without it |
| [Settings](Settings) | All 19 settings, their defaults and the per-project override |
| [Commands and shortcuts](Commands) | Every `Laravel:` command, the right-click menu entries and how to bind keys |
| [Status bar](Status-Bar) | The Laravel version item and *Refresh Index* |
| [Privacy and security](Privacy-and-Security) | What runs, what is read and written, masking, what never leaves your machine |
| [How it works](How-It-Works) | The WebAssembly plugin, its indexes, time budgets and the PHP scripts it runs |
| [Troubleshooting and logs](Troubleshooting) | The IDE log, common problems and how to report a bug |
| [Development](Development) | Building from source, linking, tests and the end-to-end checks |

## Editor: completion and navigation

| Page | What it covers |
| --- | --- |
| [Route names](Route-Names) | `route()`, `to_route()`, `redirect()->route()`, `Route::has()`, `routeIs()`, Ziggy, Folio and cached routes |
| [Views](Views) | `view()`, `View::make()`, `@include`, `@extends`, `@component` and friends |
| [Config keys](Config-Keys) | `config()`, `Config::get()` and the values behind each key |
| [Environment variables](Environment-Variables) | `env()` and `.env` / `.env.example` keys and values |
| [Translations](Translations) | `__()`, `trans()`, `trans_choice()`, `@lang`, JSON files, locales and JavaScript |
| [Validation rules](Validation-Rules) | Rule names in strings and arrays, custom rules, `$request->input()` fields |
| [Middleware, gates and policies](Middleware-Gates-and-Policies) | `middleware()`, `can:`, `Gate::allows()`, `@can`, `authorize()` and where abilities are used |
| [Drivers and connections](Drivers-and-Connections) | Disks, cache stores, log channels, database connections, mailers, queues, guards, rate limiters |
| [Eloquent columns and relations](Eloquent-Columns-and-Relations) | Columns and relations in `where`, `with`, `has`, `orderBy`, `create`, `pluck` and closures |
| [Model members](Model-Members) | `$model->` columns with types, relations, the related model, `auth()->user()` |
| [Eloquent chains](Eloquent-Chains) | Collections, relation methods, query builders and scopes through whole chains |
| [Casts](Casts) | Cast values and arguments, enum and value-object members, Ctrl+click on cast columns |
| [Scopes](Scopes) | Local and `#[Scope]` scopes in completion, navigation and the gutter |
| [Factories](Factories) | Factory chains, states, `factory()` on models and Ctrl+click to factories |
| [Typed closures](Typed-Closures) | `fn` / `function` completed with the parameter typed and imported |
| [Static completion](Static-Completion) | `::` on facades, enums and static classes, `::class` in casts |
| [Types and inheritance](Types-and-Inheritance) | Classes after `extends`, `implements` and `use`, model inheritance |
| [PSR-4 namespaces](Namespaces) | `namespace` from `composer.json` autoload |
| [Snippets](Snippets) | About 200 PHP, Laravel and Blade snippets, relation snippets from migrations |
| [Helpers](Helpers) | `auth()`, path helpers, `app()`, `request()`, `old()`, `url()`, `logs()` |
| [Blade](Blade) | Highlighting, folding, structure, directives, components, sections, stacks, assets |
| [Packages](Packages) | Livewire, Inertia, Folio, Sanctum, Spatie Permission, Socialite, OpenAPI, Pivot attributes |
| [composer.json](Composer-Json) | Keys, packages, versions, autoload, scripts and plugins |
| [phpunit.xml](PHPUnit-Xml) | Elements, attributes from your PHPUnit, `<env>` names and values |
| [Pint, PHP CS Fixer and PHPStan configs](Tool-Configs) | `pint.json`, `.php-cs-fixer.php`, `phpstan.neon` (with NEON highlighting) |
| [Front-end files](Frontend-Files) | Vite entries, Ziggy route names and translation keys in JS, TS, Vue and Svelte |
| [Pest](Pest) | Datasets and groups |
| [Go to definition](Go-to-Definition) | Everything Ctrl+click opens |
| [Hover](Hover) | The route's URI and controller, the config value, the translation in each locale, and where each is defined |
| [Find Usages and Rename](Find-Usages) | Every definition and usage of a route name, config key or translation key, renamed together |
| [Related files](Gutter-Related-Files) | The Laravel icon that links a model to its migrations, factory, resources, policy, observers, events and more, a controller method to its routes and tests, and a view to what renders it |
| [Gutter usages](Gutter-Usages) | The Laravel icon that lists every place a class or scope is used |
| [Gutter markers](Gutter-Markers) | Route and view icons in the gutter |

## Inspections and quick fixes

| Page | What it reports |
| --- | --- |
| [Inspections overview](Inspections) | How inspections run, their settings and quick fixes |
| [Unknown views](Inspection-Unknown-Views) | Views that don't exist, with the closest view as fix |
| [Unknown route names](Inspection-Unknown-Routes) | Route names nobody defines |
| [Unknown validation rules](Inspection-Unknown-Rules) | Rules your Laravel version doesn't have |
| [Unknown columns](Inspection-Unknown-Columns) | Columns missing from the model's table |
| [Enum values](Inspection-Enum-Values) | `where()` values a backed enum doesn't have |
| [N+1 queries](Inspection-N-Plus-One) | Relations loaded once per item in a `foreach` |
| [`env()` outside config](Inspection-Env-Outside-Config) | `env()` calls that break with a config cache |
| [Keys `$fillable` leaves out](Inspection-Fillable) | `create()`, `firstOrCreate()`, `updateOrCreate()` and similar keys that won't be saved |
| [Duplicate array keys](Inspection-Duplicate-Keys) | Keys repeated in the same array |
| [`.env` keys](Inspection-Env-Keys) | Keys missing between `.env` and `.env.example` |
| [Unknown middleware and abilities](Inspection-Unknown-Middleware) | Middleware aliases and abilities nobody defines |
| [Unknown OpenAPI refs](Inspection-Unknown-OpenAPI-Refs) | swagger-php `$ref`s to missing components |
| [Security](Inspection-Security) | Every input field mass assigned, variables in raw SQL, request data printed unescaped |
| [Missing translations](Inspection-Missing-Translations) | Keys some locales have and others don't |
| [Upgrade](Inspection-Upgrade) | Code that breaks on the next major Laravel version |

## Refactorings and actions

| Page | What it does |
| --- | --- |
| [Rename route](Rename-Route) | Updates every usage after you change a route's name |
| [Rename translation](Rename-Translation) | Updates every usage and the other locales after you change a key |
| [Extract Form Request](Extract-Form-Request) | Turns `$request->validate([…])` into a Form Request class |
| [Generate test](Generate-Test) | Writes a Pest or PHPUnit feature test for a route, from a controller method or the hub |
| [Send request](Send-Request) | Calls a route inside the app from the hub, with rollback, act as user and Copy as cURL |
| [Copy Query as MySQL](Copy-Query-as-MySQL) | Copies the SQL an Eloquent chain runs |
| [Run Selection in Tinker](Run-Selection-in-Tinker) | Runs the selected PHP in an `artisan tinker` terminal |
| [Generate model PHPDoc](Generate-Model-PHPDoc) | Writes `@property` tags from migrations, casts and relations |
| [Go to Related Class or View](Related-Class-or-View) | Jumps between a Livewire or Blade component class and its view |
| [Tools on save](Tools-on-Save) | Pint, PHP CS Fixer and PHPStan (with Larastan) when you save |
| [IDE helpers](IDE-Helpers) | The stub that types `auth()` and your user model for Intelephense |
| [File templates](File-Templates) | *New File* templates for models, controllers, requests and more |
| [File icons](File-Icons) | Material icons for Laravel files |
| [Run configurations](Run-Configurations) | `artisan serve` and `artisan test` in the run menu |

## The hub

| Page | Section |
| --- | --- |
| [The hub](Hub) | Opening it, the tool window, editor tabs, search, filters, sorting and paging |
| [Overview](Hub-Overview) | Your app at a glance and the quick actions |
| [Ecosystem](Hub-Ecosystem) | Starter kit, first-party and popular packages |
| [Upgrade](Hub-Upgrade) | What breaks on each later Laravel version, from the upgrade guides |
| [AI Agents](Hub-AI-Agents) | The MCP server, access levels and Laravel Boost |
| [Artisan](Hub-Artisan) | Every command as a form, run in the terminal or captured |
| [Tinker](Hub-Tinker) | PHP in tabs with Tinker-style output |
| [SQL to Laravel](Hub-SQL-to-Laravel) | SQL to Eloquent or the query builder, and Laravel back to MySQL |
| [Routes](Hub-Routes) | Every route with method, URI, name, action and tests, a request panel and a test generator |
| [Controllers](Hub-Controllers) | Controllers and their actions |
| [Form Requests](Hub-Form-Requests) | Requests and their validated fields |
| [API Resources](Hub-API-Resources) | JSON resources and collections |
| [Middleware](Hub-Middleware) | Aliases and groups |
| [Models](Hub-Models) | Models, tables, relations, scopes and everything about one model |
| [Scopes](Hub-Scopes) | Local and global scopes |
| [Observers](Hub-Observers) | Observers, their models and hooks |
| [Casts](Hub-Casts) | Custom casts |
| [Enums](Hub-Enums) | Enums and their cases |
| [Database](Hub-Database) | Tables, columns, indexes and foreign keys from your migrations, compared with the live database, and the rows of a table |
| [Schema diagram](Hub-Schema-Diagram) | Tables, keys and how they connect |
| [Cache](Hub-Cache) | Keys and values of every store |
| [Factories & Seeders](Hub-Factories) | Factories and seeders |
| [Views](Hub-Views) | Blade views by name |
| [Components](Hub-Components) | Blade and Livewire components |
| [Frontend](Hub-Frontend) | Vite assets, Inertia pages and components |
| [Translations](Hub-Translations) | Keys per locale |
| [All Classes](Hub-Classes) | Every class, interface, trait and enum |
| [Service Providers](Hub-Providers) | Providers and what they bind |
| [Container Bindings](Hub-Bindings) | `bind`, `singleton`, `scoped` and `instance` |
| [Validation Rules](Hub-Rules) | Custom rules |
| [Security](Hub-Security) | Mass assignment, raw SQL, unescaped output, CSRF exceptions and write routes without auth |
| [Unused](Hub-Unused) | Routes, views, translations, config keys, events and jobs nothing uses |
| [Macros](Hub-Macros) | Macros and mixins |
| [Config](Hub-Config) | Every config key and its value |
| [Environment](Hub-Environment) | `.env` and `.env.example` |
| [Drivers & Connections](Hub-Drivers-and-Connections) | Databases, caches, disks, mailers, logs, guards, broadcasting, rate limiters |
| [Auth & Policies](Hub-Auth-and-Policies) | Gates, policies, roles, permissions, abilities and guards |
| [Queues & Workers](Hub-Queues) | Connections, queued jobs and workers |
| [Scheduling](Hub-Scheduling) | Scheduled tasks and the scheduler |
| [Events](Hub-Events) | Events and their listeners |
| [Listeners](Hub-Listeners) | Listeners and their events |
| [Mail & Notifications](Hub-Mail) | Mailables and notifications |
| [Tests](Hub-Tests) | Test files and running them |
| [Live Audit](Hub-Live-Audit) | Requests, queries, events, jobs and more, with N+1 and slow query insights |
| [Logs](Hub-Logs) | `storage/logs`, live |
| [Profiles](Hub-Profiles) | Clockwork and Debugbar profiles |
| [Debug Calls](Hub-Debug-Calls) | `dd()`, `dump()`, `ray()` and friends left in the code |
| [Debug Tools](Hub-Debug-Tools) | The installed debug toolbox |

## AI agents

| Page | What it covers |
| --- | --- |
| [AI agents and MCP](AI-Agents) | The `laravel-openidea` MCP server, every tool, the three access levels and client setup |

---

<sub>Laravel is a trademark of Taylor Otwell. This project is not affiliated with Laravel, JetBrains or the OpenIDEA authors.</sub>
