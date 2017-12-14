# Termux-JDKTools
The java class files from JDK have been converted to dex files in order to run them Android devices.

There are wrappers for certain tools added. Basically we are using `dalvikvm` command to load required classes. Building for Android is different than in standard JVM, we have an extra step of converting bytecode files to dex files. The `dx` tool takes care of that. We specify the output from `dx` tool to have the ".jar" extension. So `dx` will give a jar file that includes "_classes.dex_" file. Once we have that jar file, we call it with `java`class loader. Note that it is not the actual Java class launcher.

***


So a HelloWorld java project would require following steps:
1. Write the java source code
2. Compile it with java
3. Convert to dex format
4. Run it with `java`

We are running within the dalvik Virtual machine of android so only classes available are from the android's java so "java.awt" package is not available.
This is rather crude and potentially unstable method for working with large projects and the maximum memory heap and other parameters vary with device. 