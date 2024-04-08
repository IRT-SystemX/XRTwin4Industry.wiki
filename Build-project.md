## Univeral Windows Plateform

The Universal Windows plateform (UWP) serves for both Microsoft Hololens and Windows Mixed Reality Portal Simulator. 

In order to build a project for UWP plateform, the following steps must be followed

1. Inside Unity, make sure the plateform is set to UWP (the architecture doesn't matter for now) 
2. Build the project via the Unity build menu
3. Inside your build folder, find the .sln file, and open it with visual studio
4. Follow the next steps depending on your plateform

### Microsoft Hololens 2

### Windows Mixed Reality Portal Simulator

1. In Visual Studio, select Project-\>publish-\>create a package
2. Leave the distribution and signature settings to default, or put your own
3. Put the right version number
4. Select x64 architecture
5. Once the build is done, open the output folder and run the install script
6. Finally, you can execute the .appx file, which will open the simulator