# Métodos sobrecarregados

Para métodos sobrecarregados, o test path será computado da seguinte forma:
- Se o método sobrecarregado não chama outro método sobrecarregado desse método, o test path é computado normalmente

#### Exemplo
##### Chamada
![overload_call](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/examples/overload/overload_call.png?raw=true)

##### Método
![overload_method](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/examples/overload/overload_method.png?raw=true)

#### Output

<code>

	---------------------------------------------------------------------
	                                EXPORT                               
	---------------------------------------------------------------------
	overloadedMethod.OverloadTest.testOverloadedMethod2()
	overloadedMethod.Overload.overloadedMethod(int)
	[34, 35]
</code>

- Se o método sobrecarregado chamar outro método sobrecarregado desse método, o test path será computado referente ao último método sobrecarregado que foi chamado, desconsiderando o test path dos outros métodos

#### Exemplo
##### Chamada
![overload_call2](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/examples/overload/overload_call2.png?raw=true)

##### Método
![overload_method](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/examples/overload/overload_method.png?raw=true)

#### Output
<code>

	---------------------------------------------------------------------
	                                EXPORT                               
	---------------------------------------------------------------------
	overloadedMethod.OverloadTest.testOverloadedConstructor()
	overloadedMethod.Overload.overloadedMethod()
	[34, 35]
</code>

<b>OBS:</b> Os códigos utilizados acima se encontram [aqui](https://github.com/williamniemiec/ExecutionFlow/tree/master/examples/overloadedMethod).