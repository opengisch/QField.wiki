## 1. Getting the packages

### OSGeo4A
Download the package you need here https://github.com/opengisch/OSGeo4A/releases according to the `osgeo4a_version`, you can find in the file `opengisch/QField/sdk.conf` ...

### Android SDK, Android NDK and QT
Download the package you need according to the path in the `opengisch/OSGeo4A/qt-ndk.txt` or the version in `opengisch/OSGeo4A/Dockerfile` first line `FROM opengisch/docker-qt-ndk:`

### Put everything together
Looks e.g. like this:
```
$ ls -l $HOME/qfield_devenv/
total 16
drwxr-xr-x 13 maya maya 4096 Jan 14  2019 android-ndk
drwxr-xr-x  9 maya maya 4096 Sep 30 13:14 android-sdk
drwxr-xr-x  6 maya maya 4096 Dez  3 20:08 osgeo4a
drwxr-xr-x  3 maya maya 4096 Sep 30 13:13 Qt
```

## 2. Configuration in Qt Creator

### JDK, NDK and SDK

Options -> Devices -> 

Like e.g.:
- JDK Location:  `/usr/lib/jvm/java-1.8.0-openjdk-amd64`
- Android SDK Location:  `$HOME/qfield_devenv/android-sdk`
- Android NDK Location:  `$HOME/qfield_devenv/android-ndk`

### Qt Version

Options -> Kits -> Qt Versions -> 

- qmake location:  `$HOME/qfield_devenv/Qt/5.13.1/android_arm64_v8a/bin/qmake`

### Clang Compilers

Options -> Kits -> Compilers ->

Add C Clang Compiler manually with settings like e.g.:
- Compiler path:  `$HOME/qfield_devenv/android-ndk/toolchains/llvm/prebuilt/linux-x86_64/bin/clang`
- Plattform codegen flags:  `-target aarch64-linux-android`
- Plattform linker flags:  `-target aarch64-linux-android`

Add C++ Clang Compiler manually with settings like e.g.:
- Compiler path:  `$HOME/qfield_devenv/android-ndk/toolchains/llvm/prebuilt/linux-x86_64/bin/clang++`
- Plattform codegen flags:  `-target aarch64-linux-android`
- Plattform linker flags:  `-target aarch64-linux-android`

### Kit Configuration

Create your Kit accordingly if not created automatically.

![image (1)](https://user-images.githubusercontent.com/28384354/70246000-4a1a3500-1777-11ea-9462-eaabb2c4e255.png)

## 3. Debugging

When debugging most possibly a SIGILL signal is received what stops the process.

Deactivate it:

Options -> Debugger -> GDB -> 

- Additional Startup Commands:  `handle SIGILL nostop`

Info from here: https://stackoverflow.com/questions/25708907/ssl-library-init-cause-sigill-when-running-under-gdb 