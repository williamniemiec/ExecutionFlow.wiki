# Como funciona?

### Etapa 1
Ao executar um teste JUnit, o aspecto TestMethodCollector irá pegar a assinatura do método de teste. Após isso, se o método que será testado não for estático, o aspecto ConstructorCollector irá pegar os dados do construtor desse método (informações sobre os parâmetros dele). Depois, o aspecto MethodCollector fará a coleta dos métodos que o método de teste testa e as informações de seus parâmetros. Por fim, é verificado se o método tem um construtor, isto é, se ele é não estático. Se ele tiver, será armazenado no [CollectorInfo](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/info/CollectorInfo.java) o método com seu construtor. Se ele não tiver construtor, será armazenado no CollectorInfo apenas esse método. Esses métodos serão agrupadas de acordo com o número da linha em que o ele é invocado. Por exemplo, se um método for invocado na linha x e estiver em um loop, ele será invocado x vezes e suponha que ele seja invocado novamente fora do loop na linha y. Será armazenado uma lista com todas as invocações desse método feitas a partir da linha x e sua invocação na linha y. Isso permite que sejam coletados métodos que são invocados várias vezes em um método de teste, além de possibilitar o agrupamento de todos os test paths gerados por um método em um método de teste. 

### Etapa 2
Após o término de um método de teste é executado, pelo aspecto TestMethodCollector, a classe ExecutionFlow, passando os dados coletados para ela. É essa classe que será a responsável por gerar o test path. Para isso, ela utilizará a classe [JDB](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/core/JDB.java) do pacote `executionFlow.core`. Nessa classe será posto um breakpoint na chamada para esse método e será executado o debug. Ao atingir o breakpoint, será executado o comando `Step into` e, enquanto estiver no método, `Step over`. A cada `Step over` será pego a linha que está sendo executada. Ao retornar do método, será dado o comando `Cont`. Se atingir o breakpoint novamente (método está sendo chamado em uma iteração), repete os passos acima; senão, retorna as linhas executadas (test path(s)).

### Etapa 3
Após ser gerado o test path de todos os métodos coletados no método de teste, a classe ExecutionFlow irá exportar os dados salvos. Essa exportação será feita de acordo com o que estiver definido na variável `exporter` da classe ExecutionFlow (o valor dessa variável depende de qual versão você está utilizando - `ExecutionFlow_ConsoleExporter` ou `ExecutionFlow_FileExporter`). Caso vocÊ use a versão `ExecutionFlow_FileExporter`, os arquivos serão gerados no diretório "testPaths".

### Exemplo - [SimpleTest](https://github.com/williamniemiec/ExecutionFlow/blob/master/examples/SimpleTest.java)
Exemplo com um teste apenas para simplificar, sendo que exporter é consoleExporter:
<pre><code>	
public class SimpleTest 
{
	@Test
	public void testFactorial() 
	{
		int num = 4;
		long expectedResult = 24;
		
		TestClass tc = new TestClass(4);
		long res = tc.factorial(num);
		
		assertEquals(expectedResult, res);
	}
}	
</code></pre>

#### Saída
<pre><code>	
---------------------------------------------------------------------
                EXPORT                               
---------------------------------------------------------------------
SimpleTest.testFactorial()
testClasses.TestClass.factorial(int)
[88, 90, 91, 90, 91, 90, 91, 90, 91, 90, 94]	
</code></pre>

#### O que foi feito?
1) O aspecto TestMethodColletor pega a assinatura do metodo de teste (nesse caso, `executionFlow.runtime.SimpleTest.testFactorial()`)
2) Como o método a ser testado não é estático, o aspecto ConstructorCollector irá pegar as informações sobre o construtor do método que está sendo testado (ele irá armazenar informações dos parâmetros). Nesse caso, ele irá armazenar o tipo dos parâmetros (int) e o valor deles (4). Esses dados são coletados pensando em uma futura necessidade, caso o método usado para computar o test path mude.
3) O aspecto MethodCollector fará a coleta das informações relevantes do método testado. Semelhante a coleta do construtor, será pego os tipos dos parâmetors (int), o valor deles (4) e o tipo de retorno do método (long). Além disso, para a futura utilização do [JDB](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/core/JDB.java) será armazenado o número da linha em que o método é invocado.
4) Terminado o método de teste `testFactorial()` o aspecto TestMethodColletor irá chamar o método `execute()` da classe ExecutionFlow e logo em seguida o método export da mesma.
5) A classe ExecutionFlow irá, para cada método coletado no método de teste, calcular o test path do método. Para isso, irá utilizar a classe [JDB](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/core/JDB.java) do pacote `executionFlow.core`.
6) Nessa classe será posto um breakpoint na chamada para esse método (no método de teste) e será executado o debug. Ao atingir o breakpoint, será executado o comando `Step into` e, enquanto estiver no método, `Step over`. A cada `Step over` será pego a linha que está sendo executada. Ao retornar do método, será dado o comando `Cont`. Se atingir o breakpoint novamente (método está sendo chamado em uma iteração), repete os passos acima; senão, retorna as linhas executadas (test path(s)).
7) A classe ExecutionFlow irá armazenar o test path com seu respectivo método, e irá verificar se há mais métodos a serem processados. Se houver, volta para o passo 5.
8) Calculado o test path de todos os métodos, será chamado o método `export()` (feita no passo 4). Esse método chamará o método `export()` da variável exporter e seu comportamento dependerá de qual classe que implementa a interface ExporterExecutionFlow estiver nessa variável. Como nesse caso é a [ConsoleExporter](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/exporter/ConsoleExporter.java), o resultado será exibido no console.