## test on android emulator / device

It's a pain. Here is a potential process to make it working

1 download android studio
1 download sdk for the targetted machine
1 goes in src/asset/others. extract the folder tools/template and put in 
    user/appdata/android/android-sdk/tools
    user/appdata/android/tools
1 have simple project in android studio, 
    tools/android/sync projects with gradle files
    compile it and make it running in emulator
