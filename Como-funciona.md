# Como funciona?

### Etapa 1
Ao executar um teste JUnit, o aspecto TestMethodCollector irá pegar a assinatura do método de teste. Após isso, se o método que será testado não for estático, o aspecto ConstructorCollector irá pegar os dados do construtor desse método (informações sobre os parâmetros dele). Depois, o aspecto MethodCollector fará a coleta dos métodos que o método de teste testa e as informações de seus parâmetros. Por fim, é verificado se o método tem um construtor, isto é, se ele é não estático. Se ele tiver, será armazenado no [CollectorInfo](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/info/CollectorInfo.java) o método com seu construtor. Se ele não tiver construtor, será armazenado no CollectorInfo apenas esse método. Esses métodos serão agrupadas de acordo com o número da linha em que o ele é invocado. Por exemplo, se um método for invocado na linha x e estiver em um loop, ele será invocado x vezes e suponha que ele seja invocado novamente fora do loop na linha y. Será armazenado uma lista com todas as invocações desse método feitas a partir da linha x e sua invocação na linha y. Isso permite que sejam coletados métodos que são invocados várias vezes em um método de teste, além de possibilitar o agrupamento de todos os test paths gerados por um método em um método de teste. 

### Etapa 2
Após o término de um método de teste é executado, pelo aspecto TestMethodCollector, a classe ExecutionFlow, passando os dados coletados para ela. É essa classe que será a responsável por gerar o test path. Antes de computar o test path deve ser feito um pré-processamento no arquivo contendo o método a ser computado o test path. Esse pré-processamento consiste em adicionar uma instrução de atribuição de variável (como 'int x = 0;') em cada parte do código que não existe ao converter o código para bytecode. Mais especificamente, as instruções abaixo contém partes que são 'omitidas' ao compilar o código:

- Try
- Finally
- Else
- Switch
- Do while

Códigos que utilizam alguma das estruturas citadas, ao serem convertidas para bytecode, acabam sendo escritas de uma maneira diferente. Isso não prejudica o que o código faz, mas, como essa aplicação consiste em exibir as linhas que um método executou, essa omissão acaba prejudicando o cálculo do test path. Para burlar esse problema, percebeu-se que ao adicionar algumas instruções (como a atribuição de variável) a omissão é compensada por essas instruções adicionadas, não prejudicando a computação do test path.
Por fim, após terminado o pré-processamento, o arquivo é compilado e está pronto para ser gerado o test path.

<b>OBS:</b> Durante o pré-processamento o arquivo processado sobrescreve o arquivo original. Para evitar a perda definitiva, antes do pré-processamento o arquivo é salvo com a extensão `.original.java`. Após o término do processamento e da compilação, o arquivo original é restaurado.


### Etapa 3
Com o arquivo processado compilado, basta computar o test path a partir dele. Para isso, será usada a classe [JDB](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/core/JDB.java) do pacote `executionFlow.core`. Nessa classe será posto um breakpoint na chamada para esse método e será executado o debug. Ao atingir o breakpoint, será executado o comando `Step into` e, enquanto estiver no método, `Step over`. A cada `Step over` será pego a linha que está sendo executada. Ao retornar do método, será dado o comando `Cont`. Se atingir o breakpoint novamente (método está sendo chamado em uma iteração), repete os passos acima; senão, retorna as linhas executadas (test path(s)).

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
[11, 15, 17, 19, 21, 22, 25]

</code></pre>

#### O que foi feito?
1) O aspecto TestMethodColletor pega a assinatura do metodo de teste (nesse caso, `controlFlow.ControlFlowTest.ifElseTest3()`)

2) Como o método a ser testado não é estático, o aspecto ConstructorCollector irá pegar as informações sobre o construtor do método que está sendo testado (ele irá armazenar informações dos parâmetros). Nesse caso, ele irá armazenar o tipo dos parâmetros (null) e o valor deles (null). Esses dados são coletados pensando em uma futura necessidade, caso o método usado para computar o test path mude.

3) O aspecto MethodCollector fará a coleta das informações relevantes do método testado. Semelhante a coleta do construtor, será pego os tipos dos parâmetors (int), o valor deles (2) e o tipo de retorno do método (String). Além disso, para a futura utilização do [JDB](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/core/JDB.java) será armazenado o número da linha em que o método é invocado.

4) Terminado o método de teste `ifElseTest3()` o aspecto TestMethodColletor irá chamar o método `execute()` da classe ExecutionFlow e logo em seguida o método export da mesma.

5) A classe ExecutionFlow irá, para cada método coletado no método de teste, calcular o test path do método. Para isso, irá utilizar a classe [JDB](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/core/JDB.java) do pacote `executionFlow.core`. 

6) Será feito o pré-processamento da classe do método a ser computado o test path (no caso, a classe TestClass). Antes de começar esse processo, é feita uma cópia do arquivo fonte original, para posterior restauração (já que durante o processo o arquivo fonte será sobresceiro). Nesse processamento, feito pela classe [TestParser](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/core/TestParser.java), será adicionado instruções de atribuição de variável para cada parte do código da classe [TestClass](https://github.com/williamniemiec/ExecutionFlow/blob/master/examples/testClasses/TestClass.java) que é omitida ao converter o código para bytecode. Nesse exemplo, o código após o processamento ficaria assim:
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

Como o método else é um método que terá partes omitidas na conversão para bytecode (mais especificamente no local onde aparece a keyword `else`) foi adicionado uma instrução de atribuição de variável. O nome estranho se deve ao fato de ter sido gerado da seguinte forma:

> &#x5f;MD5(tempo_agora)

Ou seja, é pego o tempo atual, criptografa ele utilizando [MD5](https://en.wikipedia.org/wiki/MD5) e adiciona um underscore no início (já que MD5 pode gerar nomes que começam com números, e variáveis não podem começar com números). Isso tudo é feito para evitar conflitos com nomes de variáveis já declaradas. Se fosse usado, por exemplo, uma variável com nome 'x' e já existisse outra variável declarada com esse nome, isso comprometeria o código. É possível ver mais exemplos de arquivos que passaram pelo pré-processamento [aqui](https://github.com/williamniemiec/ExecutionFlow/tree/master/tests/executionFlow/core/files) (arquivos que terminam com &#x5f;parsed.java são os arquivos fonte após ter passado pelo pré-processamento).

7) É feito a compilação do código processado através da classe [FileCompiler](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/core/FileCompiler.java). Após o término da compilação, o arquivo fonte original é restaurado.

8) De posse do arquivo processado, a classe ExecutionFlow irá usar a classe JDB para computar o test path. Nessa classe será posto um breakpoint na chamada para esse método (no método de teste) e será executado o debug. Ao atingir o breakpoint, será executado o comando `Step into` e, enquanto estiver no método, `Step over`. A cada `Step over` será pego a linha que está sendo executada. Ao retornar do método, será dado o comando `Cont`. Se atingir o breakpoint novamente (método está sendo chamado em uma iteração), repete os passos acima; senão, retorna as linhas executadas (test path(s)).

9) A classe ExecutionFlow irá armazenar o test path com seu respectivo método, e irá verificar se há mais métodos a serem processados. Se houver, volta para o passo 5.

10) Calculado o test path de todos os métodos, será chamado o método `export()` (feita no passo 4). Esse método chamará o método `export()` da variável exporter e seu comportamento dependerá de qual classe que implementa a interface ExporterExecutionFlow estiver nessa variável. Como nesse caso é a [ConsoleExporter](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/exporter/ConsoleExporter.java), o resultado será exibido no console.