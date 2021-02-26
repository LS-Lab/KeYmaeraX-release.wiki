# FAQ

For troubleshooting, run KeYmaera X from the command line with
    
    java -jar keymaerax.jar

## Missing/wrong Mathematica/Wolfram Engine native library configuration

The command line prints and error

    Fatal error: cannot find the required native library named JLinkNativeLibrary.

Solution: Search the file `libJLinkNativeLibrary.jnilib` (MacOS), `libJLinkNativeLibrary.so` (Linux), or `JLinkNativeLibrary.dll` (Windows). Open the KeYmaera X preferences and enter the path without file name, or edit the configuration file `~/.keymaerax/keymaerax.conf` (on Windows: `C:\Users\[You]\.keymaerax\keymaerax.conf`) to fix the entry `MATHEMATICA_JLINK_LIB_DIR` or `WOLFRAMENGINE_JLINK_LIB_DIR`.