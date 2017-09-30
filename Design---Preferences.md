# Overview

The preferences for the Encouragement app use the standard Android facility for preferences. Only two preference settings are required: (1) enabling/disabling the encouragements and (2) setting the interval between encouragements.

# Approach

The following standard preference structures represent the Encouragement app's preferences:

* Enabling/disabling the encouragements uses a SwitchPreference, which is a straightforward way to turn flags on and off.
* The interval between encouragements uses an EditTextPreference. While straightforward, the user experience of popping up an extra dialog to enter a single number seems excessive. Also, by default, this preference type accepts any characters. The "android:digits" attribute can restrict the valid characters.

# Reference
* [How can I restrict my EditText input...](https://stackoverflow.com/questions/21828323/how-can-restrict-my-edittext-input-to-some-special-character-like-backslash-t)
