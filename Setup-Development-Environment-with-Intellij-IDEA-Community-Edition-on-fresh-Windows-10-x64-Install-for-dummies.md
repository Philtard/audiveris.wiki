Download and Install the JAVA SE Development Kit 8 [http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html), by clicking the Checkbox next to 'Accept License Agreement' and using the Downloadlink for 'Windows x64'. Leave the default settings during installation, just 'Next', 'OK' and whatnot until it's finished and click 'Close'.

Download and Install GIT for Windows from [https://git-scm.com/download](https://git-scm.com/download). If the settings during the GIT Installer sound like gibberish to you, I suggest leaving all at their default values, except on the last page 'Completing the Git Setup Wizard' remove the check at 'View Release Notes', because who cares, then click Finish.

Download the Intellij IDEA Community Edition [https://www.jetbrains.com/idea/download/#section=windows](https://www.jetbrains.com/idea/download/#section=windows) from and run the Installer. At the time of writing this, the current version is 2018.2.
If not mentioned otherwise, all default settings of the installer are left unchanged.

Run Intellij IDEA Community Edition (click 'OK' at the 'Complete Installation' Dialog if you don't know whether or not to import any settings to not import any of whatever crappy settings you may or may not have stored, which I assume didn't bring you bliss anyway, since you're now reading this).
Memorize and accept the license and click 'Skip Remaining and Set Defaults' on the 'Customize Inteelij IDEA' Dialog.

At the 'Welcome to Intellij IDEA' Dialog select 'Git' from the Dropdown unter 'Check out from Version Control'.

Click on 'Log in to GitHub...', select the option to enter your access token, enter it, click 'Log In'. Now the dropdown menu contents of the URL Textbox in the 'Clone Repository' Dialog displays all your repositories. Select Audiveris from the URL dropdown and click 'Clone'.

Confidently click 'Yes' at the dialog prompt about the creation of an Intellij Project from the checked out sources.

Click Next and leave all settings at default until you're asked to select a JDK. Click the '+' Icon in the top left, a dropdown menu appears, select 'JDK' and select 'C:\Program Files\Java\jdk1.8.0_[some version nr]', click 'OK' and 'Finish'.

Close the Tips of the Day.

Press Alt+1 to open the Project View, now a dialog asks you whether to import gradle project. Click 'Import Gradle project'.
**Select 'Use gradle 'wrapper' task configuration and click OK.**

Don't add anything to git if asked by Intellij now ('Cancel') while waiting till the gradle build runs through. You can have a look outside or whatnot, since this takes a couple minutes, listen to your body, maybe some place is itching or sth, for me some spot on the back was, which I scratched and I must say, it was pleasant.

Ok, so after gradle did it's stuff you can open the gradle Tool Window (either right side on the IDE 'Gradle' or via Menu 'View -> Tool Windows -> Gradle'

Click on 'Audiveris -> Tasks -> application -> run' and wait till the application window opens up.

While writing this I went along on a VM with a fresh Windows 10 Installation and it worked for me without any Errors in the Log.