This guide describes how to set up Drake in the new JetBrains CLion IDE and has been tested with CLion EAP 141.1935. It is assumed that drake-distro is [already installed.](Installation-and-QuickStart) CLion support is currently experimental. I wrote this guide based on my OSX setup. I tried it on Ubuntu, and CLion got stuck loading the CMake Project forever on my machine. But maybe it will work for you.

### Installing CLion
1. Go to http://confluence.jetbrains.com/display/CLION/Early+Access+Program. Download the EAP (Early Access Program) version of CLion. As opposed to the latest official release, the EAP version has lldb support, which allows you to debug mex files in OSX. For OSX, choose the version with bundled custom JDK.
1. Install CLion. Exact steps depend on your platform, but it's straightforward. Just using defaults for everything is fine. You now have a 30-day trial version of CLion. Either try it out as is, or get a free academic license [here](https://www.jetbrains.com/shop/eform/students).

### Setting up Drake in CLion
We'll set up CLion to build Drake only. The dependencies will just be built from the command line.

1. Build drake-distro from the command line.
1. In the Welcome to CLion screen, click 'Import Project from Sources'.
1. Browse to the drake subfolder of your drake-distro install and click OK.
1. When asked whether to overwrite the existing CMakeLists.txt, just click Open Project.
1. Go to CLion Preferences (on OSX, CLion-EAP > Preferences, on Ubuntu, File > Settings). Note that this preferences window comprises both global settings and project-specific settings (as noted by the text 'for current project' on some of the preference pages).
1. Browse to Build, Execution, Deployment > CMake
1. Under CMake Options, fill in `-D CMAKE_INSTALL_PREFIX=/Users/twan/code/drake-distro/build` or whatever the path to your drake-distro build folder may be.
1. Under Build Output Path, fill in `pod-build`
1. Click OK. CLion will take about a minute to reload the CMake Project. If everything is in order, there should only be a warning in the CMake Problems pane regarding Policy CMP0042 not being set. For fun, check out the CMake Cache pane too by the way; it's pretty handy.
1. If CLion asks you about unregistered VCS roots, you can just add them.

### Building
To build Drake (and only Drake, this assumes that dependencies were already built!):

1. Go to Run > Edit Configurations.
1. Select 'Build All' and click OK.
1. Click Run > Build (or use the keyboard shortcut).
Note that it's possible to select any CMake target you want from the Edit Configurations menu. This can come in very handy when you want to quickly iterate on a e.g. a specific executable without building all of Drake all the time.

### Code formatter settings
Since we currently don't have an up to date style guide, this is kind of up to you, but I would at least change the indentation settings.

1. Go to the preferences menu.
1. Go to Editor > Code Style > C/C++
1. Set it up the way you like. In the future, we should export code style settings we agree upon and have everybody import them.

### Running a C++ executable
1. Go to Run > Run...
1. Click an executable, or start typing to find your favorite executable and hit enter.

### Debugging .mex functions in OSX
1. Go to Run > Edit Configurations
1. Click the + in the top left corner to create a new Run/Debug Configuration.
1. Name it Matlab
1. Use All targets as the Target
1. For Executable, click on the drop-down menu, scroll all the way down and click Select Other...
1. Browse to your Matlab executable. For OSX you can just use Applications/MATLAB_R2014a.app or something similar.
1. As the working directory, use /Users/twan/code/drake-distro/drake (adapted to your system)
1. Under Environment Variables, add a variable GRB_LICENSE_FILE and set it to the absolute path of your Gurobi license file. If you don't do this, Gurobi will not be able to find the license file since Gurobi relies on either the GRB_LICENSE_FILE or the HOME environment variable (if the license file is in the default location) to find it.
1. Leave everything else as is. Click OK to save the Run/Debug Configuration.
1. Click Run > Debug Matlab.
1. Once CLion is done building and you're in the Debug pane, click the Debugger tab and then the LLDB subtab.
1. Enter the following: `process handle -p true -n false -s false SIGSEGV SIGBUS` (taken from http://www.mathworks.com/help/matlab/matlab_external/debugging-on-mac-platforms.html) and hit enter.
1. Click Resume Program (play button) twice. Matlab should start up. Once it's started, you can run whatever Matlab code you like. You can set breakpoints in the C++ code in CLion, and if that code is called from Matlab and the breakpoint is hit, you'll be able to step through in CLion and inspect variables.

Note: if Matlab asks for activation, you'll need to copy the license (.lic) file from ~/.matlab/R2014b_licenses (or whatever version of Matlab you have) to the licenses subfolder of your Matlab installation (e.g. /Applications/MATLAB_R2014b.app/licenses). If the licenses subfolder does not exist, create it.