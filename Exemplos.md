# 📊 Exemplos

Alguns exemplos de geração de test paths.  Você pode conferir mais exemplos [aqui](https://github.com/williamniemiec/ExecutionFlow/tree/master/examples/results) (gerado usando a estrutura mostrada na seção [output](https://github.com/williamniemiec/ExecutionFlow/wiki/Output))

<hr />

### Inline if-else
![if-else-same-line](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/processing/if-else-same-line.png?raw=true)

|Entrada| Test path gerado |
|-------|------------------|
|	-1	|	[212, 215, 216, 218]	|
|	1	|	[212, 213, 218]	|

<b>OBS:</b> Lembre que é feito um processamento no arquivo contendo o método / construtor testado ([ver mais detalhes](https://github.com/williamniemiec/ExecutionFlow/wiki/Processamentos#proc-method-constructor-2)). Ou seja, no fim será computado o test path do arquivo processado. Veja abaixo como fica esse arquivo.

![if-else-same-line_processed](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/processing/if-else-same-line_processed.png?raw=true)

<hr />

### If-else
![if-else](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/examples/controlFlow/if-else.png?raw=true)

#### Após o processamento
![if-else_processed](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/processing/if-else_processed.png?raw=true)

|Entrada| Test path gerado |
|-------|------------------|
|	-1	|	[10, 11]	|
|	0	|	[10, 13, 14, 15, 23]	|
|	1	|	[10, 13, 14, 17, 18, 23]	|
|	2	|	[10, 13, 14, 17, 20, 21, 23]	|

<hr />

### Switch
![switch](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/examples/controlFlow/switch.png?raw=true)

#### Após o processamento
![switch_processed](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/processing/switch_processed.png?raw=true)

|Entrada| Test path gerado |
|-------|------------------|
|	'É'	|	[63, 64, 71, 72, 73, 74, 75, 93]	|

<hr />

### Try-catch - try
![try-catch_try](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/examples/controlFlow/try-catch_try.png?raw=true)

#### Após o processamento
![try-catch_processed](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/processing/try-catch-try_processed.png?raw=true)

|Entrada| Test path gerado |
|-------|------------------|
|		|	[29, 30, 31, 32, 33, 34, 35, 40]	|

<hr />

### Try-catch - catch
![try-catch_catch](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/processing/try-catch-catch_processed.png?raw=true)

#### Após o processamento
![try-catch_processed](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/processing/try-catch-catch_processed.png?raw=true)

|Entrada| Test path gerado |
|-------|------------------|
|		|	[46, 47, 48, 49, 51, 52]	|

<hr />

### Do while
![do-while](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/examples/controlFlow/do-while.png?raw=true)

#### Após o processamento
![do-while_processed](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/processing/do-while_processed.png?raw=true)

|Entrada| Test path gerado |
|-------|------------------|
|	(1,3)	|	[100, 101, 102, 103, 104, 106, 102, 103, 104, 106, 102, 103, 104, 106, 102, 103, 104, 106, 107]	|
|	(0,99)	|	[100]	|
|	(99,0)	|	[100, 101]	|
|	(2,5)	|	[100, 101, 102, 103, 104, 106, 102, 103, 104, 106, 102, 103, 104, 106, 102, 103, 104, 106, 102, 103, 104, 106, 107]	|
