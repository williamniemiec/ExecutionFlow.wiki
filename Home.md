![](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/logo/logo.jpg?raw=true)
Aplicação que tem por objetivo exibir o caminho de teste (test path) de métodos de teste feitos com o JUnit.

<hr />

## Avisos importantes
- Se o método de teste falhar (ou seja, se um assert não coincidir com o resultado esperado) o test path pode não ser gerado
- Se ao executar o método de teste não for gerado o test path, [execute `clean` no projeto](https://github.com/williamniemiec/ExecutionFlow/wiki/Solu%C3%A7%C3%A3o-de-problemas#clean)
- Não interrompa a execução do teste antes de ser exibida a mensagem 'Processing completed', caso contrário o arquivo fonte do código pode ser comprometido. Caso isso ocorra, veja [aqui](https://github.com/williamniemiec/ExecutionFlow/wiki/Solu%C3%A7%C3%A3o-de-problemas#arquivo-fonte-comprometido) como recuperar o arquivo original.

## Requisitos
- [Eclipse 2019-06](https://www.eclipse.org/downloads/packages/release/2019-06)
- [AJDT dev builds for Eclipse 4.8](http://download.eclipse.org/tools/ajdt/48/dev/update)
- [Java 12](https://www.oracle.com/java/technologies/javase/jdk12-archive-downloads.html) ou superior
- [ASM 7 ou superior](https://github.com/williamniemiec/ExecutionFlow/tree/master/lib) (Incluído no projeto)
- JUnit 4 ou superior

## Restrições da aplicação
- Cada método de teste deve possuir uma das seguintes anotações: `@Test`.
- Todos os arquivos binários sejam postos em um mesmo diretório raiz, isto é, a aplicação pode não funcionar corretamente se for especificado mais de um diretório de saída para classes compiladas. Isso implica que projetos que utilizam maven não são compatíveis.

Veja outras limitações [aqui](https://github.com/williamniemiec/ExecutionFlow/wiki/Limita%C3%A7%C3%B5es-e-pontos-importantes).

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