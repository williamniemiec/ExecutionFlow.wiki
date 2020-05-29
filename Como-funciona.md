# Como funciona?

### Etapa 1
Ao executar um teste JUnit, o aspecto TestMethodCollector irá pegar a assinatura do método de teste. Após isso, se o método que será testado não for estático, o aspecto ConstructorCollector irá pegar os dados do construtor desse método (informações sobre os parâmetros dele). Depois, o aspecto MethodCollector fará a coleta dos métodos que o método de teste testa e as informações de seus parâmetros. Por fim, é verificado se o método tem um construtor, isto é, se ele é não estático. Se ele tiver, será armazenado no [CollectorInfo](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/info/CollectorInfo.java) o método com seu construtor. Se ele não tiver construtor, será armazenado no CollectorInfo apenas esse método. Esses métodos serão agrupadas de acordo com o número da linha em que o ele é invocado. Por exemplo, se um método for invocado na linha x e estiver em um loop, ele será invocado x vezes e suponha que ele seja invocado novamente fora do loop na linha y. Será armazenado uma lista com todas as invocações desse método feitas a partir da linha x e sua invocação na linha y. Isso permite que sejam coletados métodos que são invocados várias vezes em um método de teste, além de possibilitar o agrupamento de todos os test paths gerados por um método em um método de teste.  Também é coletado a ordem do método, sendo util para métodos encadeados na mesma linha. A ordem de um método é quantos métodos são chamados antes dele.

#### Exemplo (retirado [desse código](https://github.com/williamniemiec/ExecutionFlow/blob/master/examples/chainedCalls/ChainedMethods.java))
> c.sum(10).mult(10).div(10);

|	Nome do método 	| 	Ordem 	|
|-------------------|-----------|
|		sum 		|	  0		|
|		mult 		|	  1		|
|		div 		|	  2		|


### Etapa 2
Após o término de um método de teste é executado, pelo aspecto TestMethodCollector, a classe ExecutionFlow, passando os dados coletados para ela. É essa classe que será a responsável por gerar e exportar o test path. Antes de computar o test path deve ser feito um [pré-processamento](https://github.com/williamniemiec/ExecutionFlow/wiki/Pr%C3%A9-processamento) no arquivo contendo o método a ser computado o test path. Esse pré-processamento consiste em dois procedimentos:

- Procedimento 1: Pré-processamento do arquivo contendo o método que será gerado o test path
- Procedimento 2: Pré-processamento do arquivo contendo o método de teste contendo o arquivo que será gerado o test path

Veja como é feito ambos os procedimentos [aqui](https://github.com/williamniemiec/ExecutionFlow/wiki/Pr%C3%A9-processamento).

Por fim, após terminado o pré-processamento, os arquivo são compilados e está tudo pronto para ser computado o test path.

### Etapa 3
Com o arquivo processado compilado, basta computar o test path a partir dele. Para isso, será usada a classe [JDB](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/core/JDB.java) do pacote `executionFlow.core`. Nessa classe será posto um breakpoint na chamada para esse método e será executado o debug. Ao atingir o breakpoint, será executado o comando `Step into` e, enquanto estiver no método, `Step over`. A cada `Step over` será pego a linha que está sendo executada. Ao retornar do método, será dado o comando `Cont`. Se atingir o breakpoint novamente (método está sendo chamado em uma iteração), repete os passos acima; senão, retorna as linhas executadas (test path(s)).

<b>OBS:</b> É adicionado um breakpoint na última linha pertencente ao método de teste (linha contendo '}'). Isso é feito para que o JDB saiba quando chegou ao fim do método e que pode parar a depuração.

### Etapa 4
Após ser gerado o test path de todos os métodos coletados no método de teste, a classe ExecutionFlow irá exportar os dados salvos. Essa exportação será feita de acordo com o que estiver definido na variável `exporter` da classe ExecutionFlow (o valor dessa variável depende de qual versão você está utilizando - `ExecutionFlow_ConsoleExporter` ou `ExecutionFlow_FileExporter`). Caso você use a versão `ExecutionFlow_FileExporter`, os arquivos serão gerados no diretório "testPaths".

### Exemplo - [ControlFlowTest](https://github.com/williamniemiec/ExecutionFlow/blob/master/examples/controlFlow/ControlFlowTest.java)
Exemplo usando um teste apenas para simplificar, sendo que `exporter` é `consoleExporter`:
<pre><code>	
...
@Test
public void ifElseTest3() 
{
	TestClass_ControlFlow tccf = new TestClass_ControlFlow();
	String result = tccf.ifElseMethod(2);
	String expectedResult = "Number 2";
	
	assertEquals(expectedResult, result);
}
...
</code></pre>

#### Saída
<pre><code>	
---------------------------------------------------------------------
                                EXPORT                               
---------------------------------------------------------------------
controlFlow.ControlFlowTest.ifElseTest3()
controlFlow.TestClass_ControlFlow.ifElseMethod(int)
[25, 29, 31, 33, 35, 36, 39]

</code></pre>

#### O que foi feito?
1) O aspecto TestMethodColletor pega a assinatura do metodo de teste (nesse caso, `controlFlow.ControlFlowTest.ifElseTest3()`)

2) Como o método a ser testado não é estático, o aspecto ConstructorCollector irá pegar as informações sobre o construtor do método que está sendo testado (ele irá armazenar informações dos parâmetros). Nesse caso, ele irá armazenar o tipo dos parâmetros (null) e o valor deles (null). Esses dados são coletados pensando em uma futura necessidade, caso o método usado para computar o test path mude.

