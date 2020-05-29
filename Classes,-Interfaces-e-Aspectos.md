# Classes, Interfaces e Aspectos

### executionFlow

|        Nome        | Tipo |	Descrição	|
|----------------|-------|--------------------------------------------------|
|	ExecutionFlow		|	`Classe`	|	Computa test path para métodos coletados. Essa é a classe principal da aplicação	|


### executionFlow.core

|        Nome        | Tipo |	Descrição	|
|----------------|-------|--------------------------------------------------|
|	JDB				|	`Classe`	|	Computa test path via debug	|


### executionFlow.core.file
|        Nome        | Tipo |	Descrição	|
|----------------|-------|--------------------------------------------------|
|	FileCompiler				|	`Classe`	|	Compila arquivos java (.java -> .class)	|
|	FileEncoding				|	`Enumeração`	|	Contém codificações de arquivos suportados pelo pré-processamento	|
|	FileManager				|	`Classe`	|	Responsável pelo gerenciamento da classe FileCompiler e da classe FileParser	|

### executionFlow.core.file.parser
|        Nome        | Tipo |	Descrição	|
|----------------|-------|--------------------------------------------------|
|	FileParser				|	`Classe abstrata`	|	Adiciona algum(ns) código(s) em um código existente se algumas condições são satisfeitas. Quem definirá tais condições serão as classes que extenderem ela	|
|	MethodFileParser				|	`Classe`	|	Adiciona instruções de declaração e inicialização de variável em locais do código que não existem ao fazer a conversão do código para bytecode	|
|	TestMethodFileParser				|	`Classe`	|	Adiciona a anotação  `[@&#x5f;SkipMethod](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/runtime/_SkipMethod.java)` em todos os testes para desativar os coletores durante a execução do [JDB](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/core/JDB.java)	|

### executionFlow.core.file.parser.factory
|        Nome        | Tipo |	Descrição	|
|----------------|-------|--------------------------------------------------|
|	FileParserFactory				|	`Classe abstrata`	|	Gerador de classes do tipo [FileParser](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/core/file/parser/FileParser.java) 	|
|	MethodFileParserFactory				|	`Classe`	|	Gerador de classe [MethodFileParser](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/core/file/parser/MethodFileParser.java)	|
|	TestMethodFileParserFactory				|	`Classe`	|	Gerador de classe [TestMethodFileParser](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/core/file/parser/TestMethodFileParser.java)	|

### executionFlow.exporter
|        Nome        | Tipo |	Descrição	|
|----------------|-------|--------------------------------------------------|
|	ConsoleExporter			|	`Classe`	|	Exporta os resultados para o console	|
|	ExporterExecutionFlow	|	`Interface`	|	Responsável por exportar os resultados obtidos na classe `ExecutionFlow` |
|	FileExporter			|	`Classe`	|	Exporta os resultados para um arquivo	|

<b>OBS:</b> Ambas as classes implementam a interface `ExporterExecutionFlow`

### executionFlow.info

|        Nome        | Tipo |	Descrição	|
|----------------|-------|--------------------------------------------------|
|	ClassConstructorInfo	|	`Classe`	|	Armazena informações sobre um construtor de uma classe	|
|	ClassMethodInfo			|	`Classe`	|	Armazena informações sobre um método de uma classe	|
|	CollectorInfo			|	`Classe`	|	Armazena informações sobre o método de uma classe junto com seu respectivo construtor (se for um método não estático) e sua ordem de invocação (para o caso de métodos encadeados)	|
|	SignaturesInfo			|	`Classe`	|	Armazena a assinatura do método de teste de um método bem como a sua assinatura	|

### executionFlow.runtime

|        Nome        | Tipo |	Descrição	|
|----------------|-------|--------------------------------------------------|
|	_SkipMethod.java 				|`Anotação`|	Anotação usada para indicar que um método de teste deve ser ignorado pelos coletores. <b>Ela deve ser usada exclusivamente pela classe [MethodFileParser](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/core/file/parser/MethodFileParser.java)</b>	|
|	CollectorExecutionFlow	|	`Classe`			|	Classe auxiliar usada para extrair os dados coletados que serão relevantes para a classe `ExecutionFlow`	|
|	ConstructorCollector	|	`Aspecto`			|	Captura instanciação de classes	|
|	MethodCollector			|	`Aspecto`			|	Captura todos os métodos com a anotação `@Test`, incluindo chamadas a outros métodos dentro deles. Ela não considera métodos nativos do java	|
|	RuntimeCollector		|	`Aspecto abstrato`	|	Responsável pela coleta de dados e construtores de classes usadas nos testes	|
|	SkipCollection			|	`Anotação`			|	Anotação usada para indicar que uma classe não deve ter seus métodos coletados (será ignorada pelos coletores)	|
|	SkipMethod			|	`Anotação`			|	Anotação usada para indicar que um método de teste deve ser ignorado pelos coletores |
|	TestMethodCollector		|	`Aspecto`			|	Captura todos os métodos com a anotação `@Test`, ignorando chamadas a outros métodos dentro deles. Ela não considera métodos nativos do java	|