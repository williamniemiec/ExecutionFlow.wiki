# Limitações e pontos importantes
## Avisos importantes
- Se o método de teste falhar (ou seja, se um assert não coincidir com o resultado esperado) o test path de alguns métodos pode não ser gerado (será gerado até a exceção `AssertionError` ocorrer)

#### Exemplo
Nesse exemplo só será gerado o test path do método `tc.threePaths(1)`

<code>

	@Test
	public void ThreeTestPathsTest() 
	{
		TestClass tc = new TestClass(99);
		assertEquals("one", tc.threePaths(1));
		fail();
		assertEquals("two", tc.threePaths(2));
		assertEquals("", tc.threePaths(3));
	}
</code>

- Se ao executar o método de teste não for gerado o test path, [execute `clean` no projeto](https://github.com/williamniemiec/ExecutionFlow/wiki/Solu%C3%A7%C3%A3o-de-problemas#clean)
- Não interrompa a execução do teste antes de ser exibida a seguinte mensagem:
> [INFO] Test path has been successfully computed

Caso contrário, o arquivo do código fonte pode ser comprometido. Caso isso ocorra, veja [aqui](https://github.com/williamniemiec/ExecutionFlow/wiki/Solu%C3%A7%C3%A3o-de-problemas#arquivo-fonte-comprometido) como recuperar o arquivo original.
- Não será computado mais de um test path para métodos com mesmos argumentos pertencente a uma mesma classe, já que resultado seria redundante

#### Exemplo
Nesse exemplo só será gerado um test path do método `tc.factorial(4))`, já que ele é chamado 3x usando o mesmo construtor (`TestClass`) e mesmo argumento (`4`).

<code>

	@Test
	public void testFactorial() 
	{
		int num = 4;
		long expectedResult = 24;
		
		TestClass tc = new TestClass(4);
		long res = tc.factorial(num);
		
		assertEquals(expectedResult, res);
		assertEquals(expectedResult, tc.factorial(4));
		assertEquals(expectedResult, tc.factorial(4));
	}
</code>

- É obrigatório ter diretório 'src' na raiz do projeto
- Não computa test path de metodos nativos do java (como size do lists)
- Chamadas de métodos realizadas na mesma linha são mais lentos de se computar test path (veja um exemplo [aqui](https://github.com/williamniemiec/ExecutionFlow/blob/master/examples/chainedCalls/ChainedMethods.java))
- Se houver algum erro de compilação no arquivo fonte o test path não será computado
- Não será computado test path de qualquer método que pertença a classes que contenham nome 'builder'; Além disso, não é computado test path de construtores ou blocos de inicialização
- Não computa test path de métodos nativos do java (como o método [size](https://docs.oracle.com/javase/8/docs/api/java/util/List.html#size--) do pacote [Lists](https://docs.oracle.com/javase/8/docs/api/java/util/List.html) ou o método [split](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/String.html#split(java.lang.String)) pertencente a classe [String](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/String.html))
- Se a computação do test path for interrompida antes de seu fim, o arquivo da classe de teste ficará com código alterado (todos os locais que possuem `@Test` ficarão com `@Test @executionFlow.runtime._SkipMethod`). Ao executar o mesmo teste novamente, este não será executado, visto que essa anotação que foi adicionada desativa os coletores. Veja [aqui](https://github.com/williamniemiec/ExecutionFlow/wiki/Solu%C3%A7%C3%A3o-de-problemas#arquivo-fonte-do-m%C3%A9todo-de-teste-comprometido) como restaurar o arquivo original.
- Durante a execução do método de teste, o arquivo contendo a classe de teste sofrerá alterações. No final da execução, será restaurado o arquivo original. Se isso não acontecer, veja [aqui](https://github.com/williamniemiec/ExecutionFlow/wiki/Solu%C3%A7%C3%A3o-de-problemas#arquivo-fonte-do-m%C3%A9todo-de-teste-comprometido) como restaurar o arquivo original.
- Mantenha a janela do eclipse ativa durante a computação do test path; caso contrário, a computação pode levar mais tempo do que o previsto
- Será computado test path apenas dos métodos chamados no método de teste, desde que não seja um método pertencente a uma classe builder
- Se uma mesma linha for executada várias vezes seguidas ela só aparecerá uma vez

#### Exemplo
![inlineWhile](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/examples/controlFlow/inlineWhile.png?raw=true)

|Entrada| Linhas executadas de fato | Test path gerado |
|-------|------------------|------------------|
|	0	|	[156, 158]			|	[156, 158]	|
|	1	|	[156, 156, 158]			|	[156, 158]	|
|	2	|	[156, 156, 156, 158]		|	[156, 158]	|
|	3	|	[156, 156, 156, 156, 158]	|	[156, 158]	|

## Limitações
- Metodo a ser testado deve estar externo ao arquivo do metodo de teste
Se for testado um método que está declarado dentro do arquivo da classe de teste que o chama, a aplicação não computará o test path. Essa é uma restrição que será removida no futuro.

### Exemplo - veja [aqui](https://github.com/williamniemiec/ExecutionFlow/blob/master/examples/againstRequirements/AgainstRequirements.java) o código completo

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

### Output

<code>

	#####################################################################
	                       methodInSameFileOfTestMethod                  
	#####################################################################
	[ERROR] The method to be tested cannot be within the test class
	[ERROR] This test path will be skipped
</code>

- Métodos de teste devem ter a última chave fechada ('}') em uma nova linha, não podendo ter chamada de funções nessa linha

### Exemplos - funcionam corretamente

<code>	

	...
	@Test
	public void ifElseTest3() {
		TestClass_ControlFlow tccf = new TestClass_ControlFlow();
		String result = tccf.ifElseMethod(2);
		String expectedResult = "Number 2";
		
		assertEquals(expectedResult, result); 
	}
	...
</code>

<code>	

	...
	@Test
	public void ifElseTest3() {
		TestClass_ControlFlow tccf = new TestClass_ControlFlow();
		String result = tccf.ifElseMethod(2);
		String expectedResult = "Number 2";
		
		assertEquals(expectedResult, result); }
	...
</code>

### Exemplo - não funciona corretamente (nenhum test path é gerado)

<code>	

	...
	@Test
	public void ifElseTest3() {
		TestClass_ControlFlow tccf = new TestClass_ControlFlow();
		String expectedResult = "Number 2";
		
		assertEquals(expectedResult, tccf.ifElseMethod(2)); }
	...
</code>

- O projeto precisa, obrigatoriamente, conter um diretório com o nome 'src' na raiz do projeto. Isso ocorre porque esse diretório é a referência que a aplicação usa para saber qual é o diretório raiz do projeto (não importa se essa pasta está vazia, ela apenas deve existir no diretório raiz do projeto)
- Não é compatível com JUnit 5