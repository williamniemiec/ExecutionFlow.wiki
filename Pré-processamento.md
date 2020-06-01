# Pré-processamento
Sempre antes de computar o test path via depuração é necessário fazer um pré-processamentos do arquivo contendo o método de teste e do arquivo contendo o método a ser testado. Isso é necessário para computar com maior precisão o test path, evitando que linhas sejam omitidas. Veja [aqui](https://github.com/williamniemiec/ExecutionFlow/wiki/Como-%C3%A9-computado-o-test-path#jdb) como o test path ficaria sem esse pré-processamento.

## Pré-processamento do arquivo contendo o método que será gerado o test path
O pré-processamento dos arquivos contendo a classe de teste é bem simples: simplesmente é adicionado a anotação [`@_SkipMethod`](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/runtime/_SkipMethod.java) ao lado de cada anotação `@Test`. Isso é feito para desativar os coletores durante a execução do [JDB](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/core/JDB.java). Se isso não é feito, os coletores irão coletar os métodos durante a execução do JDB e, no final, irá chamar JDB novamente, entrando em uma recursão possivelmente infinita.

##### Método de teste - antes pré-processamento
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

##### Método de teste - após pré-processamento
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

<b>OBS:</b> O arquivo do método de teste acima pode ser encontrado [aqui](https://github.com/williamniemiec/ExecutionFlow/blob/master/examples/controlFlow/ControlFlowTest.java).

## Pré-processamento do arquivo contendo o método de teste contendo o arquivo que será gerado o test path
Para cada trecho de código que é omitido na compilação é adicionado uma instrução de atribuição de variável (com exceção do `break` e `continue`). Desta forma, no lugar da instrução omitida será posta essa instrução adicionada, e, assim, o test path não é prejudicado. Essa adição é feita pela classe [MethodFileParser](https://github.com/williamniemiec/ExecutionFlow/tree/master/src/executionFlow/core/file/parser/MethodFileParser.java). Os trechos de código que são omitidos na compilação são:

<ul>
	<li>Try</li>
	<li>Finally</li>
	<li>Continue</li>
	<li>Break</li>
	<li>Else</li>
	<li>Do while</li>
	<li>Switch</li>
	<li>Declaração de variável sem inicialização</li>
</ul>

Ou seja, em todos os locais do código que conter um desses itens terá a adição de uma instrução de atribuição de variável para compensar tal omissão. 

##### Método a ser gerado test path - antes pré-processamento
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
		} else {
			response = "Number "+num;
		}
		
		return response;
	}
...
</code></pre>

##### Método a ser gerado test path - após pré-processamento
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

> &#x5f;MD5(tempo_agora + (Math.random() &#42; 9999 + 1))

Ou seja, é pego o tempo atual + número randômico entre 1 e 9999 (não incluindo), criptografa ele utilizando [MD5](https://en.wikipedia.org/wiki/MD5) e adiciona um underscore no início (já que MD5 pode gerar nomes que começam com números, e variáveis não podem começar com números). Isso tudo é feito para evitar conflitos com nomes de variáveis já declaradas. Se fosse usado, por exemplo, uma variável com nome 'x' e já existisse outra variável declarada com esse nome, isso comprometeria o código. É possível ver mais exemplos de arquivos que passaram pelo pré-processamento [aqui](https://github.com/williamniemiec/ExecutionFlow/tree/master/tests/executionFlow/core/file/parser/files) (arquivos que terminam com &#x5f;parsed.java são os arquivos fonte após ter passado pelo pré-processamento).

A exceção são as keywords `break` e `continue`, as quais, por questão de performance, adicionam uma instrução if + chamada de uma função que retorne true. Para exemplificar:

<code>

	...
	if (i < 0)
		break;
	i--;
	...
</code>

Ao realizar o pré-processamento, será adicionada a seguinte instrução:

> if (Boolean.parseBoolean("True")) { &lt;line&gt; }.

<code>

	...
	if (i < 0)
		if (Boolean.parseBoolean("True")) { break; }
	i--;
	...
</code>

A função `Boolean.parseBoolean("True")` retorna true. Poderia ser qualquer outra função que retornasse true. O importante é ser uma função. Se substituirmos o código acima por um if mais simples, como `if (true) ...` o compilador irá otimizar esse código, e o if deixará de existir após a compilação.

<b>OBS:</b> O código acima foi retirado [daqui](https://github.com/williamniemiec/ExecutionFlow/blob/master/tests/executionFlow/core/file/parser/files/test_doWhile.java).

<b>OBS:</b> Durante o pré-processamento o arquivo processado sobrescreve o arquivo original. Para evitar a perda definitiva, antes do pré-processamento o arquivo é salvo com a extensão `.original.java`. Após o término do processamento e da compilação, o arquivo original é restaurado. Caso a restauração não seja feita, veja [aqui](https://github.com/williamniemiec/ExecutionFlow/wiki/Solu%C3%A7%C3%A3o-de-problemas#arquivo-fonte-comprometido) como restaurar o arquivo original.