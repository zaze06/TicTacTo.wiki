if you game dosent start follow this guid

# Is the path set?
Normally when you install java the installation program adds java to the path automatically.
But if you extracted a zip or made your own java version this may not be the case so make sure that the path is set by this command
`java -version` if the path is set this should return whit something like this
![](http://4zellen.se/zacharias/TicTacTo/Sk%C3%A4rmbild%202021-07-01%20222427.png)
# Java isent installed
If the preview one game something that indicates that java isent a command for example in the command prompt on windows it while say
```
'java' is not recognized as an internal or external command,
operable program or batch file.
```
then java isent installed or the path is not set but siens you read to this part I guse you don't have java installed.
1. go to https://adoptopenjdk.net/
2. click on `other builds`
3. select `OpenJDK 8 (LTS)`
4. next to `Operating System` select your os
5. find the one for your architecture for your os `x86` means 32 bit and `x64` is 64 bit 
6. click the button next to where it says `JRE <X>MB` and `.msi` for windows `.pkg` for mac `.tar.gz` for Linux
7. if you get an installation program run it and get thru the steps
8 Now you have java 8
#  class version error?
if you get an error that says something about class version then you ether have a to old or to now java version so follow the steps in the [Java isent installed](https://github.com/zaze06/TicTacTo/wiki/My-game-isent-starting#java-isent-installed) to get java 8 instaled
