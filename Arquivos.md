#  Arquivos
### /
|        Nome        |Tipo|Descrição|
|----------------|-------------------------------|-----------------------------|
|.settings|`Diretório`|Diretório gerado por IDE (Eclipse)|
| bin |`Diretório`      |Arquivos binários (.class)|
|examples   |`Diretório`|	Exemplos de testes JUnit para ver o funcionamento da aplicação   |
|lib   |`Diretório`|Bibliotecas que o projeto depende   |
|media |`Diretório`|Informações visuais / Diagrama UML|
|releases |`Diretório`|Versões lançadas da aplicação|
|src     |`Diretório`| Arquivos fonte|
|testPaths|`Diretório`|Test paths gerados sobre alguns testes presentes na pasta [examples](https://github.com/williamniemiec/ExecutionFlow/blob/master/examples)|
|tests|`Diretório`|Testes dos arquivos fonte|
|.classpath|`Arquivo`|Arquivo gerado por IDE (Eclipse)|
|.project|`Arquivo`|Arquivo gerado por IDE (Eclipse)|
|build.ajproperties|`Arquivo`|Arquivo gerado por IDE (Eclipse)|

<hr />

### /src/executionFlow
|        Nome        |Tipo|Descrição|
|----------------|-------------------------------|-----------------------------|
|		core 				|`Diretório`|	Classes responsáveis por percorrer e registrar o test path de um método|
|		exporter 			|`Diretório`|	Classes responsáveis pela exportação dos test paths gerados|
|		info 				|`Diretório`| 	Classes que manipulam métodos e classes  |
|		runtime 			|`Diretório`|	Classes e aspectos que coletam os dados de um método em tempo de execução|
|		ExecutionFlow.java 	|`Arquivo`|		Classe principal - responsável pela comunicação com todas as demais classes|

### /src/executionFlow/core
|        Nome        |Tipo|Descrição|
|----------------|-------------------------------|-----------------------------|
|	file 		|	`Diretório`		|	Classes que fazem [pré-processamento](https://github.com/williamniemiec/ExecutionFlow/wiki/Pr%C3%A9-processamento) dos arquivos e classes	|
|	JDB.java 	|	`Arquivo`		|	Classe que computa o test path via debug	|

### /src/executionFlow/core/file
|        Nome        |Tipo|Descrição|
|----------------|-------------------------------|-----------------------------|
|	parser 				|`Diretório`|	Classes responsáveis por realizar o pré-processamento dos arquivos	|
|	FileCompiler.java 	|`Arquivo`|	Classe responsável por compilar arquivos .java	|
|	FileEncoding.java 	|`Arquivo`|	Enumeração que contém codificações de arquivos suportados pelo pré-processamento	|
|	FileManager.java 	|`Arquivo`|	Classe responsável por gerenciar pré-processamento e compilação dos arquivos	|

### /src/executionFlow/core/file/parser
|        Nome        |Tipo|Descrição|
|----------------|-------------------------------|-----------------------------|
|	factory 					|`Diretório`|	Classes factory relativos as classes que realizam pré-processamento	|
|	FileParser.java 			|`Arquivo`|	Interface que define os métodos que uma classe que realiza pré-processamento deve ter	|
|	MethodFileParser.java 		|`Arquivo`|	Classe que realiza pré-processamento do arquivo contendo o método que será gerado o test path	|
|	TestMethodFileParser.java 	|`Arquivo`|	Classe que realiza pré-processamento do arquivo contendo uma classe de teste	|

### /src/executionFlow/core/file/parser/factory
|        Nome        |Tipo|Descrição|
|----------------|-------------------------------|-----------------------------|
|	FileParserFactory.java 				|`Arquivo`|	Interface que as classes que geram classes de pré-processamento devem implementar	|
|	MethodFileParserFactory.java 		|`Arquivo`|	Classe que gera [MethodFileParser](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/core/file/parser/MethodFileParser.java)	|
|	TestMethodFileParserFactory.java 	|`Arquivo`|	Classe que gera [TestMethodFileParser](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/core/file/parser/TestMethodFileParser.java)	|

### /src/executionFlow/exporter
|        Nome        |Tipo|Descrição|
|----------------|-------------------------------|-----------------------------|
|	ConsoleExporter.java 			|`Arquivo`|	Classe que exporta os test paths computados para o console	|
|	ExporterExecutionFlow.java 		|`Arquivo`|	Interface que será responsável por exportar os resultados obtidos na classe [ExecutionFlow](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/ExecutionFlow.java)	|
|	FileExporter.java 				|`Arquivo`|	Classe que exporta os test paths computados para um arquivo	|

### /src/executionFlow/info
|        Nome        |Tipo|Descrição|
|----------------|-------------------------------|-----------------------------|
|	ClassConstructorInfo.java 	|`Arquivo`|	Classe que armazena informações sobre um construtor de uma classe	|
|	ClassMethodInfo.java 		|`Arquivo`|	Classe que armazena informações sobre um método de uma classe	|
|	CollectorInfo.java 			|`Arquivo`|	Classe que armazena informações sobre o método de uma classe junto com seu respectivo construtor (se for um método não estático)	|
|	SignaturesInfo.java 		|`Arquivo`|	Classe que armazena a assinatura do método de teste de um método bem como a sua assinatura	|

### /src/executionFlow/runtime
|        Nome        |Tipo|Descrição|
|----------------|-------------------------------|-----------------------------|
|	_SkipMethod.java 				|`Arquivo`|	Anotação usada para indicar que um método de teste deve ser ignorado pelos coletores. <b>Ela deve ser usada exclusivamente pela classe [MethodFileParser](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/core/file/parser/MethodFileParser.java)</b>	|
|	CollectorExecutionFlow.java 	|`Arquivo`|	Classe auxiliar usada para extrair os dados coletados que serão relevantes para a classe [ExecutionFlow](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/ExecutionFlow.java)	|
|	ConstructorCollector.aj 		|`Arquivo`|	Aspecto que captura instanciação de classes	|
|	MethodCollector.aj 				|`Arquivo`|	Aspecto que captura todos os métodos com a anotação `@Test`, incluindo chamadas a outros métodos dentro deles. Ela não considera métodos nativos do java	|
|	RuntimeCollector.aj 			|`Arquivo`|	Aspecto responsável pela coleta de dados e construtores de classes usadas nos testes	|
|	SkipCollection.java 			|`Arquivo`|	Anotação usada para indicar que uma classe não deve ter seus métodos coletados (será ignorada pelos coletores)	|
|	SkipMethod.java 				|`Arquivo`|	Anotação usada para indicar que um método de teste deve ser ignorado pelos coletores	|
|	TestMethodCollector.aj 			|`Arquivo`|	Aspecto que captura todos os métodos com a anotação `@Test`, ignorando chamadas a outros métodos dentro deles. Ela não considera métodos nativos do java	|

<hr />

### /tests
Contém alguns testes relativos ao pacote `executionFlow.core` sem usar a coleta de dados pelos aspectos (sera simulada essa coleta). Exemplos de testes mais complexos podem ser encontrados na pasta [examples](https://github.com/williamniemiec/ExecutionFlow/tree/master/examples), onde a coleta será feita pelos aspectos.

### /tests/executionFlow
|        Nome        |Tipo|Descrição|
|----------------|-------------------------------|-----------------------------|
| core|`Diretório`|Testes relativos as classes do pacote `executionFlow.core`|
| EF_ControlFlowTest.java|`Arquivo`|Testes relativos a classe [ExecutionFlow](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/ExecutionFlow.java)|

### /tests/executionFlow/core
|        Nome        |Tipo|Descrição|
|----------------|-------------------------------|-----------------------------|
| file|`Diretório`|Contém testes relativos ao pacote `executionFlow.core.file`|
| JDBWithFileManagerTest.java|`Arquivo`|Testes de integração entre as classes [JDB](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/core/JDB.java) e [FileManager](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/core/file/FileManager.java)|

### /tests/executionFlow/core/file
|        Nome        |Tipo|Descrição|
|----------------|-------------------------------|-----------------------------|
| parser|`Diretório`|Contém testes relativos ao pacote `executionFlow.core.file.parser`|
| FileManagerTest.java|`Arquivo`|Testes relativos a classe [FileManager](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/core/file/FileManager.java)|

### /tests/executionFlow/core/file/parser
|        Nome        |Tipo|Descrição|
|----------------|-------------------------------|-----------------------------|
| files|`Diretório`|Arquivos gerados pelos pré-processamentos realizados nos testes [MethodFileParserTest.java](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/core/file/parser/MethodFileParser.java)|
| tests|`Diretório`|Arquivos contendo classe de teste e seu pré-processamento realizado pelo teste [TestMethodFileParserTest.java](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/core/file/parser/TestMethodFileParser.java)|
| MethodFileParserTest.java|`Arquivo`|Testes que realizam pré-processamento de vários arquivos de código java. Os arquivos não são executados; é feito apenas o pré-processamento deles|
| TestMethodFileParserTest.java|`Arquivo`|Testes que realizam o pré-processamento de classes de teste. Os arquivos não são executados; é feito apenas o pré-processamento deles |

<hr />

### /examples
|        Nome        |Tipo|Descrição|
|----------------|-------------------------------|-----------------------------|
| againstRequirements	|`Diretório`	|	Exemplos de códigos que não respeitam as limitações da aplicação	|
| builderPattern		|`Diretório`	|	Exemplos de códigos que utilizam [builder pattern](https://www.geeksforgeeks.org/builder-design-pattern/)	|
| chainedCalls			|`Diretório`	|	Exemplos de códigos que utilizam métodos encadeados	|
| complexTests			|`Diretório`	|	Exemplos de códigos mais sofisticados, como o uso de construtores em um loop, além de conter códigos que não funcionavam nas versões anteriores da aplicação	|
| controlFlow 			|`Diretório`	|	Exemplos relacionados ao fluxo de controle (if, if-else, try-catch,...)	|
| overloadedMethod		|`Diretório`	|	Exemplos de códigos que utilizam chamadas para métodos sobrecarregados	|
| testClasses 			|`Diretório`	|	Classes criadas para a execução de algum dos testes criados	|
|AnnotationsTest.java 	|`Arquivo`      |	Exemplo de código que utiliza anotãções do JUnit 5 (<b>em breve</b>)	|
| JUnitSimulation.java 	|`Arquivo`		|	Exemplo de código relacionado ao funcionamento da aplicação com testes feitos com o JUnit 	|
| MultipleTestPaths.java |`Arquivo`     |	Exemplo de código que gerará vários test paths em um único método de teste 	|
| SimpleTest.java 		|`Arquivo`      |	Exemplo de código simples com apenas 1 método de teste (usado para o exemplo da página inicial)	|
