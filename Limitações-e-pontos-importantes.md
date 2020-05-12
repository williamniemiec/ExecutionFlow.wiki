# Limitações e pontos importantes
## Pontos importantes
- Se o método de teste falhar (ou seja, se um assert não coincidir com o resultado esperado) o test path pode não ser gerado
- Se ao executar o método de teste não for gerado o test path, [execute `clean` no projeto](https://github.com/williamniemiec/ExecutionFlow/wiki/Solu%C3%A7%C3%A3o-de-problemas#clean)
- Não interrompa a execução do teste antes de ser exibida a mensagem 'Processing completed', caso contrário o arquivo fonte do código pode ser comprometido. Caso isso ocorra, veja [aqui](https://github.com/williamniemiec/ExecutionFlow/wiki/Solu%C3%A7%C3%A3o-de-problemas#arquivo-fonte-comprometido) como recuperar o arquivo original.

## Limitações
- Não está sendo pego a assinatura dos métodos de teste e do método em métodos que estão em uma classe que utiliza o padrão de projeto ['builder'](https://www.geeksforgeeks.org/builder-design-pattern/).

- Métodos de teste devem ter a última chave fechada ('}') em uma nova linha, não podendo ter instruções nessa linha

### Exemplo - funciona corretamente
<pre><code>	
...
@Test
public void ifElseTest3() {
	TestClass_ControlFlow tccf = new TestClass_ControlFlow();
	String result = tccf.ifElseMethod(2);
	String expectedResult = "Number 2";
	
	assertEquals(expectedResult, result); 
}
...
</code></pre>

### Exemplo - pode não funcionar corretamente
<pre><code>	
...
@Test
public void ifElseTest3() {
	TestClass_ControlFlow tccf = new TestClass_ControlFlow();
	String result = tccf.ifElseMethod(2);
	String expectedResult = "Number 2";
	
	assertEquals(expectedResult, result); }
...
</code></pre>

- É obrigatório que todos os arquivos binários sejam postos em um mesmo diretório raiz, isto é, a aplicação pode não funcionar corretamente se for especificado mais de um diretório de saída para classes compiladas. Isso implica que projetos que utilizam [maven](https://maven.apache.org/) não são compatíveis.

### Projeto feito usando maven em que as saídas das classes são colocadas em diretórios diferentes
![bin_output](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/examples/bin_output.png?raw=true)