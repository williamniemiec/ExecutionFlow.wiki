![](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/logo/logo.jpg?raw=true)
Aplicação que tem por objetivo exibir o caminho de teste (test path) de métodos de teste feitos com o JUnit.

<hr />

## Avisos importantes
- Se ao executar o método de teste não for gerado o test path, [execute `clean` no projeto](https://github.com/williamniemiec/ExecutionFlow/wiki/Solu%C3%A7%C3%A3o-de-problemas#clean)
- Não interrompa a execução do teste antes de ser exibida a seguinte mensagem:
> [INFO] Test path has been successfully computed'; 

Caso contrário, o arquivo do código fonte pode ser comprometido. Caso isso ocorra, veja [aqui](https://github.com/williamniemiec/ExecutionFlow/wiki/Solu%C3%A7%C3%A3o-de-problemas#arquivo-fonte-comprometido) como recuperar o arquivo original.
- É obrigatório ter diretório 'src' na raiz do projeto
- Não será computado test path de qualquer método que pertença a classes que contenham nome 'builder'; Além disso, não é computado test path de construtores ou blocos de inicialização
- Se a computação do test path for interrompida antes de seu fim, o arquivo da classe de teste ficará com código alterado (todos os locais que possuem `@Test` ficarão com `@Test @executionFlow.runtime._SkipMethod`). Ao executar o mesmo teste novamente, este não será executado, visto que essa anotação que foi adicionada desativa os coletores. Veja [aqui](https://github.com/williamniemiec/ExecutionFlow/wiki/Solu%C3%A7%C3%A3o-de-problemas#arquivo-fonte-comprometido) como restaurar o arquivo original
- Durante a execução do método de teste, o arquivo contendo a classe de teste sofrerá alterações. No final da execução, será restaurado o arquivo original. Se isso não acontecer, tente fechar o arquivo e abri-lo novamente. Se ele continuar modificado, veja [aqui](https://github.com/williamniemiec/ExecutionFlow/wiki/Solu%C3%A7%C3%A3o-de-problemas#arquivo-fonte-comprometido) como restaurar o arquivo original
- Mantenha a janela do eclipse ativa durante a computação do test path; caso contrário, a computação pode levar mais tempo do que o previsto

Veja todas as considerações [aqui](https://github.com/williamniemiec/ExecutionFlow/wiki/Limita%C3%A7%C3%B5es-e-pontos-importantes).

## Requisitos
- [Eclipse 2019-06](https://www.eclipse.org/downloads/packages/release/2019-06)
- [AJDT dev builds for Eclipse 4.8](http://download.eclipse.org/tools/ajdt/48/dev/update)
- [Java 12](https://www.oracle.com/java/technologies/javase/jdk12-archive-downloads.html) ou superior
- JUnit 4 (não compatível com JUnit 5)

## Tempo de execução
O tempo para ser computado o test path depende de três fatores:
<ul>
	<li>Tamanho do arquivo que contém o método a ser gerado o test path</li>
	<li>Tamanho do arquivo que contém o método de teste do método a ser gerado o test path</li>
	<li>Quantidade de instruções que o método executa</li>
</ul>

Os dois primeiros itens determinam o tempo de execução do [pré-processamento](https://github.com/williamniemiec/ExecutionFlow/wiki/Pr%C3%A9-processamento), enquanto que o último determina o tempo de execução da [depuração do código](https://github.com/williamniemiec/ExecutionFlow/wiki/Como-%C3%A9-computado-o-test-path#jdb).

## Restrições da aplicação
- Cada método de teste deve possuir uma das seguintes anotações: `@Test`
- Metodo a ser testado deve estar externo ao arquivo do metodo de teste
- Métodos de teste devem ter a última chave fechada ('}') em uma nova linha, não podendo ter instruções nessa linha
- O projeto precisa, obrigatoriamente, conter um diretório com o nome 'src' na raiz do projeto

Veja mais detalhes [aqui](https://github.com/williamniemiec/ExecutionFlow/wiki/Limita%C3%A7%C3%B5es-e-pontos-importantes#limitações).

<b>OBS:</b> Em breve será adicionado o suporte a testes com as seguintes anotações: `@RepeatedTest`, `@ParameterizedTest ` e `@TestFactory`.

Veja exemplos de test paths gerados [aqui](https://github.com/williamniemiec/ExecutionFlow/wiki/Exemplos).

## Branches
| Nome | Descrição |
|--------------------|------------------|
|	[core_asm](https://github.com/williamniemiec/ExecutionFlow/tree/core_asm)	|	Computa o test path via análise do bytecode da classe	|
|	[core_hybrid](https://github.com/williamniemiec/ExecutionFlow/tree/core_hybrid)	|	Computa o test path via análise do bytecode da classe e via debug (será feito merge dos dois)	|
|	[master](https://github.com/williamniemiec/ExecutionFlow/)	|	Computa o test path via debug	|

## Organização do projeto
![UML diagram](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/uml/UML.png?raw=true)