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