# Limitações e pontos importantes
As estruturas if-else, switch e try-catch possuem algumas linhas omitidas no test path. Segue abaixo um exemplo claro da omissão de cada uma dessas estruturas.

### If-else
Considere o código abaixo:

![if-else](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/example/controlFlow/if-else.png?raw=true)

| Test path esperado | Test path gerado |
|--------------------|------------------|
|	[11, 15, 17, 19, <b>21</b>, 22, 25]	|	[11, 15, 17, 19, 22, 25]	|


### Switch
Considere o código abaixo:

![switch](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/example/controlFlow/switch.png?raw=true)

| Test path esperado | Test path gerado |
|--------------------|------------------|
|	[64, 66, <b>67</b>, <b>68</b>, <b>69</b>, <b>70</b>, <b>73</b>, 76, 77, 96]	|	[64, 66, 76, 77, 96]	|

### Try-catch - try
![try-catch_try](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/example/controlFlow/try-catch_try.png?raw=true)

| Test path esperado | Test path gerado |
|--------------------|------------------|
|	[30, <b>32</b>, <b>33</b>, 34, 35, 36, 37, 38, 42]	|	[30, 34, 35, 36, 37, 38, 42]	|

### Try-catch - catch
![try-catch_catch](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/example/controlFlow/try-catch_catch.png?raw=true)

| Test path esperado | Test path gerado |
|--------------------|------------------|
|	[47, <b>49</b>, <b>50</b>, 51, 52, 53]	|	[47, 51, 52, 53]	|

Além disso, ambas as abordagens não consideram linhas em que só são declaradas variáveis, sem inicializá-las.

### Declaração de variaveis sem inicialização
![var_noInit](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/examples/variables/var_noInit.png?raw=true)

### Declaração de variaveis com inicialização
![var_withInit](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/examples/variables/var_withInit.png?raw=true)


Além disso, é obrigatório que todos os arquivos binários sejam postos em um mesmo diretório raiz, isto é, a aplicação pode não funcionar corretamente se for especificado mais de um diretório de saída para classes compiladas. Isso implica que projetos que utilizam [maven](https://maven.apache.org/) não são compatíveis.
### Projeto feito usando maven em que as saídas das classes são colocadas em diretórios diferentes
![bin_output](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/examples/bin_output.png?raw=true)