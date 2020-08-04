# Exemplos
Alguns exemplos de geração de test paths.  Você pode conferir mais exemplos [aqui](https://github.com/williamniemiec/ExecutionFlow/tree/master/examples/results) (gerado usando a estrutura mostrada na seção [output](https://github.com/williamniemiec/ExecutionFlow/wiki/Output))

<hr />

### Inline if-else
![if-else-same-line](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/processing/if-else-same-line.png?raw=true)

|Entrada| Test path gerado |
|-------|------------------|
|	-1	|	[213, 215,216, 218]	|
|	1	|	[213, 214, 218]	|

<b>OBS:</b> Lembre que é feito um processamento no arquivo contendo o método / construtor testado ([ver mais detalhes](https://github.com/williamniemiec/ExecutionFlow/wiki/Processamentos#proc-method-constructor-2)). Ou seja, no fim será computado o test path do arquivo processado. Veja abaixo como fica esse arquivo.

![if-else-same-line_processed](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/processing/if-else-same-line_processed.png?raw=true)

<hr />

### If-else
![if-else](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/examples/controlFlow/if-else.png?raw=true)

|Entrada| Test path gerado |
|-------|------------------|
|	-1	|	[11, 12]	|
|	0	|	[11, 15, 17, 18, 25]	|
|	1	|	[11, 15, 17, 19, 20, 25]	|
|	2	|	[11, 15, 17, 19, 21, 22, 25]	|

<hr />

### Switch
![switch](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/examples/controlFlow/switch.png?raw=true)


|Entrada| Test path gerado |
|-------|------------------|
|	'É'	|	[64, 66, 73, 74, 75, 76, 77, 96]	|

<hr />

### Try-catch - try
![try-catch_try](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/examples/controlFlow/try-catch_try.png?raw=true)

|Entrada| Test path gerado |
|-------|------------------|
|		|	[30, 32, 33, 34, 35, 36, 37, 42]	|

<hr />

### Try-catch - catch
![try-catch_catch](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/examples/controlFlow/try-catch_catch.png?raw=true)

|Entrada| Test path gerado |
|-------|------------------|
|		|	[47, 49, 50, 51, 52, 53]	|

<hr />

### Do while
![do-while](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/examples/controlFlow/do-while.png?raw=true)

|Entrada| Test path gerado |
|-------|------------------|
|	(1,3)	|	[101, 103, 106, 107, 108, 109, 106, 107, 108, 109, 106, 107, 108, 109, 111]	|
|	(0,99)	|	[101, 102]	|
|	(99,0)	|	[101, 103, 104]	|
|	(2,5)	|	[101, 103, 106, 107, 108, 109, 106, 107, 108, 109, 106, 107, 108, 109, 106, 107, 108, 109, 106, 107, 108, 109, 111]	|
