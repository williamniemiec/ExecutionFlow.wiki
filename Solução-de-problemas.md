# Solução de problemas

## Clean
Se não for gerado o test path de um ou mais métodos, talvez seja necessário executar `clean` no projeto. Para isso, siga os passos abaixo:

#### 1) Com o eclipse aberto e seu projeto também, vá em `Project` e clique em `Clean...`
![step1](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/problemsSoluction/clean/step1.png?raw=true)

#### 2) Selecione o seu projeto (nesse exemplo se chama 'ExecutionFlow' e clique em `Clean`)
![step2](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/problemsSoluction/clean/step2.png?raw=true)

#### 3) Execute o método de teste denovo e o test path será gerado
![step3](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/problemsSoluction/clean/step3.png?raw=true)


## <a name="restoring-src-invoked"></a> Arquivo fonte comprometido
Em primeiro lugar, tente clicar `F5` no arquivo para ver se ele é restaurado. Caso contrário, caso você tenha interrompido a execução da aplicação antes de ser concluído o processamento do arquivo fonte do método e este esteja comprometido (modificado devido ao pré-processamento), siga os passos abaixo para recuperar seu arquivo fonte original.

#### 1) Vá no diretório onde se encontra seu arquivo fonte (nesse exemplo o arquivo fonte que se deseja recuperar se chama 'TestClass_ControlFlow.java')
![step1](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/problemsSoluction/restoreFile/method/step1.png?raw=true)

#### 2) Exclua o arquivo fonte modificado ('TestClass_ControlFlow.java')
![step2](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/problemsSoluction/restoreFile/method/step2.png?raw=true)

#### 3) Renomeie o arquivo 'TestClass_ControlFlow.java.original' para TestClass_ControlFlow.java
![step3](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/problemsSoluction/restoreFile/method/step3.png?raw=true)

Após isso seu arquivo fonte estará restaurado.

<b>OBS:</b> Dependendo de qual processamento foi interrompido, pode haver vários arquivos com a extensão `.original`. Caso haja mais de um <u>para o mesmo arquivo</u>, restaure apenas o que contém o sufixo `.pre_processing.original` e delete o outro.

## <a name="restoring-src-test-method"></a> Arquivo fonte do método de teste comprometido
Caso você tenha interrompido a execução da aplicação antes da geração dos test paths, o arquivo do método de teste ficará comprometido. Em todo local do código que existe uma anotação `@Test` terá a anotação [`@_SkipInvoked`](https://github.com/williamniemiec/ExecutionFlow/blob/master/src/executionFlow/runtime/_SkipInvoked.java) ao lado, além de outras modificações. Para restaurar o arquivo original:

#### 1) Vá até o diretório que contem o código fonte do método de teste (nesse exemplo o nome do arquivo do método de teste é 'ControlFlowTest.java')
![step1](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/problemsSoluction/restoreFile/testMethod/step1.png?raw=true)

#### 2) Exclua o arquivo fonte modificado ('ControlFlowTest.java')
![step2](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/problemsSoluction/restoreFile/testMethod/step2.png?raw=true)

#### 3) Renomeie o arquivo 'ControlFlowTest.java.original' para ControlFlowTest.java
![step3](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/problemsSoluction/restoreFile/testMethod/step3.png?raw=true)

## <a name="could-not-recover-all-backup-files"></a> It is not possible to recover all backup files
Caso exiba essa mensagem será necessário restaurar manualmente os arquivos da aplicação. Para isso, localize todos os arquivos com o sufixo `.original` em seu projeto e substitua os arquivos backup pelos arquivos originais, procedendo da mesma maneira que as seções [Arquivo fonte comprometido](#restoring-src-invoked) e [Arquivo fonte do método de teste comprometido](#restoring-src-test-method)

## "java.lang.NoClassDefFoundError: org/aspectj/bridge/IMessageHolder"

![imessageholder-noclassdeffounderror](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/problemsSoluction/imessageholder-noclassdeffounderror.png?raw=true)

Caso esse erro ocorra é porque o arquivo [aspectjtools.jar](https://github.com/williamniemiec/ExecutionFlow/blob/master/lib/aspectjtools.jar) não está no build path do seu projeto. Para adicionar:

1) Clique com o botão direito no projeto, selecione `Build Path` e selecione `Configure Build Path...`

![step1](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/howToUse/step5.png?raw=true)

2) Clique em `Add External JARs...` e selecione o arquivo [`aspectjtools.jar`](https://github.com/williamniemiec/ExecutionFlow/blob/master/lib/aspectjtools.jar). Após isso, clique em `Apply and Close`

![step2](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/howToUse/step6.png?raw=true)


## Finalização JDK
Se você parar a execução da aplicação antes dela terminar pode ocorrer de o processo da aplicação continuar executando, o que pode deixar seu computador lento. Para encerrar definitivamente a aplicação, abra o gerenciador de tarefas e finalize o processo chamado `OpenJDK Platform binary`
![finalize-jdk](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/problemsSoluction/jdk_end.png?raw=true)