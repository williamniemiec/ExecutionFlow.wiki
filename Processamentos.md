# Processamento

## <a name="pre-proc-test-method"></a> Pré-processamento do método de teste
Antes de realizar qualquer processamento é necessário processar o arquivo contendo o método de teste. Nesse processamento, será feito duas coisas:
<ul>
	<li>Adicionar cláusulas try-catch para cada assert, a fim de evitar que a execução do método pare caso algum assert falhe</li>
	<li>Converter métodos de teste JUnit 5 em JUnit 4*</li>
</ul>

Veja exemplos de arquivos que passaram pelo pré-processamento [aqui](https://github.com/williamniemiec/ExecutionFlow/tree/master/test/executionFlow/io/processor/files/PreTestMethodFileProcessorTest).

\* : Isso é feito pois a aplicação não é compatível de forma nativa com o JUnit 5. Isso porque houve problemas na utilização da [API do JUnit 5](https://junit.org/junit5/docs/current/user-guide/#running-tests-console-launcher) durante a execução da aplicação. Portanto, o que é feito é converter testes JUnit 5 em JUni4 para que a aplicação execute os testes JUnit 5 com a API do JUnit 4.

## <a name="proc-test-method"></a> Processamento do método de teste
Com o método de teste resultante do pré-processamento, é realizado um novo processamento no método de teste, mas dessa será feito:

* Adição da anotação [@executionFlow.runtime._SkipInvoked](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/runtime/_SkipInvoked.java) para desabilitar os aspectos [ConstructorCollector](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/runtime/collector/ConstructorCollector.aj), [MethodCollector](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/runtime/collector/MethodCollector.aj) e [TestMethodCollector](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/runtime/collector/TestMethodCollector.aj)</li>
* Remoção de instruções 'print', pois estas causam interferencia no funcionamento do JDB</li>


Veja exemplos de arquivos que passaram por esse processamento [aqui](https://github.com/williamniemiec/ExecutionFlow/tree/master/test/executionFlow/io/processor/files/TestMethodFileProcessorTest).

## <a name="proc-method-constructor"></a> Processamento do método / construtor
O processamento do arquivo do método / construtor é feito em 2 etapas:

* Etapa 1 - processamento para quebrar linhas contendo cláusula + corpo na mesma linha
* Etapa 2 - processamento para evitar omissão de linhas ao computar o test path

### <a name="proc-method-constructor-1"></a> Etapa 1 - processamento para quebrar linhas contendo cláusula + corpo na mesma linha

Nessa etapa é quebrado todas as linhas que contenham uma cláusula (if, else, try, catch...) e seu corpo (conteúdo da cláusula) na mesma linha. Por exemplo, considere o código abaixo.

![if-else-same-line](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/processing/if-else-same-line.png?raw=true)

Após o processamento, o código ficará assim:

![if-else-same-line_processed](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/processing/if-else-same-line_processed.png)

Isso é feito para obter maior precisão no test path, pois sem ele não teria como saber exatamente o que foi executado. Além disso, sempre a chave fechada (`}`) ficará isolada em uma linha (com exceção da estrutura try-catch). Por exemplo, considere o código abaixo:

<pre>
if (num == 0) {
	response = "Number zero";
} else if (num == 1) {
	response = "Number one";
} else {
	response = "Number "+num;
}
</pre>

Após o processamento ele ficará assim:

<pre>
if (num == 0) {
	response = "Number zero";
} 
else if (num == 1) {
	response = "Number one";
} 
else {
	response = "Number "+num;
}
</pre>

### <a name="proc-method-constructor-2"></a> Etapa 2 - processamento para evitar omissão de linhas ao computar o test path

Se o JDB for executado sem nenhum tratamento, existirão várias omissões de linhas executadas. Isso ocorre porque o JDB executa o código compilado do arquivo fonte, e o compilador realiza diversas otimizações na hora de compilar. O problema é que essas otimizações eliminam certas partes do código que são uteis para o JDB ([veja mais](https://github.com/williamniemiec/ExecutionFlow/wiki/Como-%C3%A9-computado-o-test-path#jdb)). A fim de burlar esse problema, é adicionada instruções nessas partes do código, pois dessa forma essas novas instruções ficarão no lugar daquelas que foram eliminadas, evitando a omissão destas linhas. No processamento são feitos os seguintes tratamentos:

* Tratamento de instruções `print` \*
* Tratamento de declarações de métodos e construtores: 
* Tratamento de clausulas `if-else` e `else`
* Tratamento de clausulas `try`, `catch` e `finally`
* Tratamento de comandos `continue` e `break`
* Tratamento de clausulas `do-while`
* Tratamento da cláusula `switch`
* Tratamento de declarações de variáveis não inicializadas

\* : Nesse caso, ao invés de adicionar uma instrução, é feita a substituição de todas as instruções 'print' por `Boolean.parseBoolean("True")`, visto que print's interferem no funcionamento do JDB.


#### Exemplo - [ControlFlowTest](https://github.com/williamniemiec/ExecutionFlow/blob/master/examples/examples/controlFlow/ControlFlowTest.java)
Exemplo usando um teste apenas para simplificar, sendo que `exporter` é `consoleExporter`:

##### Método de teste
<pre>	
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
</pre>

##### Método a ser gerado test path - antes processamento
<pre>	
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
		} else {
			response = "Number "+num;
		}
		
		return response;
	}
...
</pre>

##### Método a ser gerado test path - após processamento
<pre>	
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
</pre>

##### Saída
<pre>	
---------------------------------------------------------------------
                                EXPORT                               
---------------------------------------------------------------------
controlFlow.ControlFlowTest.ifElseTest3()
controlFlow.TestClass_ControlFlow.ifElseMethod(int)
[25, 29, 31, 33, 35, 36, 39]
</pre>

O nome da variável usada na instrução adicionada é gerado da seguinte forma:

> &#x5f;MD5(tempo_agora + (Math.random() &#42; 9999 + 1))

Ou seja, é pego o tempo atual + número randômico entre 1 e 9999 (não incluindo), criptografa ele utilizando [MD5](https://en.wikipedia.org/wiki/MD5) e adiciona um underscore no início (já que MD5 pode gerar nomes que começam com números, e variáveis não podem começar com números). Isso tudo é feito para evitar conflitos com nomes de variáveis já declaradas. Se fosse usado, por exemplo, uma variável com nome 'x' e já existisse outra variável declarada com esse nome, isso comprometeria o código.

<b>OBS:</b> Os casos em que há comandos `continue` e `break` são tratados diferente, por questões de eficiência. O tratamento consiste em colocar esses métodos dentro de um if que sempre é true, sendo que a condição desse if é uma chamada para uma função que sempre retorna `true`. Considere o exemplo abaixo:

#### Antes processamento
<pre>
	...
	int i = 0;
	while (true) {
		i++;
		if (i == 10)
			break;
	}
	...
</pre>

#### Após processamento
<pre>
	...
	int i = 0;
	while (true) {
		i++;
		if (i == 10)
			if (Boolean.parseBoolean("True")) {break;}
	}
	...
</pre>

<b>OBS:</b> Não é possível colocar um booleano direto no if (como 'if(true)'), pois o compilador irá otimizar e remover essa condição.

Veja mais exemplos de arquivos que passaram por esse processamento [aqui](https://github.com/williamniemiec/ExecutionFlow/tree/master/test/executionFlow/io/processor/files/InvokedFileProcessorTest).

<b>OBS:</b> Durante o processamento o arquivo processado sobrescreve o arquivo original. Para evitar a perda definitiva, antes do processamento é salvo um backup do arquivo. Após o término do processamento e da compilação, o arquivo original é restaurado. Caso a restauração não seja feita, veja [aqui](https://github.com/williamniemiec/ExecutionFlow/wiki/Solu%C3%A7%C3%A3o-de-problemas#restoring-src-invoked) como restaurar o arquivo original.


## <a name='compilation'></a> Compilação
A compilação dos arquivos é feita utilizando o [AJC](https://www.eclipse.org/aspectj/doc/next/devguide/ajc-ref.html) através da classe [FileCompiler](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/io/FileCompiler.java). É usado esse compilador pois ele é compatível com a compilação de aspectos.