# Overview

Deploying the Encouragement app to a physical device allows it to be used by a child. Using a finger to press the big blue "Did it!" button is so much easier than using a mouse to virtually press the same button in the app running on a virtual device. It's much more satisfying, too.

# Approach

The first step in deploying an app is to create a signed APK. From the Build menu, select "Generate Signed APK..." and follow the series of dialogs to generate a signed APK.

Given a signed APK, the `adb` tool can be used to install it on the device. Connect the device to the computer with a USB cable that supports data. Some don't work for data transfer, so if the device doesn't show up, perhaps a different cable will work better.

To install a signed APK on a device:

    $ adb -d install application.apk

To reinstall an application on a device

    $ adb -d install -r application.apk

# Reference
* haseman and Paul Verest (2014, September 30). *How to install/replace on Android without using Eclipse*. Retrieved from https://stackoverflow.com/questions/2525074/how-to-install-replace-on-android-without-using-eclipse.