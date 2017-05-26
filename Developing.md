
Android Library User is made with [Android Studio](https://developer.android.com/studio/index.html).  In order for you to make Android Library User using Android Studio there are two things to do: one thing can be done before cloning Android Library User while one must be done after cloning.

## Before Cloning: Install SDK Components
If Android Studio doesn't already have the required SDK components then they must be installed.  The required SDK components are

- SDK Platforms
    - Android 5.1 (Lollipop)
        - Android SDK Platform 22
        - (a system image if you're going to use an AVD)
- SDK Tools
    - Android SDK Build-Tools
        - 22.0.1

## After Cloning: `sdk.dir`
If Android Studio doesn't do it for you then create a text file called `local.properties` and put it in the Android Library User Android project's root directory.  Inside `local.properties` add a line similar to this one:

> sdk.dir = /Users/peterrosario/Library/Android/sdk/

This line works for me because my username is `peterrosario` and I am using macOS.  You will likely need a different line since your username is probably not the same as mine and you may not be using macOS.

There is an entry for this file in Android Library User's `.gitignore` file.