3) O aspecto MethodCollector fará a coleta das informações relevantes do método testado. Semelhante a coleta do construtor, será pego os tipos dos parâmetors (int), o valor deles (2) e o tipo de retorno do método (String). Além disso, para a futura utilização do [JDB](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/core/JDB.java) será armazenado o número da linha em que o método é invocado.

4) Terminado o método de teste `ifElseTest3()` o aspecto TestMethodColletor irá chamar o método `execute()` da classe ExecutionFlow e logo em seguida o método export da mesma.

5) A classe ExecutionFlow irá, para cada método coletado no método de teste, calcular o test path do método. Para cada método coletado, é feito o pré-processamento dos arquivos contendo o método e o método de teste (<b>6)</b>), compila-os (<b>7)</b>), computa o test path através da depuração do código (usando a classe [JDB](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/core/JDB.java) do pacote `executionFlow.core`)(<b>8)</b>) e no final exporta todos os test paths computados(<b>10)</b>). Vale ressaltar que o pré-processamento e a compilação são feitos através da classe [FileManager](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/core/file/FileManager.java).

6) Será feito o pré-processamento da classe do método a ser computado o test path (no caso, a classe TestClass) e do método de teste (classe ControlFlowTest). Antes de começar esse processo, é feita uma cópia dos arquivos fonte originais, para posterior restauração (já que durante o processo os arquivos fonte são sobrescritos). Após realizado o pré-processamento (veja [aqui](https://github.com/williamniemiec/ExecutionFlow/wiki/Pr%C3%A9-processamento) como ele é feito), os arquivos ficarão assim:

##### Arquivo do método

<pre><code>	
public class TestClass_ControlFlow 
{
	public String ifElseMethod(int num)
	{
		if (num < 0) {
			return "";
		}
		
		String response = "";
		
		if (num == 0) {
			response = "Number zero";
		} else if (num == 1) {
			response = "Number one";
		} else {int _8f3728f8e712564b0f64928d936479a9=0;
			response = "Number "+num;
		}
		
		return response;
	}
...
</code></pre>

##### Arquivo do método de teste
<pre><code>	
...
@Test @executionFlow.runtime._SkipMethod
public void ifElseTest3() 
{
	TestClass_ControlFlow tccf = new TestClass_ControlFlow();
	String result = tccf.ifElseMethod(2);
	String expectedResult = "Number 2";
	
	assertEquals(expectedResult, result);
}
...
</code></pre>


7) É feito a compilação do código processado através da classe [FileCompiler](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/core/file/FileCompiler.java). Após o término da compilação, o arquivo fonte original é restaurado.

8) De posse do arquivo processado, a classe ExecutionFlow irá usar a classe JDB para computar o test path. Nessa classe será posto um breakpoint na chamada para esse método (no método de teste) e será executado o debug. Ao atingir o breakpoint, será executado o comando `Step into` e, enquanto estiver no método, `Step over`. A cada `Step over` será pego a linha que está sendo executada. Ao retornar do método, será dado o comando `Cont`. Se atingir o mesmo breakpoint novamente (método está sendo chamado em uma iteração), repete os passos acima; senão, retorna as linhas executadas (test path(s)).

9) A classe ExecutionFlow irá armazenar o test path com seu respectivo método, e irá verificar se há mais métodos a serem processados. Se houver, volta para o passo 6.

10) Calculado o test path de todos os métodos, será chamado o método `export()` (feita no passo 4). Esse método chamará o método `export()` da variável exporter e seu comportamento dependerá de qual classe que implementa a interface ExporterExecutionFlow estiver nessa variável. Como nesse caso é a [ConsoleExporter](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/exporter/ConsoleExporter.java), o resultado será exibido no console.