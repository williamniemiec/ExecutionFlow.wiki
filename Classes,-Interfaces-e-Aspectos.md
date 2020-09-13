# Classs, Interfaces e Aspectos

![UML diagram](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/uml/uml.png?raw=true)

<b>OBS:</b> Não esta representada as classes do pacote [executionFlow.util](https://github.com/williamniemiec/ExecutionFlow/tree/master/src/executionFlow/util) para evitar que o diagrama fique poluído - com pouco legibilidade.

### executionFlow

|        Nome        | Tipo |	Descrição	|
|----------------|-------|--------------------------------------------------|
|	Analyzer					|	`Class`			|	Computa test path de um invocado a partir usando depuração. Além disso, registra os métodos chamados pelo método ou construtor testado |
|	ConstructorExecutionFlow	|	`Class`			|	Gera dados* para construtores coletados	|
|	ExecutionFlow				|	`Abstract class`	|	Gera dados* para invocados coletados	|
|	MethodExecutionFlow			|	`Class`			|	Gera dados* para invocados coletados 	|

\* : Os dados gerados são:

<ul>
	<li>Test path</li>
	<li>Métodos chamados por pelo método</li>
	<li>Métodos de teste que chamam esse método</li>
</ul>

### executionFlow.dependency
|        Nome        | Tipo |	Descrição	|
|----------------|-------|--------------------------------------------------|
|	DependencyExtractor	|		`Interface`		|	Extrai dependencias de projetos	|
|	DependencyManager	|		`Class`		|	Responsável por reunir dependencias de projetos	|
|	MavenDependencyExtractor	|		`Class`		|	Extrai dependencias de projetos Maven	|

### executionFlow.exporter
|        Nome        | Tipo |	Descrição	|
|----------------|-------|--------------------------------------------------|
|	ConsoleExporter			|	`Class`	|	Exporta os resultados para o console	|
|	ExporterExecutionFlow	|	`Interface`	|	Responsável por exportar os resultados obtidos na Class `ExecutionFlow` |
|	FileExporter			|	`Class`	|	Exporta os resultados para um arquivo	|
|	MethodsCalledByTestedInvokedExporter	|		`Class`	|	Exporta a assinatura de métodos chamados por um invocado testado em um arquivo CSV	|
|	TestedInvokedExporter	|		`Class`		|	Exporta invocados junto com os métodos de teste que testam eles	|
|	TestPathExportType	|		`Enumeration`		|	Contém todos os tipos de exportação de test path	|

<b>OBS:</b> Ambas as Classs implementam a interface `ExporterExecutionFlow`

### executionFlow.info
|        Nome        | Tipo |	Descrição	|
|----------------|-------|--------------------------------------------------|
|	CollectorInfo	|		`Class`		|	Armazena informações sobre um método, construtor e método de teste	|
|	ConstructorInvokedInfo	|		`Class`		|	Armazena informações sobre um construtor	|
|	InvokedInfo	|		`Class`		|	Armazena informações sobre um invocado	|
|	MethodInvokedInfo	|		`Class`		|	Armazena informações sobre um método	|

### executionFlow.io
|        Nome        | Tipo |	Descrição	|
|----------------|-------|--------------------------------------------------|
|	FileCompiler	|		`Class`		|	Responsável por compilar arquivos Java	|
|	FileEncoding	|		`Enumeration`		|	Contém codificações de arquivos suportadas pela aplicação	|
|	FileManager	|		`Class`		|	Responsável por gerenciar o processamento e compilação de um arquivo 	|
|	FilesManager	|		`Class`		|	Responsável por gerenciar o processamento e compilação arquivos. É sua responsabilidade não realizar processamento em arquivos que já foram processados	|
|	ProcessorType	|		`Enumeration`		|	Contém todos os tipos de processamento de arquivo	|

### executionFlow.io.processor
|        Nome        | Tipo |	Descrição	|
|----------------|-------|--------------------------------------------------|
|	FileProcessor	|		`Abstract class`		|	Um processador de arquivo irá adicionar ou substituir trechos de código que satisfizerem uma determianda condição. Quem definirá esas condições serão as classes que implementarem essa classe	|
|	InvokedFileProcessor	|		`Class`		|	Processa arquivos java adicionando instruções em trechos do código que deixam de existir ao serem compilados. Além disso, substitui chamadas para métoros print por outro método que não interfere no funcionamento do código	|
|	PreTestMethodFileProcessor	|		`Class`		|	Responsável pelo pré-processamento do método de teste. Lida com exceções nos assert's e converte testes JUnit 5 em JUnit 4	|
|	TestMethodFileProcessor	|		`Class`		|	Processa arquivos de teste adicionando [executionFlow.runtime.\_SkipInvoked](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/runtime/_SkipInvoked.java) para desativar os coletores durante a execução do [Analyzer](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/Analyzer.java). Além disso, remove chamadas para métodos print	|

### executionFlow.io.processor.parser
|        Nome        | Tipo |Descrição|
|----------------|-------|-------|
|cleanup|`Diretório`| Contém as classes responsáveis pelo processamento semelhante à aplicação [TRGeneration](https://bitbucket.org/mwolfart/trgeneration/). ([Ver mais detalhes](https://github.com/williamniemiec/ExecutionFlow/wiki/Processamentos#proc-method-constructor-1))
|holeplug|`Diretório`| Contém a classe responsável pelo processamento que adiciona instruções em locais do código que deixam de existir no processo de compilação. ([Ver mais detalhes](https://github.com/williamniemiec/ExecutionFlow/wiki/Processamentos#proc-method-constructor-2))


### executionFlow.io.processor.factory
|        Nome        | Tipo |	Descrição	|
|----------------|-------|--------------------------------------------------|
|	FileProcessorFactory	|		`Class`		|	Gera classes do tipo [FileProcessor](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/io/processor/FileProcessor.java)	|
|	InvokerFileProcessorFactory	|		`Class`		|	Gera classes do tipo [InvokerFileProcessor](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/io/processor/InvokerFileProcessor.java)	|
|	PreTestMethodFileProcessorFactory	|		`Class`		|	Gera classes do tipo [PreTestMethodFileProcessor](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/io/processor/PreTestMethodFileProcessor.java)	|
|	TestMethodFileProcessorFactory	|		`Class`		|	Gera classes do tipo [TestMethodFileProcessor](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/io/processor/TestMethodFileProcessor.java)	|

### executionFlow.runtime
|        Nome        | Tipo |	Descrição	|
|----------------|-------|--------------------------------------------------|
|	\_SkipInvoked	|		`Annotation`		|	Anotação de uso interna. Quando um invocado possui essa anotação, alguns coletores* são desativados para ele	|
|	CollectCalls	|		`Annotation`		|	Quando um invocado tiver essa anotação, a assinatura dos métodos chamados dentro dele serão coletados	|
|	isRepeatedTest	|		`Annotation`		|	Anotação de uso interna. Usada para indicar que um repeated test (JUnit 5) foi convertido para JUnit 4	|
|	SkipCollection	|		`Annotation`		|	Quando uma classe tiver essa anotação, todos os construtores serão desativados para ela	|
|	SkipInvoked	|		`Annotation`		|	Quando um invocado possui essa anotação, alguns coletores* são desativados para ele	|

\* : Esses coletores são:

<ul>
 	<li><a href="https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/runtime/collector/ConstructorCollector.aj">ConstructorCollector</a></li>
 	<li><a href="https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/runtime/collector/MethodCollector.aj">MethodCollector</a></li>
 	<li><a href="https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/runtime/collector/TestMethodCollector.aj">TestMethodCollector</a></li>
 </ul>

### executionFlow.runtime.collector
|        Nome        | Tipo |	Descrição	|
|----------------|-------|--------------------------------------------------|
|	CollectorExecutionFlow	|		`Class`		|	Classe auxiliar usada para extrair dados relevantes de coletores que serão usados posteriormente pela aplicação	|
|	ConstructorCollector	|		`Class`		|	Coleta informações sobre construtores usados em métodos de teste	|
|	MethodCalls	|		`Class`		|	Coleta métodos 	chamados dentro de um invocado |
|	MethodCollector	|		`Class`		|	Coleta informações sobre métodos usados em métodos de teste	|
|	RuntimeCollector	|		`Class`		|	Responsável por coletar dados de invocados	|
|	TestMethodCollector	|		`Class`		|	Executa em cada método de teste	|

### executionFlow.util
|        Nome        | Tipo |	Descrição	|
|----------------|-------|--------------------------------------------------|
|	balance  |		`Diretorio`		| Contém classes de gerenciamento de saldo  |	
|	breaker |		`Diretorio`		| Contém classes de quebra de código  |	
|	formatter |		`Diretorio`		| Contém formatadores de código  |	
|	Checkpoint	|		`Class`		|	Um checkpoint é um marcador de método e classe, e é usado quando se deseja que um trecho de código, mesmo se executado por vários processos independentes, seja executado apenas uma vez	|
|	ConsoleOutput	|		`Class`		|	Responsável por exibir informações no console	|
|	CSV	|		`Class`		|	Responsável por ler e escrever em arquivos CSV	|
|	DataUtils	|		`Class`		|	Contém métodos que realizam manipulações de dados 	|
|	FileUtils	|		`Class`		|	Contém métodos que realizam manipulações de arquivos 	|
|	JDB 		|		`Class`		|	API do JDB (Java debugger)	 |
|	JUnit4Runner	|		`Class`		|	Responsável por executar testes JUnit 4	|
|	Pair	|		`Class`		|	Representa pares de 2 elementos, sendo baseada no [std::pair](https://www.geeksforgeeks.org/pair-in-cpp-stl/), do C++.	|


<b>Invocado:</b> Pode ser um método ou um construtor.
