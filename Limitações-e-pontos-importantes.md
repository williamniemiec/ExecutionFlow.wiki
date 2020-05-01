# Limitações e pontos importantes
Há um problema de desempenho ao executar vários métodos de teste. Porém, se esses métodos de teste forem executados individualmente (um por execução), o desempenho é bom. Esse é um problema que será resolvido nas próximas versões da aplicação.

Além disso, as estruturas if-else, switch e try-catch possuem algumas linhas omitidas no test path. Segue abaixo exemplos claros da omissão de cada uma dessas estruturas.

<b>OBS:</b> O código fonte dos exemplos mostrados abaixo se encontram [aqui](https://github.com/williamniemiec/ExecutionFlow/blob/master/examples/controlFlow/TestClass_ControlFlow.java).

<hr />

### If-else
Considere o código abaixo:

![if-else](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/examples/controlFlow/if-else.png?raw=true)

<b>Entrada:</b> 2
| Test path esperado | Test path gerado |
|--------------------|------------------|
|	[11, 15, 17, 19, <b>21</b>, 22, 25]	|	[11, 15, 17, 19, 22, 25]	|

<hr />

### Switch
Considere o código abaixo:

![switch](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/examples/controlFlow/switch.png?raw=true)

<b>Entrada:</b> 'É'

| Test path esperado | Test path gerado |
|--------------------|------------------|
|	[64, 66, <b>67</b>, <b>68</b>, <b>69</b>, <b>70</b>, <b>73</b>, 76, 77, 96]	|	[64, 66, 76, 77, 96]	|

<hr />

### Try-catch - try
![try-catch_try](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/examples/controlFlow/try-catch_try.png?raw=true)

| Test path esperado | Test path gerado |
|--------------------|------------------|
|	[30, <b>32</b>, <b>33</b>, 34, 35, 36, 37, 38, 42]	|	[30, 34, 35, 36, 37, 38, 42]	|

<hr />

### Try-catch - catch
![try-catch_catch](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/examples/controlFlow/try-catch_catch.png?raw=true)

| Test path esperado | Test path gerado |
|--------------------|------------------|
|	[47, <b>49</b>, <b>50</b>, 51, 52, 53]	|	[47, 51, 52, 53]	|

<hr />

Além disso, não são consideradas linhas em que só são declaradas variáveis, sem inicializá-las.

### Declaração de variaveis sem inicialização
<b>Entrada:</b> 5

![var_noInit](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/examples/variables/var_noInit.png?raw=true)

<hr />

### Declaração de variaveis com inicialização
<b>Entrada:</b> 5

![var_withInit](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/examples/variables/var_withInit.png?raw=true)

<hr />

Além disso, sempre é considerada a última linha do método como executada, mesmo que haja um retorno antes.
### Retorno antes do fim

![if-else](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/examples/controlFlow/if-else.png?raw=true)

<b>Entrada: -1</b> 

| Test path esperado | Test path gerado |
|--------------------|------------------|
|	[11, 12]	|	[11, 12, <b>25</b>]	|

<hr />

Por fim, é obrigatório que todos os arquivos binários sejam postos em um mesmo diretório raiz, isto é, a aplicação pode não funcionar corretamente se for especificado mais de um diretório de saída para classes compiladas. Isso implica que projetos que utilizam [maven](https://maven.apache.org/) não são compatíveis.
### Projeto feito usando maven em que as saídas das classes são colocadas em diretórios diferentes
![bin_output](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/examples/bin_output.png?raw=true)