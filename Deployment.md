# Overview

Deploying the Encouragement app to a physical device allows it to be used by a child. Using a finger to press the big blue "Did it!" button is so much easier than using a mouse to virtually press the same button in the app running on a virtual device. It's much more satisfying, too.

# Approach

The following standard preference structures represent the Encouragement app's preferences:

* Enabling/disabling the encouragements uses a SwitchPreference, which is a straightforward way to turn flags on and off.
* The interval between encouragements uses an EditTextPreference. While straightforward, the user experience of popping up an extra dialog to enter a single number seems excessive. Also, by default, this preference type accepts any characters. The "android:digits" attribute can restrict the valid characters.

# Reference
* [How can I restrict my EditText input...](https://stackoverflow.com/questions/21828323/how-can-restrict-my-edittext-input-to-some-special-character-like-backslash-t)
