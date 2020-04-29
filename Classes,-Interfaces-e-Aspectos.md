# Classes, Interfaces e Aspectos

### executionFlow

|        Nome        | Tipo |	Descrição	|
|----------------|-------|--------------------------------------------------|
|	ExecutionFlow		|	`Classe`	|	Dado um class path e um conjunto de métodos ela irá calcular os test paths para cada um desses métodos. Essa é a classe principal da aplicação	|


### executionFlow.core

|        Nome        | Tipo |	Descrição	|
|----------------|-------|--------------------------------------------------|
|	CheapCoverage	|	`Classe`	|	Computa test path via análise de bytecode |
|	JDB				|	`Classe`	|	Computa test path via debugging	|
|	RT				|	`Classe`	|	Classe auxiliar da classe `CheapCoverage`	|
|	TestPathManager	|	`Classe`	|	Computa test path a partir das técnicas disponíveis (CheapCoverage ou JDB)	|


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
|	CollectorInfo			|	`Classe`	|	Armazena informações sobre o método de uma classe junto com seu respectivo construtor (se for um método não estático)	|
|	SignaturesInfo			|	`Classe`	|	Armazena a assinatura do método de teste de um método bem como a sua assinatura	|

### executionFlow.runtime

|        Nome        | Tipo |	Descrição	|
|----------------|-------|--------------------------------------------------|
|	CollectorExecutionFlow	|	`Classe`			|	Classe auxiliar usada para extrair os dados coletados que serão relevantes para a classe `ExecutionFlow`	|
|	ConstructorCollector	|	`Aspecto`			|	Captura instanciação de classes	|
|	MethodCollector			|	`Aspecto`			|	Captura todos os métodos com a anotação @Test, incluindo chamadas a outros métodos dentro deles. Ela não considera métodos nativos do java	|
|	RuntimeCollector		|	`Aspecto abstrato`	|	Responsável pela coleta de dados e construtores de classes usadas nos testes	|
|	SkipCollection			|	`Interface`			|	Anotação usada para indicar que uma classe não deve ter seus métodos coletados (será ignorada pelos coletores)	|
|	TestMethodCollector		|	`Aspecto`			|	Captura todos os métodos com a anotação @Test, ignorando chamadas a outros métodos dentro deles. Ela não considera métodos nativos do java	|