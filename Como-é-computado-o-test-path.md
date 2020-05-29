# Como é computado o test path?
Infelizmente, não consegui desenvolver um método que compute com 100% de precisão o test path. A abordagem utilizada não computa test paths errados, mas omite algumas linhas que deveriam aparecer. Essas omissões ocorrem com maior frequência em switches, if-else's e try-catches. Além disso, a aplicação não considera linhas em que são declarados variáveis sem inicializá-las.
Para a computação do test path é utilizada a análise do código via debug ([classe JDB](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/core/JDB.java)). Essa técnica basicamente consiste em adicionar um breakpoint na linha de invocação do método em que se deseja obter o test path, realizar um `step into` e, enquanto estiver dentro do método, realizar `step over`, coletando a linha executada após cada `step over`. Quando sair do método, é executado `cont` para abranger métodos que são invocados dentro de um laço de repetição. Se for atingido outro breakpoint, executa os procedimentos acima novamente (significa que método está em um laço de repetição e está em uma nova iteração); senão, encerra o JDB retornando o(s) test path(s) gerado(s).

Anteriormente, o test path era calculado via análise do bytecode da classe ([classe CheapCoverage](https://github.com/williamniemiec/ExecutionFlow/blob/core_asm/src/executionFlow/core/CheapCoverage.java)). Essa técnica analisava o bytecode da classe e simulava a execução da classe invocando os métodos coletados pelos aspectos e, para cada linha desses métodos executada, esta será salva em uma lista. Após o término da execução, estaria gerado o test path do método, bastando salvá-lo e executar os mesmos procedimentos para o próximo método (se houver). Essa abordagem está disponível no branch [core_asm](https://github.com/williamniemiec/ExecutionFlow/tree/core_asm) e não é mais utilizada pois omitia muitas linhas no test path. Porém, vale ressaltar que esta é muito mais rápida que a técnica de debug. A imagem abaixo mostra uma dessas omissões.

#### CheapCoverage - método recebendo como entrada valor 2
![if-else](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/examples/controlFlow/if-else.png?raw=true)
| Test path esperado | Test path gerado |
|--------------------|------------------|
|	[11, 15, 17, <b>19</b>, <b>21</b>, 22, 25]	|	[11, 15, 17, 22, 25]	|

Além disso, existe uma abordagem que utiliza as duas abordagens e faz um 'merge' entre os test paths computados por ambas (branch [core_hybrid](https://github.com/williamniemiec/ExecutionFlow/tree/core_hybrid)). Esta foi desenvolvida para tentar gerar test paths mais completos (antes da utilização da classe [MethodFileParser](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/core/file/parser/MethodFileParser.java)), mas não segui com esse método pois o CheapCoverage possui outras limitações, como o fato de não funcionar com classes que utilizam o padrão de projeto ['builder'](https://www.geeksforgeeks.org/builder-design-pattern/), entre outros.

## JDB
Por fim, optei por seguir usando a abordagem via debug (JDB), pois dessa forma computa-se com maior precisão o test path. Porém, mesmo usando o JDB ainda há linhas que são omitidas, principalmente em estruturas if-else e switch. Acredito que não há uma maneira direta de obter essas linhas, pois como o código é convertido em assembler antes de ser executado (bytecode no caso do Java), essa conversão não é fiel ao formato do código. Em outras palavras, um switch possui uma conversão em assembler diferente da implementação do código. A mesma coisa ocorre com a estrutura if-else (na verdade não existirá no código assembler um 'else', pois este será convertido em if's e goto's). Para ficar mais claro, a imagem abaixo exibe um código com if-else e ao lado seu código em assembler (na verdade em bytecode - que é próximo ao assembler - obtido utilizando `javap -verbose`).

### Código fonte
![sourceFile](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/examples/controlFlow/if-else_noAsm.png?raw=true)

### Código assembler - bytecode
![asmFile](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/examples/controlFlow/if-else_asm.png?raw=true)

Perceba que o if-else foi convertido para if's e goto's, não existindo um comando 'else'. Essa conversão não mudará o comportamento do programa, isto é, o resultado final que ele gera; porém, ela influência diretamente o cálculo do test path, pois este é sensível as linhas de execução do programa.
Além disso, há outros problemas, como trechos de código em que são declaradas variáveis sem iniciá-las.

#### If-else
Considere o código abaixo:

![if-else](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/examples/controlFlow/if-else.png?raw=true)

<b>Entrada:</b> 2
| Test path esperado | Test path gerado |
|--------------------|------------------|
|	[11, 15, 17, 19, <b>21</b>, 22, 25]	|	[11, 15, 17, 19, 22, 25]	|

<hr />

#### Switch
Considere o código abaixo:

![switch](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/examples/controlFlow/switch.png?raw=true)

<b>Entrada:</b> 'É'

| Test path esperado | Test path gerado |
|--------------------|------------------|
|	[64, 66, <b>67</b>, <b>68</b>, <b>69</b>, <b>70</b>, <b>73</b>, 76, 77, 96]	|	[64, 66, 76, 77, 96]	|

<hr />

#### Try-catch - try
![try-catch_try](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/examples/controlFlow/try-catch_try.png?raw=true)

| Test path esperado | Test path gerado |
|--------------------|------------------|
|	[30, <b>32</b>, <b>33</b>, 34, 35, 36, 37, 38, 42]	|	[30, 34, 35, 36, 37, 38, 42]	|

<hr />

#### Try-catch - catch
![try-catch_catch](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/examples/controlFlow/try-catch_catch.png?raw=true)

| Test path esperado | Test path gerado |
|--------------------|------------------|
|	[47, <b>49</b>, <b>50</b>, 51, 52, 53]	|	[47, 51, 52, 53]	|

<hr />

Além disso, não são consideradas linhas em que só são declaradas variáveis, sem inicializá-las.

#### Declaração de variaveis sem inicialização
<b>Entrada:</b> 5

![var_noInit](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/examples/variables/var_noInit.png?raw=true)

<hr />

#### Declaração de variaveis com inicialização
<b>Entrada:</b> 5

![var_withInit](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/examples/variables/var_withInit.png?raw=true)

<hr />

<b>OBS:</b> O código fonte dos exemplos mostrados abaixo se encontram [aqui](https://github.com/williamniemiec/ExecutionFlow/blob/master/examples/controlFlow/TestClass_ControlFlow.java).

### Solução
Afim de pegar todas as linhas executadas por um método para geração do test path, utilizei uma abordagem indireta para capturar essas linhas. Como elas são omitidas na compilação, resolvi adicionar uma instrução que sempre é mantida durante a compilação: atribuição de variável. Para cada trecho de código que é omitido na compilação é adicionado uma instrução de atribuição de variável. Desta forma, no lugar da instrução omitida será posta essa instrução adicionada, e, assim, o test path não é prejudicado. Essa adição é feita pela classe [MethodFileParser](https://github.com/williamniemiec/ExecutionFlow/tree/master/src/executionFlow/core/file/parser/MethodFileParser.java).

#### Exemplo - [ControlFlowTest](https://github.com/williamniemiec/ExecutionFlow/blob/master/examples/controlFlow/ControlFlowTest.java)
Exemplo usando um teste apenas para simplificar, sendo que `exporter` é `consoleExporter`:

##### Método de teste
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

##### Saída
<pre><code>	
---------------------------------------------------------------------
                                EXPORT                               
---------------------------------------------------------------------
controlFlow.ControlFlowTest.ifElseTest3()
controlFlow.TestClass_ControlFlow.ifElseMethod(int)
[11, 15, 17, 19, 21, 22, 25]
</code></pre>

O nome da variável usada na instrução adicionada é gerado da seguinte forma:

> &#x5f;MD5(tempo_agora + (Math.random() &#42; 9999 + 1))

Ou seja, é pego o tempo atual + número randômico entre 1 e 9999 (não incluindo), criptografa ele utilizando [MD5](https://en.wikipedia.org/wiki/MD5) e adiciona um underscore no início (já que MD5 pode gerar nomes que começam com números, e variáveis não podem começar com números). Isso tudo é feito para evitar conflitos com nomes de variáveis já declaradas. Se fosse usado, por exemplo, uma variável com nome 'x' e já existisse outra variável declarada com esse nome, isso comprometeria o código.