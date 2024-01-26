# Setting up the Development Environment
If you are not using Intellij IDEA with the Minecraft Development plugin installed I highly recommend you do so now.

This plugin uses ViciousLib for Reflection and configuration purposes. For the time being there are some extra steps you need to take to use the library. Follow step 2 [https://github.com/Vicious-Development/ViciousLib/wiki](here). Use environment variables! 

Once you have set up your env variables, simply import the gradle project. You should now be ready to code.

# Building the jar
Do not use gradle build, this will not include ViciousLib in the output. Use the task shadowJar, it will generate a jar in build/libs with 'all' at the end.

