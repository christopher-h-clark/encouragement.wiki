# Overview

The Encouragement app is very simple and has a very simple design. Where possible, it uses standard methods of accomplishing actions, such as preferences.

# Logging

The Encouragement app uses logging to facilitate debugging and development. Log statements are assigned severity according to the following criteria.

* Verbose: Statements that identify execution progress, such as "Made it here!" or "Entering onCreate..."
* Debug: Statements useful for troubleshooting problems
* Info: General information statements
* Warn: Statements that indicate possible problems or inconsistent states, but are easily recoverable.
* Error: Statements that indicate major problems that may not be recoverable.

# Preferences

The preferences for the Encouragement app use the standard Android facility for preferences. Only two preference settings are required: (1) enabling/disabling the encouragements and (2) setting the interval between encouragements.

## Approach

The following standard preference structures represent the Encouragement app's preferences:

* Enabling/disabling the encouragements uses a `SwitchPreference`, which is a straightforward way to turn flags on and off.
* The interval between encouragements uses an `EditTextPreference`. By default, this preference type accepts any characters. The "android:digits" attribute restricts the valid characters.

### Material Design

According to the [Android Material Design Guidelines](https://material.io/guidelines/), the summary for a preference that uses a second screen for data entry (like the `EditTextPreference`) should show the current setting in its summary text. There are two aspects to accomplishing this:

* When first displaying the preferences, the summary must be initialized to the current value. In the `onCreate()` event handler for the `PreferenceFragment` that handles encouragement preferences, it gets the preference and sets its summary to the current value. For example:

      EditTextPreference intervalPref =
              (EditTextPreference)findPreference("pref_encouragement_interval");
      String summary = String.format("%d seconds", intervalPref.getText());
      intervalPref.setSummary(summary);

* When the user updates the preference setting, the summary must be updated to the new value. Doing so requires the `PreferenceFragment` to implement the `OnSharedPreferenceChangeListener` interface. In the `onSharedPreferenceChanged()` event handler, it updates the summary.

      EditTextPreference intervalPref = (EditTextPreference)findPreference(key);
      String summary = String.format("%d seconds", intervalPref.getText());
      intervalPref.setSummary(summary);

### Responding to Preference Changes

The Encouragement app needs to respond immediately to preference changes: starting / stopping the encouragement messages or changing the interval at which they are played. No code is required to do this, as returning to the main activity from the settings activity restarts the app.

# Playing Audio

The Encouragement app plays audio in two situations:
* Plays an affirmation message when the user presses the "Did it!" button
* Plays encouragement messages at regular intervals. 

## Approach

The Android class to play audio is `MediaPlayer`. Pre-recorded audio clips are stored as resources under `.../res/raw`. Each clip can be loaded into a `MediaPlayer` instance through `R.raw.<base filename>`. The audio files are loaded at startup, which works well for a small number of audio files and allows them to play nearly instantly. As the number of files grows, trying to retain them all in active memory will become impractical. The trade-off between memory consumption and responsiveness will have to be addressed in the future. Currently, the data size is extremely small, so loading the files into memory at application startup is not problematic.

See [Play sound on button click android](https://stackoverflow.com/questions/18459122/play-sound-on-button-click-android) for more information.

# Periodic Encouragements

The encouragements generally play back at regular intervals. When the user presses the "Did it!" button, the interval resets. Therefore, a user who consistently finishes tasks and presses the "Did it!" button before the encouragement interval elapses may seldom hear the encouragement sounds. The following requirements describe how periodic encouragements behave:

* Without user interaction, periodic encouragements play at a configurable fixed interval.
* When the user presses the "Did it!" button, period encouragements reset.
* The user can pause and start periodic encouragements.

## Approach

The [ScheduledExecutorService][] seems to be the best way to handle the encouragement timer in this app. An introduction to using it appears on [Stack Overflow](https://stackoverflow.com/questions/14376470/scheduling-recurring-task-in-android). To turn off the periodic task, invoke the `cancel()` method on the `ScheduledFuture` returned from the `scheduleAtFixedRate()` method. It's shown in the example in the [ScheduledExecutorService](https://developer.android.com/reference/java/util/concurrent/ScheduledExecutorService.html) documentation, but not specifically mentioned otherwise.

If encouragements are enabled, then the `scheduleAtFixedRate()` method on the [ScheduledExecutorService](https://developer.android.com/reference/java/util/concurrent/ScheduledExecutorService.html) is invoked and the returned [ScheduledFuture](https://developer.android.com/reference/java/util/concurrent/ScheduledFuture.html) retained. When the encouragements need to be stopped, the `cancel()` method is invoked on the returned [ScheduledFuture](https://developer.android.com/reference/java/util/concurrent/ScheduledFuture.html) object.

## Unfeasible Approaches

Other approaches for implementing periodic encouragements that were attempted, but did not work well for this application include:
* Using handlers as described in [Timer(Task) = BAD! Do It The Android Way: Use a Handler](http://www.mopri.de/2010/timertask-bad-do-it-the-android-way-use-a-handler/)
* Using Android services as described in [Best Practices for Background Jobs](https://developer.android.com/training/best-background.html)

# Menu Bar

The Encouragement app has just one action: the Settings menu item appears on the Encouragement app's Action Bar. Because there's just one item, it appears all the time and there's no need to implement splitting or overflow. [Better User Interfaces with the Android Action Bar][SitePointActionBar] has an excellent description of how to implement an action bar.

# Reference
* Echessa, Joyce (2014, April 2). *Better User Interfaces with the Android Action Bar*. Retrieved from [https://www.sitepoint.com/better-user-interfaces-android-action-bar/][SitePointActionBar].
* Zalavadia, Biraj (2014, February 17). *How can I restrict my EditText input to some special character like backslash(/),tild(~) etc by soft keyboard in android programmatically*. Retrieved from [https://stackoverflow.com/questions/21828323/how-can-restrict-my-edittext-input-to-some-special-character-like-backslash-t][StackOverflowRestrictEditText].
* Keale (2013, August 27). *Play sound on button click android*. Retrieved from [https://stackoverflow.com/questions/18459122/play-sound-on-button-click-android][StackOverflowPlaySound].
* Android.com. *ScheduledExecutorService*. Retrieved from [https://developer.android.com/reference/java/util/concurrent/ScheduledExecutorService.html][ScheduledExecutorService].
* Maid786 and David (2016, February 8). *Scheduling recurring task in Android*. Retrieved from [https://stackoverflow.com/questions/14376470/scheduling-recurring-task-in-android][StackOverflowRecurringTask].
* Android.com. *ScheduledFuture*. Retrieved from [https://developer.android.com/reference/java/util/concurrent/ScheduledFuture.html][ScheduledFuture].

[SitePointActionBar]: https://www.sitepoint.com/better-user-interfaces-android-action-bar/ (Better User Interfaces with the Android Action Bar)
[StackOverflowRestrictEditText]: https://stackoverflow.com/questions/21828323/how-can-restrict-my-edittext-input-to-some-special-character-like-backslash-t (How can I restrict my EditText input...)
[StackOverflowPlaySound]: https://stackoverflow.com/questions/18459122/play-sound-on-button-click-android (Play sound on button click android)
[StackOverflowPeriodicTask]: https://stackoverflow.com/questions/27872016/scheduledthreadpoolexecutor-for-a-periodic-task-using-retrofit-just-firing-onc (ScheduledThreadPoolExecutor for a periodic task using retrofit just firing once)
[StackOverflowRecurringTask]: https://stackoverflow.com/questions/14376470/scheduling-recurring-task-in-android (Scheduling recurring task in Android)
[ScheduledExecutorService]: https://developer.android.com/reference/java/util/concurrent/ScheduledExecutorService.html
[ScheduledFuture]: https://developer.android.com/reference/java/util/concurrent/ScheduledFuture.html (ScheduledFuture)