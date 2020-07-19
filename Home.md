![](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/logo/logo.jpg?raw=true)

<h4 align='center'> Aplicação que tem por objetivo exibir o caminho de teste (test path) de métodos de teste feitos com o JUnit. </h4>

<hr />

## Avisos
- Evite interromper a execução da aplicação antes dela chegar ao fim. Caso você interrompa e haja algum problema, verifique a seção [solução de problemas](https://github.com/williamniemiec/ExecutionFlow/wiki/Solu%C3%A7%C3%A3o-de-problemas) antes de abrir uma issue
- Compatível com projetos que usam [Maven](https://maven.apache.org/) e [Gradle](https://gradle.org/) (ou nenhum deles)
- Não modifique o arquivo fonte durante a execução da aplicação, pois oide interferir no processamento dos arquivos
- Mantenha a janela do eclipse ativa durante a computação do test path; caso contrário, a computação pode levar mais tempo do que o previsto
- É obrigatório ter diretório 'src' na raiz do projeto

Veja todas as limitações e pontos importantes [aqui](https://github.com/williamniemiec/ExecutionFlow/wiki/Limita%C3%A7%C3%B5es-e-pontos-importantes).

## Requisitos
- [Eclipse 2019-06](https://www.eclipse.org/downloads/packages/release/2019-06)
- [AJDT dev builds for Eclipse 4.8](http://download.eclipse.org/tools/ajdt/48/dev/update)
- [Java 12](https://www.oracle.com/java/technologies/javase/jdk12-archive-downloads.html) ou superior
- JUnit 4 (não compatível com JUnit 5)
- Sistema operacional: Windows

## Tempo de execução
O tempo para ser computado o test path depende de três fatores:
<ul>
	<li>Tamanho do arquivo que contém o método de teste do método / construtor a ser gerado o test path</li>
	<li>Tamanho do arquivo que contém o método / construtor a ser gerado o test path</li>
	<li>Quantidade de instruções que o método executa</li>
</ul>

Os dois primeiros itens estão relacionados com [o pré-processamento e o processamento que é feito](https://github.com/williamniemiec/ExecutionFlow/wiki/Processamentos), enquanto que o último está relacionado com o tempo de execução da [depuração do código](https://github.com/williamniemiec/ExecutionFlow/wiki/Como-%C3%A9-computado-o-test-path#jdb).
