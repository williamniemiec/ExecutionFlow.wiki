# 🔎 Troubleshooting

## Clean <a name="#clean"></a>
If the test path of one or more methods is not generated, it may be necessary to run `clean` in the project. To do this, follow the steps below:

1. With the Eclipse opened and your project too, go to `Project` and click `Clean...`:
<div align="center">
    <img height="400" alt="step1" src="https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/throubleshooting/clean/step1.png?raw=true" />
</div>

2. Select your project (in this example it's called 'ExecutionFlow' and click on `Clean`):
<div align="center">
    <img height="400" alt="step2" src="https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/throubleshooting/clean/step2.png?raw=true" />
</div>

3. Run the test method again and the test path will be generated:
<div align="center">
    <img height="400" alt="step3" src="https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/throubleshooting/clean/step3.png?raw=true" />
</div>


## <a name="corrupted-method-source-file"></a> Corrupted method source file
First, try clicking `F5` on the file to see if it is restored. Otherwise, if you have interrupted the application's execution before the processing of the method's source file is finished and it is compromised (modified due to pre-processing), follow the steps below to recover your original source file.

1. Go to the directory where your source file is (in this example the source file you want to retrieve is called 'TestClass_ControlFlow.java'):
<div align="center">
    <img alt="step1" src="https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/throubleshooting/restoreFile/method/step1.png?raw=true" />
</div>

2. Delete the modified source file ('TestClass_ControlFlow.java'):
<div align="center">
    <img alt="step2" src="https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/throubleshooting/restoreFile/method/step2.png?raw=true" />
</div>

3. Rename the file 'TestClass_ControlFlow.java.original' to `TestClass_ControlFlow.java`:
<div align="center">
    <img alt="step3" src="https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/throubleshooting/restoreFile/method/step3.png?raw=true" />
</div>

After that your source file will be restored.

<b>Note:</b> Depending on which processing was stopped, there may be several files with the `.original` extension. If there is more than one <u>for the same file</u>, restore only the one with the `.pre_processing.original` suffix and delete the other one.


## <a name="corrupted-test-method-source-file"></a> Corrupted test method source file
If you have interrupted the application's execution before generating the test paths, the test method file will be compromised. To restore the original file:

1. Go to the directory containing the test method source code (in this example the test method file name is `ControlFlowTest.java`):
<div align="center">
    <img alt="step1" src="https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/throubleshooting/restoreFile/testMethod/step1.png?raw=true" />
</div>

2. Delete the modified source file (`ControlFlowTest.java`):
<div align="center">
    <img alt="step2" src="https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/throubleshooting/restoreFile/testMethod/step2.png?raw=true" />
</div>

3. Rename the `ControlFlowTest.java.original` file to `ControlFlowTest.java`:
<div align="center">
    <img alt="step3" src="https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/throubleshooting/restoreFile/testMethod/step3.png?raw=true" />
</div>

## <a name="could-not-recover-all-backup-files"></a> It is not possible to recover all backup files
If you see this message, you will need to manually restore the application files. To do this, locate all files with the `.original` suffix in your project and replace the backup files with the original files, proceeding in the same way as the sections [Corrupted method source file](#corrupted-method-source-file) and [Corrupted test method source file](#corrupted-test-method-source-file).

## "java.lang.NoClassDefFoundError: org/aspectj/bridge/IMessageHolder"

![imessageholder-noclassdeffounderror](https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/throubleshooting/imessageholder-noclassdeffounderror.png?raw=true)

If this error occurs, it is because the library [aspectjtools.jar](https://github.com/williamniemiec/ExecutionFlow/blob/master/lib/aspectjtools.jar) is not in your project's build path. To add:

1. Right-click on the project, select `Build Path` and select `Configure Build Path...`:
<div align="center">
    <img height="400" alt="step1" src="https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/howToUse/step5.png?raw=true" />
</div>

2. Click `Add External JARs...` and select the file [`aspectjtools.jar`](https://github.com/williamniemiec/ExecutionFlow/blob/master/lib/aspectjtools-1.9.6.jar). After that, click on `Apply and Close`:
<div align="center">
    <img height="400" alt="step2" src="https://github.com/williamniemiec/ExecutionFlow/blob/master/docs/img/howToUse/step6.png?raw=true" />
</div>

## Session not found
It is likely that the build path contains old versions of the application, creating a conflict with the current one. Delete the other versions and leave only the current one.

## Out of memory
Run the IDE eclipse with the following command (via command line):
> ./eclipse.exe -vmargs -Xmx512M
