Install the .env file:

```bash
CHARGIFY_BASE_API_URL=<chargify_base_api_url>
CHARGIFY_API_KEY=<chargify_api_key>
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

Do a quick migration:

```bash
php artisan migrate --path=/database/migrations/chargify
```