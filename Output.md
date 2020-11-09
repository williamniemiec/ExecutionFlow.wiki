# 🖨 Output

## Test path
Por padrão há dois tipos de saída: no console ou em arquivo. No console será exibido nesta ordem:
- Assinatura do método de teste
- Assinatura do método testado
- Test paths do método testado

Já no arquivo a saída será:
- Assinatura do método de teste
- Test paths do método testado

### Console
A saída consiste em exibir um header com o texto "EXPORT" seguido do padrão citado acima. Um exemplo pode ser visto [aqui](https://github.com/williamniemiec/ExecutionFlow#exemplo-de-sa%C3%ADda---simpletestpath).

<a name="tp-file"></a>
### Arquivo 
Em arquivos será criado um diretório (por padrão será `results`) e nele serão criados diretórios no seguinte formato:
> package_name/class_name.method_name(parameter_types)

Para exemplificar, suponha que será gerado o test path do método com essa assinatura:
> controlFlow.TestClass_ControlFlow.ifElseMethod(int)

Os test paths desse método serão postos nesse diretório:
> testPaths/controlFlow/TestClass_ControlFlow.ifElseMethod(int)

Um exemplo real desse método pode ser encontrado [aqui](https://github.com/williamniemiec/ExecutionFlow/tree/master/examples/results/examples/controlFlow/TestClass_ControlFlow.ifElseMethod(int)).

## Métodos invocados pelo método / construtor testado
A geração será em um arquivo CSV contendo o método / construtor testado seguido dos métodos invocados por este. O arquivo será salvo, por padrão, no mesmo diretório dos test paths: `results`, sendo que o nome do arquivo é `MethodsCalledByTestedMethod.csv` (se for relativo a um método testado) ou `MethodsCalledByTestedConstructor.csv` (se for relativo a um construtor testado).

## Métodos de teste que testam o método / construtor testado
A geração será em um arquivo CSV contendo o método / construtor testado seguido dos métodos de teste que invocam ele. O arquivo será salvo, por padrão, no mesmo diretório dos test paths: `results`, sendo que seu nome será `Testers`.

<a name="src"></a>
## Arquivo fonte processado
Será exportado em um arquivo chamado `SRC.txt` o código fonte modificado no [processamento](https://github.com/williamniemiec/ExecutionFlow/wiki/Processamentos) realizado pela aplicação. O test path será computado a partir dele, e ele se encontra na [mesma estrutura de onde fica os test paths](#tp-file).