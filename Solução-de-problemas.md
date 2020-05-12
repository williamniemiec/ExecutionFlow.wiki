# Solução de problemas

## Clean
Se não for gerado o test path de um ou mais métodos, talvez seja necessário executar `clean` no projeto. Para isso, siga os passos abaixo:

#### 1) Com o eclipse aberto e seu projeto também, vá em `Project` e clique em `Clean...`
![step1](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/problemsSoluction/clean/step1.png?raw=true)

#### 2) Selecione o seu projeto (nesse exemplo se chama 'ExecutionFlow' e clique em `Clean`)
![step2](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/problemsSoluction/clean/step2.png?raw=true)

#### 3) Execute o método de teste denovo e o test path será gerado
![step3](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/problemsSoluction/clean/step3.png?raw=true)


## Arquivo fonte comprometido
Caso você tenha interrompido a execução do método de teste durante o pré-processamento do arquivo fonte e este esteja comprometido (modificado devido ao pré-processamento), siga os passos abaixo para recuperar seu arquivo fonte original.

#### 1) Vá no diretório onde se encontra seu arquivo fonte (nesse exemplo o arquivo fonte que se deseja recuperar se chama 'TestClass_ControlFlow.java')
![step1](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/problemsSoluction/restoreFile/step1.png?raw=true)

#### 2) Exclua o arquivo fonte modificado ('TestClass_ControlFlow.java')
![step2](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/problemsSoluction/restoreFile/step2.png?raw=true)

#### 3) Renomeie o arquivo 'TestClass_ControlFlow.java.original' para TestClass_ControlFlow.java
![step3](https://github.com/williamniemiec/ExecutionFlow/blob/master/media/problemsSoluction/restoreFile/step3.png?raw=true)

Após isso seu arquivo fonte estará restaurado.