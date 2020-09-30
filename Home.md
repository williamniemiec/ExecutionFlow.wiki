![](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/logo/logo.jpg?raw=true)

<h4 align='center'> Aplicação que tem por objetivo exibir o caminho de teste (test path) de métodos de teste feitos com o JUnit. </h4>

<hr />

## ⚠ Avisos
- Se for necessário interromper a execução da aplicação, use o botão `Stop` da janela `Execution Flow - Remote control` ([Ver mais detalhes](https://github.com/williamniemiec/ExecutionFlow/wiki/Como-usar#stop)). Caso você interrompa por outra forma (como pelo botão stop do eclipse) e os arquivos originais não sejam restaurados, verifique a [solução de problemas](https://github.com/williamniemiec/ExecutionFlow/wiki/Solu%C3%A7%C3%A3o-de-problemas) antes de abrir uma issue
- Compatível com projetos que usam [Maven](https://maven.apache.org/) (ou nenhum)
- Não modifique o arquivo fonte durante a execução da aplicação, pois pode interferir no processamento dos arquivos
- É obrigatório ter diretório 'src' na raiz do projeto

Veja todas as limitações e pontos importantes [aqui](https://github.com/williamniemiec/ExecutionFlow/wiki/Limita%C3%A7%C3%B5es-e-pontos-importantes).

## 🕑 Tempo de execução
O tempo para ser computado o test path depende de três fatores:
<ul>
	<li>Tamanho do arquivo que contém o método de teste do método / construtor a ser gerado o test path</li>
	<li>Tamanho do arquivo que contém o método / construtor a ser gerado o test path</li>
	<li>Quantidade de instruções que o método executa</li>
</ul>

Os dois primeiros itens estão relacionados com [o pré-processamento e o processamento que é feito](https://github.com/williamniemiec/ExecutionFlow/wiki/Processamentos), enquanto que o último está relacionado com o tempo de execução da [depuração do código](https://github.com/williamniemiec/ExecutionFlow/wiki/Como-%C3%A9-computado-o-test-path#jdb).
