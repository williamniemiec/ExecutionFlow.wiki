# 🤔 Como é computado o test path?

## <a name="jdb"></a> JDB
O test path é computado utilizando o debugger do Java (JDB). Porém, usando somente o JDB o test path fica impreciso, visto que linhas são omitidas, principalmente nas seguintes situações:
<ul>
	<li>Clausulas `if-else` e `else`</li>
	<li>Clausulas `try`, `catch` e `finally`</li>
	<li>Comandos `continue` e `break`</li>
	<li>Clausulas do-while</li>
	<li>Cláusula `switch`</li>
	<li>Declarações de variáveis não inicializadas</li>
</ul>

Para exemplificar, coloquei códigos bem simples que demonstram a omissão das linhas nos casos citados acima.

### Exemplos

#### If-else
Considere o código abaixo:

![if-else](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/examples/controlFlow/if-else.png?raw=true)

<b>Entrada:</b> 2
| Test path esperado | Test path gerado |
|--------------------|------------------|
|	[11, 15, 17, 19, <b>21</b>, 22, 25]	|	[11, 15, 17, 19, 22, 25]	|

<hr />

#### Switch
Considere o código abaixo:

![switch](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/examples/controlFlow/switch.png?raw=true)

<b>Entrada:</b> 'É'

| Test path esperado | Test path gerado |
|--------------------|------------------|
|	[64, 66, <b>67</b>, <b>68</b>, <b>69</b>, <b>70</b>, <b>73</b>, 76, 77, 96]	|	[64, 66, 76, 77, 96]	|

<hr />

#### Try-catch - try
![try-catch_try](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/examples/controlFlow/try-catch_try.png?raw=true)

| Test path esperado | Test path gerado |
|--------------------|------------------|
|	[30, <b>32</b>, <b>33</b>, 34, 35, 36, 37, 38, 42]	|	[30, 34, 35, 36, 37, 38, 42]	|

<hr />

#### Try-catch - catch
![try-catch_catch](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/examples/controlFlow/try-catch_catch.png?raw=true)

| Test path esperado | Test path gerado |
|--------------------|------------------|
|	[47, <b>49</b>, <b>50</b>, 51, 52, 53]	|	[47, 51, 52, 53]	|

<hr />

Além disso, não são consideradas linhas em que só são declaradas variáveis, sem inicializá-las.

#### Declaração de variaveis sem inicialização
<b>Entrada:</b> 5

![var_noInit](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/examples/variables/var_noInit.png?raw=true)

<hr />

#### Declaração de variaveis com inicialização
<b>Entrada:</b> 5

![var_withInit](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/examples/variables/var_withInit.png?raw=true)

<hr />

<b>OBS:</b> O código fonte dos exemplos mostrados abaixo se encontram [aqui](https://github.com/williamniemiec/ExecutionFlow/blob/master/examples/examples/controlFlow/TestClass_ControlFlow.java).


Isso ocorre porque o JDB atua sobre o arquivo compilado do código fonte, e o compilador realiza diversas otimizações no código antes de transformá-lo em assembly. Essas otimizações não modificam o resultado final do código, mas modifica as linhas executadas. De maneira resumida, o compilador remove / aglutina algumas linhas do código original para otimização, o que acarreta na omissão de linhas pelo JDB. A solução encontrada foi adicionar instruções em trechos do código que serão omitidos após a compilação. Dessa forma, essas novas instruções compensam aquelas que foram removidas.
Para ficar mais claro, considere um exemplo bem simples: a imagem abaixo exibe um código com if-else e ao lado seu código em assembler (na verdade em bytecode - que é próximo ao assembler - obtido utilizando `javap -verbose`).

### Código fonte
![sourceFile](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/examples/controlFlow/if-else_noAsm.png?raw=true)

### Código assembler - bytecode
![asmFile](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/examples/controlFlow/if-else_asm.png?raw=true)

Perceba que o if-else foi convertido para if's e goto's, não existindo um comando 'else'. Essa conversão não mudará o comportamento do programa, isto é, o resultado final que ele gera; porém, ela influência diretamente o cálculo do test path, pois este é sensível as linhas de execução do programa.


### Solução
Afim de pegar todas as linhas executadas por um método para geração do test path, utilizei uma abordagem indireta para capturar essas linhas. Como elas são omitidas na compilação, resolvi adicionar uma instrução que sempre é mantida durante a compilação: atribuição de variável. Para cada trecho de código que é omitido na compilação é adicionado uma instrução de atribuição de variável. Desta forma, no lugar da instrução omitida será posta essa instrução adicionada, e, assim, o test path não é prejudicado. 

Veja [aqui](https://github.com/williamniemiec/ExecutionFlow/wiki/processamentos) mais detalhes sobre o processamento feito.