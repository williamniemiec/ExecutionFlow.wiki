# Execution flow
![](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/logo/logo.jpg?raw=true)
Aplicação que tem por objetivo exibir o caminho de teste (test path) de métodos de teste feitos com o JUnit.

<hr />

## Requisitos
- [Eclipse 2019-06](https://www.eclipse.org/downloads/packages/release/2019-06)
- [AJDT dev builds for Eclipse 4.8](http://download.eclipse.org/tools/ajdt/48/dev/update)
- [Java 12](https://www.oracle.com/java/technologies/javase/jdk12-archive-downloads.html) (não testado com Java 13)
- [ASM 7 ou superior](https://github.com/williamniemiec/ExecutionFlow/tree/master/lib) (Incluído no projeto)
- JUnit 4 ou superior

## Restrições da aplicação
- Cada método de teste deve possuir uma das seguintes anotações: `@Test`.

<b>OBS:</b> Em breve será adicionado o suporte a testes com as seguintes anotações: `@RepeatedTest`, `@ParameterizedTest ` e `@TestFactory`.

<b>OBS:</b> Não está sendo gerado o test path completo das estruturas de controle de fluxo if-else e switch. Confira mais detalhes [aqui](https://github.com/williamniemiec/ExecutionFlow/wiki/Pontos-importantes#pontos-importantes).

## Organização do projeto
![UML diagram](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/uml/UML.png?raw=true)