# ℹ Como funciona?

![](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/others/visao-geral.png?raw=true)

<hr />

### Etapa 1
Ao executar um teste JUnit, o aspecto [TestMethodCollector](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/runtime/collector/TestMethodCollector.aj) irá pegar informações a respeito do método de teste. Dentre elas:

<ul>
	<li>Path do arquivo compilado</li>
	<li>Path do arquivo fonte</li>
	<li>Assinatura do método</li>
	<li>Argumentos do método</li>
</ul>

Após isso é feito o pré-processamento do método de teste, o qual consiste nos seguintes passos:

1) Backup dos arquivos fonte e compilado do método de teste;
2) Criação de um [Checkpoint](#checkpoint) para evitar que o pré-processamento seja feito mais de uma vez
3) [Pré-processamento](https://github.com/williamniemiec/ExecutionFlow/wiki/processamentos#pre-proc-test-method) do arquivo
4) [Compilação](https://github.com/williamniemiec/ExecutionFlow/wiki/processamentos#compilation) do arquivo

Ao final, a aplicação então é reiniciada para que a aplicação atue com base no arquivo que foi processado. Como não é possível reiniciar a aplicação, é criado um novo processo, via CMD, para executar o método de teste. Isso é feito pela classe [JUnit4Runner](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/util/JUnit4Runner.java).

### Etapa 2
Para cada método não nativo do Java que é invocado dentro desse teste, são coletadas informações a respeito dele pelo aspecto [MethodCollector](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/runtime/collector/MethodCollector.aj). Dentre elas:

<ul>
	<li>Path do arquivo compilado</li>
	<li>Path do arquivo fonte</li>
	<li>Assinatura do método</li>
	<li>Nome do método</li>
	<li>Tipo de retorno do método*</li>
	<li>Tipos dos parâmetros do método*</li>
	<li>Argumentos do método*</li>
	<li>Linha do método de teste que invoca o método</li>
</ul>

O mesmo é feito com construtores utilizados no método de teste. Ignorando os construtores de objetos nativos, é coletado, através do aspecto [ConstructorCollector](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/runtime/collector/ConstructorCollector.aj), as seguintes informações:
<ul>
	<li>Path do arquivo compilado</li>
	<li>Path do arquivo fonte</li>
	<li>Assinatura do construtor</li>
	<li>Tipos dos parâmetros do construtor*</li>
	<li>Argumentos do construtor*</li>
	<li>Linha do método de teste que invoca o construtor</li>
</ul>


\* : Funcionalidade que não tem utilidade atualmente mas pode ser util no futuro

Essas informações são 'empacotadas' para posterior uso. Esse 'empacotamento' é feita através do [CollectorInfo](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/info/CollectorInfo.java), o qual é capaz de armazenar informações de método, de construtor e do método de teste que os invoca. Apesar de ter a capacidade de armazenar informações sobre método, construtor e método de teste, a aplicação usa apenas um dos dois primeiros junto com o método de teste que o invoca. Ou seja, se existe um método M que pertence ao construtor C e que é invocado pelo método de teste T, será criado dois 'pacotes' / CollectorInfo: um contendo M e T e o outro contendo C e T.
A fim de ser compatível com chamadas encadeadas na mesma linha, os 'pacotes' / instâncias de CollectorInfo são armazenadas em um Map contendo como chave a linha em que o método / construtor foi invocado e como conteúdo uma lista de CollectorInfo, pois em uma mesma linha podem ser invocados vários métodos / construtores.

### Etapa 3
Após coletar todos os construtores e métodos invocados pelo método de teste, é enviado para MethodExecutionFlow os métodos coletados. Por outro lado, os construtores coletados são enviados para a classe ConstructorExecutionFlow. Ambas tem um comportamento semelhante. Para cada coleta é feito o seguinte:

<ul>
	<li>Se o arquivo do método de teste não foi processado:
		<ol type="1">
			<li>Backup do arquivo fonte e compilado;</li>
			<li><a href="https://github.com/williamniemiec/ExecutionFlow/wiki/Processamentos">Processamento</a> do arquivo de teste;</li>
			<li><a href="https://github.com/williamniemiec/ExecutionFlow/wiki/Processamentos#-compila%C3%A7%C3%A3o">Compilação</a> do arquivo.</li>
		</ol>
	</li>
	<li>Se o arquivo do método / construtor não foi processado:
		<ol>
			<li>Backup do arquivo fonte e compilado;</li>
			<li><a href="https://github.com/williamniemiec/ExecutionFlow/wiki/Processamentos">Processamento</a> do arquivo contendo o método / construtor;</li>
			<li><a href="https://github.com/williamniemiec/ExecutionFlow/wiki/Processamentos#-compila%C3%A7%C3%A3o">Compilação</a> do arquivo.</li>
		</ol>
	</li>
	<li>Execução do arquivo processado através da classe <a href="https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/Analyzer.java">Analyzer</a> que funciona usando a classe <a href="https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/util/JDB.java">JDB</a></li>
</ul>


#### JDB
Durante a execução do JDB pelo Analyzer é feito principalmente duas coisas: computação do test path e registro dos métodos invocados pelo método / construtor testado. Em resumo, o que o JDB faz é:

1) Coloca um breakpoint na chamada para esse método (no método de teste)
2) Executa JDB no método de teste que invoca o método / construtor
3) Ao atingir o breakpoint, será executado o comando `Step into` e, enquanto estiver no método, `Step over`. A cada `Step over` será pego a linha que está sendo executada. Ao retornar do método, será dado o comando `Cont`. Se atingir o mesmo breakpoint novamente (método está sendo chamado em uma iteração), repete o mesmo procedimento.

