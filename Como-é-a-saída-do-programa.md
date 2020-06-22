# Como é a saída do programa?
Por padrão há dois tipos de saída: no console ou em arquivo. No console será exibido nesta ordem:
- Assinatura do método de teste
- Assinatura do método testado
- Test paths do método testado

Já no arquivo a saída será:
- Assinatura do método de teste
- Test paths do método testado

### Console
A saída consiste em exibir um header com o texto "EXPORT" seguido do padrão citado acima. Um exemplo pode ser visto [aqui](https://github.com/williamniemiec/ExecutionFlow/tree/master/examples#Exemplo).

### Arquivo
Em arquivos será criado um diretório (por padrão será "testPaths") e nele serão criados diretórios no seguinte formato:
> package_name/class_name.method_name(parameter_types)

Para exemplificar, suponha que será gerado o test path do método com essa assinatura:
> controlFlow.TestClass_ControlFlow.ifElseMethod(int)

Os test paths desse método serão postos nesse diretório:
> testPaths/controlFlow/TestClass_ControlFlow.ifElseMethod(int)

Um exemplo real desse método pode ser encontrado [aqui](https://github.com/williamniemiec/ExecutionFlow/tree/master/testPaths/controlFlow/TestClass_ControlFlow.ifElseMethod(int)).