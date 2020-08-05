# Limitações e pontos importantes
## Avisos importantes
- Na primeira execução a execução pode demorar bastante tempo, principalmente quando aparecer a mensagem:

> Fetching dependencies...

- Se ao executar o método de teste não for gerado o test path, [execute `clean` no projeto](https://github.com/williamniemiec/ExecutionFlow/wiki/Solu%C3%A7%C3%A3o-de-problemas#clean)
- Não interrompa a execução do teste antes de ser exibida a seguinte mensagem:

> [INFO] Test path has been successfully computed

Caso contrário, o arquivo do código fonte pode ser comprometido. Caso isso ocorra, veja [aqui](https://github.com/williamniemiec/ExecutionFlow/wiki/Solu%C3%A7%C3%A3o-de-problemas#arquivo-fonte-comprometido) como recuperar o arquivo original.
- Se a computação do test path for interrompida antes de seu fim, o arquivo da classe de teste ficará com código alterado (todos os locais que possuem `@Test` ficarão com `@Test @executionFlow.runtime._SkipInvoked`). Ao executar o mesmo teste novamente, este não será executado, visto que essa anotação que foi adicionada desativa os coletores. Veja [aqui](https://github.com/williamniemiec/ExecutionFlow/wiki/Solu%C3%A7%C3%A3o-de-problemas#arquivo-fonte-do-m%C3%A9todo-de-teste-comprometido) como restaurar o arquivo original.
- Chamadas de métodos realizadas na mesma linha são mais lentos de se computar test path (veja um exemplo [aqui](https://github.com/williamniemiec/ExecutionFlow/blob/master/examples/examples/chainedCalls/ChainedCalls.java))
- Se houver algum erro de compilação no arquivo fonte o test path não será computado
- Não computa test path de métodos nativos do java (como o método [size](https://docs.oracle.com/javase/8/docs/api/java/util/List.html#size--) do pacote [Lists](https://docs.oracle.com/javase/8/docs/api/java/util/List.html) ou o método [split](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/String.html#split(java.lang.String)) pertencente a classe [String](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/String.html))
- Durante a execução do método de teste, o arquivo contendo a classe de teste sofrerá alterações. No final da execução, será restaurado o arquivo original. Se isso não acontecer, veja [aqui](https://github.com/williamniemiec/ExecutionFlow/wiki/Solu%C3%A7%C3%A3o-de-problemas#arquivo-fonte-do-m%C3%A9todo-de-teste-comprometido) como restaurar o arquivo original.
- Mantenha a janela do eclipse ativa durante a computação do test path; caso contrário, a computação pode levar mais tempo do que o previsto
- Será computado test path apenas dos métodos e construtores chamados no método de teste
- Se for exibida essa mensagem durante a execução da aplicação, apenas clique em  `continue`  (informa que o código foi alterado durante a execução)

![eclipse_msg](https://github.com/williamniemiec/ExecutionFlow/raw/master/docs/img/others/eclipse_msg.PNG?raw=true)

- Não modifique o arquivo fonte durante a execução da aplicação, pois pode interferir no processamento dos arquivos
- Se um método de teste testar um método mais de uma vez, a ordem do test path dos métodos será aleatória. 

#### Exemplo
<code>

	public class MultipleTestPaths 
	{
		@Test
		public void ThreeTestPathsTest() 
		{
			AuxClass tc = new AuxClass(99);
			
			
			assertEquals("one", tc.threePaths(1));
			assertEquals("two", tc.threePaths(2));
			assertEquals("", tc.threePaths(3));
		}
	}
</code>

Nesse exemplo, a ordem dos test paths não será necessariamente relativos a ordem de invocação (`tc.threePaths(1)`, `tc.threePaths(2)` e `tc.threePaths(3)`). Essa ordem será aleatória.

## Limitações
- Linhas que possuem cláusula + corpo na mesma linha não são quebradas em novas linhas se o corpo não possuir chaves.

#### Exemplo (nesse caso o test path seria sempre `169` independentemente da entrada)
![ef_if-else-same-line-without-curly-brackets](https://github.com/williamniemiec/ExecutionFlow/raw/master/docs/img/others/ef_if-else-same-line-without-curly-brackets.png?raw=true)


- Métodos de teste tem que ser `public` (não funciona com outros modificadores de acesso, como `protected` ou `default` - apesar de no JUnit 5 funcionar, na aplicação não funciona, visto que ela funciona usando a API do JUnit 4)

- Não compatível com Gradle

- Metodo a ser testado deve estar externo ao arquivo do metodo de teste
Se for testado um método que está declarado dentro do arquivo da classe de teste que o chama, a aplicação não computará o test path. 

#### Exemplo - veja [aqui](https://github.com/williamniemiec/ExecutionFlow/blob/master/examples/examples/againstRequirements/AgainstRequirements.java) o código completo

<code>

	...
	/**
	 * Test a method defined within the test class. An error will be generated.
	 * Execution will continue if there are more test methods to be executed.
	 */
	@Test
	public void methodInSameFileOfTestMethod() {
		System.out.println("#####################################################################");
		System.out.println("                       methodInSameFileOfTestMethod                  ");
		System.out.println("#####################################################################");
		
		int a = 2, b = 3;
		
	    Assert.assertEquals(5, sum(a, b));
	}

	/**
	 * Example method for {@link #methodInSameFileOfTestMethod()} method.
	 * 
	 * @param a A number
	 * @param b Another number
	 * @return a + b
	 */
	private int sum(int a, int b) 
	{
	    return a + b;
	}
	...
</code>

##### Output

<code>

	#####################################################################
	                       methodInSameFileOfTestMethod                  
	#####################################################################
	[ERROR] The method to be tested cannot be within the test class
	[ERROR] This test path will be skipped
</code>

- Como consequência da restrição anterior, não é computado test path de classes anônimas ou de métodos pertencentes a uma classe anônima

- O projeto precisa, obrigatoriamente, conter um diretório com o nome `src` na raiz do projeto. Isso ocorre porque esse diretório é a referência que a aplicação usa para saber qual é o diretório raiz do projeto (não importa se essa pasta está vazia, ela apenas deve existir no diretório raiz do projeto)

- Em testes que esperam uma exception, não é gerado test path de métodos ou construtores invocados abaixo do local onde essa exception ocorreu.

![exception_no_tp](https://github.com/williamniemiec/ExecutionFlow/raw/master/docs/img/examples/exception_no_tp.png?raw=true)

- É necessário que o arquivo fonte do método / construtor que será gerado o test path esteja disponível, isto é, não basta ter apenas o arquivo compilado para gerar o test path. Por exemplo, se tiver um método pertencente a uma biblioteca baixada e só estiver disponível o arquivo compilado desse método, não será gerado o test path dele.

- Se uma mesma linha for executada várias vezes seguidas ela só aparecerá uma vez

#### Exemplo
![inlineWhile](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/examples/controlFlow/inlineWhile.png?raw=true)

|Entrada| Linhas executadas de fato | Test path gerado |
|-------|------------------|------------------|
|	0	|	[156, 158]			|	[156, 158]	|
|	1	|	[156, 156, 158]			|	[156, 158]	|
|	2	|	[156, 156, 156, 158]		|	[156, 158]	|
|	3	|	[156, 156, 156, 156, 158]	|	[156, 158]	|