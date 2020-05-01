# Como é computado o test path?
Infelizmente, não consegui desenvolver um método que compute com 100% de precisão o test path. A abordagem utilizada não computa test paths errados, mas omite algumas linhas que deveriam aparecer. Essas omissões ocorrem com maior frequência em switches, if-else's e try-catches. Além disso, a aplicação não considera linhas em que são declarados variáveis sem inicializá-las.
Para a computação do test path é utilizada a análise do código via debugging ([classe JDB](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/core/JDB.java)). Essa técnica basicamente consiste em adicionar um breakpoint na linha de invocação do método em que se deseja obter o test path, realizar um 'step into' e, enquanto estiver dentro do método, realizar 'step over', coletando a linha executada após cada 'step over'. Quando sair do método, é executado 'cont' para abranger métodos que são invocados dentro de um laço de repetição. Se for atingido outro breakpoint, executa os procedimentos acima novamente (significa que método está em um laço de repetição e está em uma nova iteração); senão, encerra o JDB retornando o(s) test path(s) gerado(s).

Anteriormente, o test path era calculado via análise do bytecode da classe ([classe CheapCoverage](https://github.com/williamniemiec/ExecutionFlow/blob/core_asm/src/executionFlow/core/CheapCoverage.java)). Essa técnica analisava o bytecode da classe e simulava a execução da classe invocando os métodos coletados pelos aspectos e, para cada linha desses métodos executada, esta será salva em uma lista. Após o término da execução, estaria gerado o test path do método, bastando salvá-lo e executar os mesmos procedimentos para o próximo método (se houver). Essa abordagem está disponível no branch [core_asm](https://github.com/williamniemiec/ExecutionFlow/tree/core_asm) e não é mais utilizada pois omitia muitas linhas no test path. Porém, vale ressaltar que esta é muito mais rápida que a técnica de debugging. A imagem abaixo mostra uma dessas omissões.

#### CheapCoverage - método recebendo como entrada valor 2
![if-else](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/examples/controlFlow/if-else.png?raw=true)
| Test path esperado | Test path gerado |
|--------------------|------------------|
|	[11, 15, 17, <b>19</b>, <b>21</b>, 22, 25]	|	[11, 15, 17, 22, 25]	|

Além disso, há uma observação importante sobre o JDB: ele sempre considera a última linha do método como executada, mesmo que ocorra um retorno antes do fim (no CheapCoverage isso não ocorre). Veja o exemplo abaixo:

![jdb_endMethod](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/examples/jdb_endMethod.png?raw=true)

Uma tentativa de resolver esse problema foi utilizando as duas abordagens e fazendo um 'merge' entre os test paths computados por ambas (branch [core_hybrid](https://github.com/williamniemiec/ExecutionFlow/tree/core_hybrid)), mas não segui com esse método pois o CheapCoverage possui outras limitações, como o fato de não funcionar com classes que utilizam o padrão de projeto ['builder'](https://www.geeksforgeeks.org/builder-design-pattern/), entre outros.

Por fim, optei por seguir usando a abordagem via debug (JDB), pois dessa forma computa-se com maior precisão o test path. Porém, ainda há linhas que são omitidas, principalmente em estruturas if-else e switch. Acredito que não há uma maneira direta de obter essas linhas, pois como o código é convertido em assembler antes de ser executado (bytecode no caso do Java), essa conversão não é fiel ao formato do código. Em outras palavras, um switch possui uma conversão em assembler diferente da implementação do código. A mesma coisa ocorre com a estrutura if-else (na verdade não existirá no código assembler um 'if-else', pois este será convertido em if's e goto's). Para ficar mais claro, a imagem abaixo exibe um código com if-else e ao lado seu código em assembler (na verdade em bytecode - que é próximo ao assembler - obtido utilizando `javap -verbose`).

### Código fonte
![sourceFile](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/examples/controlFlow/if-else_noAsm.png?raw=true)

### Código assembler - bytecode
![asmFile](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/examples/controlFlow/if-else_asm.png?raw=true)

Perceba que o if-else foi convertido para if's e goto's. Essa conversão não mudará o comportamento do programa, isto é, o resultado final que ele gera; porém, ela influência diretamente o cálculo do test path, pois este é sensível as linhas de execução do programa.