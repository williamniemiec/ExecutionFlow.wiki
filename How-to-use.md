## 💡 Step by step

1. With Eclipse open, select your project, right click, go to `configure` and select the option `Convert to AspectJ Project`:
<div align="center">
    <img width=400 alt="step1" src="https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/howToUse/step1.png?raw=true" />
</div>

2. After that, select your project again, right click, go to [`AspectJ Tools`](https://github.com/williamniemiec/ExecutionFlow/blob/master/lib/aspectjtools-1.9.6.jar) and select `Configure AspectJ Build Path`:
<div align="center">
    <img width=400 alt="step2" src="https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/howToUse/step2.png?raw=true" />
</div>

3. Go to the `Inpath` tab, select `Add External JARs...` and choose application jar file :
<div align="center">
    <img width=400 alt="step3" src="https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/howToUse/step3.png?raw=true" />
</div>

4. Click `Apply and Close`:
<div align="center">
    <img width=400 alt="step4" src="https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/howToUse/step4.png?raw=true" />
</div>

5. Right-click on the project, select `Build Path` and select `Configure Build Path...`:
<div align="center">
    <img width=400 alt="step5" src="https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/howToUse/step5.png?raw=true" />
</div>

6. Click `Add External JARs...` and select the file [`aspectjtools.jar`](https://github.com/williamniemiec/ExecutionFlow/raw/master/lib/aspectjtools-1.9.6.jar). After that, click `Apply and Close`:
<div align="center">
    <img width=400 alt="step6" src="https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/howToUse/step6.png?raw=true" />
</div>

<b>⚠ Warning:</b> If there are previous versions of the application on this screen, remove all (except the current version) to avoid version conflict issues.

7. After that, when running any test method (that meets the application's restrictions) the test paths will be generated:
<div align="center">
    <img width=400 alt="step7" src="https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/howToUse/step7.png?raw=true" />
</div>

<b>Note:</b> Keep the Eclipse window active while computing the test path; otherwise, the computation may take longer than anticipated.

Note that it is possible to compute all test paths of a package at once, just run JUnit on the package (left-click on the package, go to `Run As` and select `JUnit Test`).

<a name="stop"></a>
## ⛔ Stopping execution
To stop the application, use the `Stop` button in the `ExecutionFlow` window. Do not use the eclipse stop button, otherwise the original files will not be restored. This is because the stop of the Eclipse issues a `SIGKILL` command, while the stop button in the `ExecutionFlow` window issues a `SIGTERM` command to terminate the application. See more about the difference between these two commands [here](https://major.io/2010/03/18/sigterm-vs-sigkill/).

<div align="center">
    <img width=400 alt="stop" src="https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/howToUse/stop.png?raw=true" />
</div>