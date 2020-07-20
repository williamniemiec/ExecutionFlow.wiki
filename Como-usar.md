# Como usar?
#### 1) No eclipse, selecione seu projeto, clique com o botão direito, vá em `configure` e selecione a opção `Convert to AspectJ Project`

![step1](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/howToUse/step1.png?raw=true)

#### 2) Após isso selecione novamente seu projeto, clique com o botão direito, vá em `AspectJ Tools` e selecione `Configure AspectJ Build Path`

![step2](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/howToUse/step2.png?raw=true)

#### 3) Vá na aba `Inpath` e selecione `Add External JARs...`. Escolha o arquivo jar da aplicação

![step3](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/howToUse/step3.png?raw=true)

#### 4) Clique em `Apply and Close`

![step4](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/howToUse/step4.png?raw=true)

#### 5) Clique com o botão direito no projeto, selecione `Build Path` e selecione `Configure Build Path...`
![step5](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/howToUse/step5.png?raw=true)

#### 6) Clique em `Add External JARs...` e selecione o arquivo [`aspectjtools.jar`](https://github.com/williamniemiec/ExecutionFlow/blob/master/lib/aspectjtools.jar). Após isso, clique em `Apply and Close`
![step6](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/howToUse/step6.png?raw=true)

#### 7) Após isso, ao executar qualquer método de teste (que cumpra as restrições da aplicação) será gerado os test paths

![step7](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/howToUse/step7.png?raw=true)

<b>OBS:</b> Mantenha a janela do eclipse ativa durante a computação do test path; caso contrário, a computação pode levar mais tempo do que o previsto.

Vale ressaltar que é possível computar todos os test paths de um pacote de uma vez, bastando executar o JUnit no pacote (clique com o botão esquerdo no pacote, vá em `Run As` e selecione `JUnit Test`)