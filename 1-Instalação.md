A instalação desta Package segue a sequência normal:

Primeiro um composer require:
```
composer require artistas/laravel-pagseguro
```

Após adicione o seguinte Service Provider:
```php
Artistas\PagSeguro\PagSeguroServiceProvider::class
```

E a seguinte Facade:
```php
'PagSeguro' => Artistas\PagSeguro\PagSeguroFacade::class
```

Publique o arquivo de configuração ``` config/pagseguro.php ```
```
php artisan vendor:publish
```

Adicione os parâmetros de configuração no seu arquivo .env
```php
PAGSEGURO_SANDBOX=true
PAGSEGURO_EMAIL=
PAGSEGURO_TOKEN=
```