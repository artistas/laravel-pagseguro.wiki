Esta biblioteca traz por padrão um formulário feito em Bootstrap e uma implementação da API em javascript para agilizar o desenvolvimento, você pode encontrar as views para customizar na pasta ```/resources/views/vendor/pagseguro/```.

Para utilizar o formulário deve-se realizar os seguintes includes na página desejada:

```php
@include('pagseguro::form')

@include('pagseguro::formJs')
@include('pagseguro::js')
```

O Form contém o html do formulário enquanto o formJS contém o javascript necessário para construir o formulário, a view JS não pode ser customizada, ela contém as chamadas para a API do pagseguro.