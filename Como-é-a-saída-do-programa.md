# Como é a saída do programa?
Por padrão há dois tipos de saída: no console ou em arquivo. No console será exibido nesta ordem:
- Assinatura do método de teste
- Assinatura do método testado
- Test paths do método testado

Já no arquivo a saída será:
- Assinatura do método de teste
- Test paths do método testado

<b>OBS:</b> A assinatura do método testado estará no caminho até os test paths. Ela é explicada logo abaixo.

### Console
A saída consiste em exibir um header com o texto "EXPORT" seguido do padrão citado acima. Um exemplo pode ser visto [aqui](https://github.com/williamniemiec/ExecutionFlow/tree/master/examples#Exemplo).

### Arquivo
Em arquivos será criado um diretório (por padrão será "testPaths") e nele serão criados diretórios no seguinte formato:
> package_name/class_name.method_name(arguments)

Para exemplificar, suponha que será gerado o test path do método com essa assinatura:
> againstRequirements.AgainstRequirementsTestClass.factorial(long)

Os test paths desse método serão postos nesse diretório:
> testPaths/againstRequirements/AgainstRequirementsTestClass.factorial(long)

Um exemplo real desse método pode ser encontrado [aqui](https://github.com/williamniemiec/ExecutionFlow/tree/master/testPaths/againstRequirements/AgainstRequirementsTestClass.factorial(long)).