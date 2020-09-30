# 🔀 Métodos sobrecarregados

Para métodos sobrecarregados, o test path será computado da seguinte forma:
- Se o método sobrecarregado não chama outro método sobrecarregado desse método, o test path é computado normalmente

#### Exemplo
##### Chamada
![overload_call](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/examples/overload/overload_call.png?raw=true)

##### Método
![overload_method](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/examples/overload/overload_method.png?raw=true)

#### Output

<code>

	---------------------------------------------------------------------
	                                EXPORT                               
	---------------------------------------------------------------------
	overloadedMethod.OverloadTest.testOverloadedMethod2()
	overloadedMethod.Overload.overloadedMethod(int)
	[34, 35]
</code>

- Se o método sobrecarregado chamar outro método sobrecarregado desse método, o test path será computado referente ao método que foi chamado, ou seja, referente a primeira chamada.

#### Exemplo
##### Chamada
![overload_call2](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/examples/overload/overload_call2.png?raw=true)

##### Método
![overload_method](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/examples/overload/overload_method.png?raw=true)

#### Output
<code>

	---------------------------------------------------------------------
	                                EXPORT                               
	---------------------------------------------------------------------
	overloadedMethod.OverloadTest.testOverloadedConstructor()
	overloadedMethod.Overload.overloadedMethod()
	[40, 41, 42, 43]
</code>

<b>OBS:</b> Os códigos utilizados acima se encontram [aqui](https://github.com/williamniemiec/ExecutionFlow/tree/master/examples/examples/overloadedMethod).