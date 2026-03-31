As long as we can, we'll try to maintain legacy builds for earlier Windows versions.
As of v3.1, our legacy builds run on Windows 7 (32 and 64 bits).
In order to be able to run Windows 7 builds, you will need to install Visual C 2015 redistribuable which can be found at https://www.microsoft.com/fr-fr/download/details.aspx?id=48145

Please also keep in mind that in order to use VSS, you'll need to use the corresponding bitness builds, eg 32-bit builds will run on 64-bit systems but VSS won't work, so you need to run the 64-bit builds on -64-bit systems in order to have all possible functions.