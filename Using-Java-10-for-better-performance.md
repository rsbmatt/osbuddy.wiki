Java 10 was released recently.

Using it instead of the much older java 8 can help with memory usage and garbage collection problems.

First, install it;

http://www.oracle.com/technetwork/java/javase/downloads/jre10-downloads-4417026.html

Next download the OSBuddy.jar and place it in the OSBuddy folder. You can find it in your windows user folder. Or enter %USERPROFILE%\OSBuddy into windows start search or the run menu.

Finally open notepad and copy the following lines. Save it on your desktop as OSBuddy.bat remembering to set the file type to all files. *.*

`@echo off`\
`start javaw -Xmx512m -Xss2m -XX:+UseG1GC -XX:CompileThreshold=1500 -Dsun.java2d.noddraw=false -Dnofork=true -jar "%USERPROFILE%\OSBuddy\OSBuddy.jar"`\
`exit`

Double click OSBuddy.bat to start the client.

Confirm OSBuddy is using Java 10 using the diagnostic window found in the client links menu.

![](https://i.imgur.com/DssLjeW.png)