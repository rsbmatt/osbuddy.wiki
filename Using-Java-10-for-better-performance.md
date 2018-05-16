Java 10 was released recently.

Using it instead of the much older java 8 can help with memory usage and garbage collection problems.

* First, You'll have to install it;

````````http://www.oracle.com/technetwork/java/javase/downloads/jre10-downloads-4417026.html

* Next, download the [Osbuddy.jar](http://cdn.rsbuddy.com/live/f/loader/OSBuddy.jar) and place it in your OSBuddy folder. You can find it in your windows user folder. Or enter %USERPROFILE%\OSBuddy into windows start search or the run menu.

* Finally, open notepad and copy and paste the following lines: 

`@echo off`\
`start javaw -Xmx512m -Xss2m -XX:+UseG1GC -XX:CompileThreshold=1500 -Dsun.java2d.noddraw=false -Dnofork=true -jar "%USERPROFILE%\OSBuddy\OSBuddy.jar"`\
`exit`

Once you've done that, save it on your desktop as OSBuddy.bat remembering to set the file type to all files. *.*

You can now double click your new OSBuddy.bat file to start the client.

To confirm that OSBuddy is using Java 10 by using the diagnostic window found in the client links menu as shown below.

![](https://i.imgur.com/DssLjeW.png)