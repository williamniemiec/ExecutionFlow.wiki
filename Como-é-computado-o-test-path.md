# Como é computado o test path?
Infelizmente, não consegui desenvolver um método que compute com 100% de precisão o test path. A abordagem utilizada não computa test paths errados, mas omite algumas linhas que deveriam aparecer. Essas omissões ocorrem com maior frequência em switches, if-else's e try-catches. Além disso, a aplicação não considera linhas em que são declarados variáveis sem inicializá-las.
Para a computação do test path são utilizadas duas abordagens:

- Via debugging ([JDB](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/core/JDB.java))

Essa técnica basicamente consiste em adicionar um breakpoint na linha de invocação do método em que se deseja obter o test path, realizar um 'step into' e, enquanto estiver dentro do método, realizar 'step over', coletando a linha executada após cada 'step over'. Quando sair do método, é executado 'cont' para abranger métodos que são invocados dentro de um laço de repetição. Se for atingido outro breakpoint, executa os procedimentos acima novamente (significa que método está em um laço de repetição e está em uma nova iteração); senão, encerra o JDB retornando o(s) test path(s) gerado(s).

- Via análise do bytecode da classe ([CheapCoverage](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/core/CheapCoverage.java))

Essa técnica analisa o bytecode da classe e irá simular a execução da classe invocando os métodos coletados pelos aspectos e, para cada linha desses métodos executada, esta será salva em uma lista. Após o término da execução, estará gerado o test path do método, bastando salvá-lo e executar os mesmos procedimentos para o próximo método (se houver).

Foram utilizadas duas técnicas porque elas se complementam. A técnica da análise do bytecode da classe é muito rápida, mas omite diversas linhas na computação do test path. Já a técnica do debugging abrange bem mais linhas, mas ela sempre considera a última linha do método como executada, mesmo que seja executado um 'return' antes do final do método (imagem abaixo), enquando que a abordagem anterior não. Além disso, ela é mais lenta para o cálculo do test path. 
![jdb_endMethod](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/example/jdb_endMethod.png?raw=true)


Por fim, ao utilizar as duas abordagens, computa-se com maior precisão o test path. Porém, ainda há linhas que são omitidas, principalmente em estruturas if-else e switch. Acredito que não há uma maneira direta de obter essas linhas, pois como o código é convertido em assembler antes de ser executado, essa conversão não é fiél ao formato do código. Em outras palavras, um switch possui uma conversão em assembler diferente da implementação do código. A mesma coisa ocorre com a estrutura if-else (na verdade não existirá no código assembler um 'if-else'). Para ficar mais claro, a imagem abaixo exibe um código com if-else e ao lado seu código em assembler (na verdade em bytecode - que é próximo ao assembler - obtido utilizando `javap -verbose`). Percebe-se que o if-else foi convertido para if's. Essa conversão não mudará o comportamento do programa, isto é, o resultado final que ele gera; porém, ela influência diretamente o cálculo do test path, pois este é sensível as linhas de execução do programa.

### Código fonte
![sourceFile](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/examples/controlFlow/if-else_noAsm.png?raw=true)

### Código assembler - bytecode
![asmFile](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/examples/controlFlow/if-else_asm.png?raw=true)