# FAQ

For troubleshooting, run KeYmaera X from the command line with
    
    java -jar keymaerax.jar

## Missing/wrong MathKernel

KeYmaera X displays 
    
    Warning: Limited functionality: Neither Mathematica nor Wolfram Engine is configured

Effect: Mathematica is not available, KeYmaera X will use Z3 instead and work with limited functionality.

Solution: Open the KeYmaera X preferences and enter/fix the path (default paths give hints where to search), or edit the configuration file `~/.keymaerax/keymaerax.conf` (on Windows: `C:\Users\[You]\.keymaerax\keymaerax.conf`) to fix the entry `MATHEMATICA_LINK_NAME` or `WOLFRAMENGINE_LINK_NAME`.

## Missing/wrong Mathematica/Wolfram Engine native library configuration

The command line prints and error

    Fatal error: cannot find the required native library named JLinkNativeLibrary.

Effect: Mathematica is not available, KeYmaera X will use Z3 instead and work with limited functionality.

Solution: Search the file `libJLinkNativeLibrary.jnilib` (MacOS, inside the `/Applications/Mathematica.app` package), `libJLinkNativeLibrary.so` (Linux), or `JLinkNativeLibrary.dll` (Windows). Open the KeYmaera X preferences and enter the path without file name, or edit the configuration file `~/.keymaerax/keymaerax.conf` (on Windows: `C:\Users\[You]\.keymaerax\keymaerax.conf`) to fix the entry `MATHEMATICA_JLINK_LIB_DIR` or `WOLFRAMENGINE_JLINK_LIB_DIR`.