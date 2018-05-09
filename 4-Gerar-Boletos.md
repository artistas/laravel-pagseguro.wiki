Para Gerar um Boleto inclua a Facade ``` PagSeguroBoleto ``` e a utilize da seguinte forma:

```php
PagSeguroBoleto::setReference("Teste")
->setFirstDueDate(\Carbon\Carbon::now()->addDays(10))
->setAmount("10.50")
->setCustomerInfo([
	'name' => 'Nome do cliente',
	'phone' => '11987548631',
	'email' => 'teste@pagseguro.com.br',
	$clientTypeField => 62473932883
])
->setCustomerAddress([
	'street' => 'Rua Teste',
	'number' => '10',
	'district' => 'Centro',
	'postalCode' => '95000000',
	'city' => 'Cidade Teste',
	'state' => 'RS'
])
->setDescription("Testando o Boleto")
->setInstructions("Nao pagar é apenas um teste")
->setNumberOfPayments(1)
->send();
```