Durante a execução do JDB é realizada a coleta dos métodos que são invocados pelo método / construtor testado. Essa coleta é feita pelo aspecto [MethodCallsCollector](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/runtime/collector/MethodCallsCollector.aj). Ao final da execução do JDB estarão disponíveis duas informações:
<ul>
	<li>Test path do método / construtor</li>
	<li>Métodos invocados pelo método / construtor</li>
</ul>

<b>Observação:</b> Existe um tempo limite de 10 minutos para a computação do test path. Se passar desse tempo, o test path do método ou construtor é pulado.

<div align="center">
<img src="https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/others/time-exceeded.PNG?raw=true"  />
</div>

### Etapa 4
Com as informações disponíveis, é feita a exportação destas. Se a versão da aplicação for `ConsoleExporter` o test path será exportado para o console; se for `FileExporter`, para arquivos. A estrutura da saída, nesse caso, pode ser verificada [aqui](https://github.com/williamniemiec/ExecutionFlow/wiki/Como-%C3%A9-a-sa%C3%ADda-do-programa). Isso é feito para cada coleta.

### Etapa 5
É feita a exportação dos métodos de teste que invocam o método testado. O arquivo será exportado no mesmo diretório em que se encontram os test paths (diretório default: `results`)

### Etapa 6
Se houverem mais métodos de teste, repete a etapa 2; senão, restaura os arquivos originais e encerra a aplicação.

<hr />

# Apendice
## <a name="checkpoint"></a> Checkpoint
[Checkpoint](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/util/Checkpoint.java) serve para detectar se um trecho do programa já foi executado por outro que está executando. Por exemplo, suponha que existam 2 programas, P1 e P2, e ambos executam o mesmo trecho de um código. Considere que ambos rodem em processos separados e suponha que o objetivo seja permitir que apenas o programa P1 execute esse trecho, e quando o P2 chegar nele, não execute esse código. O que é feito então é cercar esse trecho com um if cuja condição é verificar se o checkpoint não está ativo. Se entrar no if, ativa o checkpoint e executa o trecho de código. Quando P2 tentar executar esse código, não conseguirá, pois a condição do if será false.
Em resumo, possui o trecho de código ficaria assim:

<pre>
	...
	if (!checkpoint.isActive()) {
		checkpoint.enable()
		// Trecho de um código
	}
	...
</pre>