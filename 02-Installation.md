In the .env file:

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

Download Postman API

Download the Postman API Collection [here](https://minhaskamal.github.io/DownGit/#/home?url=https://github.com/JSCustom/laravel-chargify/blob/master/src/assets/postman/Laravel_Chargify.postman_collection.json).