## 💡 Passo a passo

#### 1) No eclipse, selecione seu projeto, clique com o botão direito, vá em `configure` e selecione a opção `Convert to AspectJ Project`
<img width=500 alt="step1" src="https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/howToUse/step1.png?raw=true" />

#### 2) Após isso selecione novamente seu projeto, clique com o botão direito, vá em `AspectJ Tools` e selecione `Configure AspectJ Build Path`
<img width=500 alt="step2" src="https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/howToUse/step2.png?raw=true" />

#### 3) Vá na aba `Inpath` e selecione `Add External JARs...`. Escolha o arquivo jar da aplicação
<img width=500 alt="step3" src="https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/howToUse/step3.png?raw=true" />

#### 4) Clique em `Apply and Close`
<img width=500 alt="step4" src="https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/howToUse/step4.png?raw=true" />

#### 5) Clique com o botão direito no projeto, selecione `Build Path` e selecione `Configure Build Path...`
<img width=500 alt="step5" src="https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/howToUse/step5.png?raw=true" />

#### 6) Clique em `Add External JARs...` e selecione o arquivo [`aspectjtools.jar`](https://github.com/williamniemiec/ExecutionFlow/raw/master/lib/aspectjtools-1.9.6.jar). Após isso, clique em `Apply and Close`
<img width=500 alt="step6" src="https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/howToUse/step6.png?raw=true" />

<b>⚠ Importante:</b> Se houver versões anteriores da aplicação nessa tela, remova todas (menos a versão atual) para evitar problemas de conflito de versões.

#### 7) Após isso, ao executar qualquer método de teste (que cumpra as restrições da aplicação) será gerado os test paths
<img width=500 alt="step7" src="https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/howToUse/step7.png?raw=true" />

<b>OBS:</b> Mantenha a janela do eclipse ativa durante a computação do test path; caso contrário, a computação pode levar mais tempo do que o previsto.

Vale ressaltar que é possível computar todos os test paths de um pacote de uma vez, bastando executar o JUnit no pacote (clique com o botão esquerdo no pacote, vá em `Run As` e selecione `JUnit Test`)

<a name="stop"></a>
## ⛔ Parar a execução
Para parar a aplicação, utilize o botão `Stop` na janela `Execution Flow - Remote control`. Não use o botão stop do eclipse, pois senão os arquivos originais não serão restaurados. Isso ocorre porque o stop do eclipse emite um comando SIGKILL, enquanto que o botão stop da janela `Execution Flow - Remote control` emite um comando SIGTERM para finalizar a aplicação. Veja [aqui](https://major.io/2010/03/18/sigterm-vs-sigkill/) mais sobre a diferença desses dois comandos.

<img width=500 alt="stop" src="https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/howToUse/step1.png?raw=true" />