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
|testPaths|`Diretório`|Test paths gerados sobre alguns testes presentes na pasta [examples](https://github.com/williamniemiec/ExecutionFlow/tree/master/examples)|
|tests|`Diretório`|Testes dos arquivos fonte|
|.class|`Arquivo`|Arquivo gerado por IDE (Eclipse)|
|.project|`Arquivo`|Arquivo gerado por IDE (Eclipse)|
|.build.ajproperties|`Arquivo`|Arquivo gerado por IDE (Eclipse)|
|.manifest.mf|`Arquivo`|Arquivo responsável por gerar .jar (útil para releases)|

### /src/executionFlow
|        Nome        |Tipo|Descrição|
|----------------|-------------------------------|-----------------------------|
|core|`Diretório`|Classes responsáveis por percorrer e registrar o caminho de execução de um método|
|exporter|`Diretório`|Classes responsáveis pela exportação dos test paths gerados|
|info|`Diretório`| Classes que manipulam métodos e classes  |
|runtime|`Diretório`|Classe e aspecto que coletam os dados de um método em tempo de execução|
|ExecutionFlow.java|`Arquivo`|Classe principal - responsável pela comunicação com todas as demais classes|

### /tests
Contém alguns testes relativos ao pacote `executionFlow.core` sem usar a coleta de dados pelos aspectos (sera simulada essa coleta). Exemplos de testes mais complexos podem ser encontrados na pasta [examples](https://github.com/williamniemiec/ExecutionFlow/tree/master/examples), onde a coleta será feita pelos aspectos.

|        Nome        |Tipo|Descrição|
|----------------|-------------------------------|-----------------------------|
| executionFlow|`Diretório`|Testes relacionados ao pacote `executionFlow.core`|
|math|`Diretório`| Classes criadas para executar os [testes relativos ao pacote `executionFlow.core`](https://github.com/williamniemiec/ExecutionFlow/tree/master/tests/executionFlow/core). Essas classes só foram criadas para testar as classes da aplicação, e não fazem parte da aplicação|

### /tests/executionFlow/core
|        Nome        |Tipo|Descrição|
|----------------|-------------------------------|-----------------------------|
| files|`Diretório`|Contém códigos em java que são utilizados para testar a classe [FileParser](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/core/FileParser.java)|
|ExecutionFlowTest.java|`Arquivo`| Contém testes JUnit que utilizam as classes do diretório [math](https://github.com/williamniemiec/ExecutionFlow/tree/master/tests/math). Utilizado para testar se as classes do pacote `executionFlow.core` estão computando o test path corretamente caso os dados dos métodos sejam coletados corretamente.|
| FileParserTest.java|`Arquivo`|Testes relativos a classe [FileParser](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/core/FileParser.java)|
| JDBTest.java|`Arquivo`|Testes relativos a classe [JDB](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/core/JDB.java)|
| JDBWithFileManagerTest.java|`Arquivo`|Testa o funcionamento da classe [JDB](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/core/JDB.java) com a classe [FileManager](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/core/FileManager.java)|


### /examples
|        Nome        |Tipo|Descrição|
|----------------|-------------------------------|-----------------------------|
| againstRequirements	|`Diretório`	| Testes que não funcionavam na primeira versão da aplicação|
| controlFlow 			|`Diretório`	|Testes relacionados ao fluxo de controle (if, if-else, try-catch,...)|
| testClasses 			|`Diretório`	|Classes criadas para a execução dos testes criados|
| ComplexTests.java 	|`Arquivo`      |Testes mais sofisticados, como testes realizados dentro de laços |
| JUnitSimulation.java 	|`Arquivo`		|Testes relacionados ao funcionamento da aplicação com testes feitos com o JUnit|
| MultipleTestPaths.java |`Arquivo`     |Testa a aplicação quando há vários test paths em um único método de teste|
| SimpleTest.java 		|`Arquivo`      |Teste simples com apenas 1 método de teste (usado para o exemplo da página inicial)|
