Update or add the following to your .env file:

```bash
CHARGIFY_BASE_API_URL=
CHARGIFY_API_KEY=
```

Install the package using composer:

```bash
composer require jscustom/laravel-chargify
```

Export the configuration file:

```bash
php artisan vendor:publish --provider="JSCustom\Chargify\Providers\ChargifyServiceProvider" --tag="config"
```

Export the migration files:

```bash
php artisan vendor:publish --provider="JSCustom\Chargify\Providers\ChargifyServiceProvider" --tag="migrations"
```

Run a quick migration:

```bash
php artisan migrate --path=/database/migrations/chargify
```