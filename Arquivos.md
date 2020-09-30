# 📁 Arquivos
### /
|        Nome        |Tipo|Descrição|
|----------------|-------------------------------|-----------------------------|
|dist |`Diretório`|Versões lançadas da aplicação|
|docs |`Diretório`|Informações relativos a documentação|
|examples   |`Diretório`|	Exemplos de testes JUnit para ver o funcionamento da aplicação   |
|lib   |`Diretório`|Bibliotecas que o projeto depende   |
|src     |`Diretório`| Arquivos fonte|
|test|`Diretório`|Testes dos arquivos fonte|

<hr />

### /src/executionFlow
|        Nome        |Tipo|Descrição|
|----------------|-------------------------------|-----------------------------|
|		dependency 				|`Diretório`|	Contém classes responsáveis por reunir dependências de projetos	|
|		exporter 			|`Diretório`|	Classes responsáveis pela exportação dos test paths gerados|
|		info 				|`Diretório`| 	Classes que manipulam métodos e classes  |
|		io 				|`Diretório`| 	Classes responsáveis pela manipulação de arquivos na aplicação  |
|		runtime 			|`Diretório`|	Classes e aspectos que coletam os dados de um método em tempo de execução|
|		util 				|`Diretório`| 	Classes uteis a aplicação  |
|	Analyzer					|	`Class`			|	Computa test path de um invocado a partir usando depuração. Além disso, registra os métodos chamados pelo invocado	|
|	ConstructorExecutionFlow		|	`Class`			|	Gera dados* para construtores coletados	|
|	ExecutionFlow				|	`Abstract class`	|	Gera dados* para invocados coletados	|
|	MethodExecutionFlow			|	`Class`			|	Gera dados* para invocados coletados 	|
|	RemoteControl				|	`Class`			|	Responsável pelo controle da aplicação pelo usuário	|

\* : Os dados gerados são:

<ul>
	<li>Test path</li>
	<li>Métodos chamados por pelo método</li>
	<li>Métodos de teste que chamam esse método</li>
</ul>

<hr />

### /tests
Contém testes que verificam se o test path gerado pela aplicação para os códigos presentes no diretório [examples](https://github.com/williamniemiec/ExecutionFlow/tree/master/examples) estão corretos.

### /tests/executionFlow
|        Nome        |Tipo|Descrição|
|----------------|-------------------------------|-----------------------------|
| constructorExecutionFlow|`Diretório`|Testes relativos a classe [ConstructorExecutionFlow](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/ConstructorExecutionFlow.java)|
| io|`Diretório`|Testes relativos ao [pacote io](https://github.com/williamniemiec/ExecutionFlow/tree/master/src/executionFlow/io)|
| methodExecutionFlow|`Diretório`|Testes relativos a classe [MethodExecutionFlow](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/MethodExecutionFlow.java)|


<hr />

### /examples
|        Nome        |Tipo|Descrição|
|----------------|-------------------------------|-----------------------------|
| examples	|`Diretório`	|	Exemplos de código java	|
| results	|`Diretório`	|	Contém resultados gerado pela aplicação, onde incluem test path, métodos chamados dentro do invocado testado e métodos de teste que testam o invocado. Todos esses dados são gerados a partir dos códigos presentes no diretório [examples](https://github.com/williamniemiec/ExecutionFlow/tree/master/examples)	|


### /examples/examples
|        Nome        |Tipo|Descrição|
|----------------|-------------------------------|-----------------------------|
| againstRequirements	|`Diretório`	|	Exemplos de códigos que não respeitam as limitações da aplicação	|
| builderPattern		|`Diretório`	|	Exemplos de códigos que utilizam [builder pattern](https://www.geeksforgeeks.org/builder-design-pattern/)	|
| chainedCalls			|`Diretório`	|	Exemplos de códigos que utilizam métodos encadeados	|
| complexTests			|`Diretório`	|	Exemplos de códigos mais sofisticados, como o uso de construtores em um loop, além de conter códigos que não funcionavam nas versões anteriores da aplicação	|
| controlFlow 			|`Diretório`	|	Exemplos relacionados ao fluxo de controle (if, if-else, try-catch,...)	|
| junit5 			|`Diretório`	|	Exemplos de testes JUnit 5	|
|methodCalledByTestedInvokeds|`Diretório`	| Exemplos de teste em que o método / construtor testado chama outros métodos |
|others|`Diretório`	| Contém testes de diversos tipos |
| overloadedMethod		|`Diretório`	|	Exemplos de códigos que utilizam chamadas para métodos sobrecarregados	|
| override 			|`Diretório`	|	Exemplos contendo sobrescrita	|
| polymorphism 			|`Diretório`	|	Exemplos de códigos que usam polimorfismo	|


<b>Invocado:</b> Pode ser um método ou um construtor.