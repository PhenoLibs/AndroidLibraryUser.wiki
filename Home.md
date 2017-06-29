
Keep reading this page for an overview.  Jump to [Developing](Developing) to find out what you must do to further develop Android Library User.  Go to [Using](Using) to see how to use the Android Library.

### Scaffolding
Android Library User is a minimal Android Phone and Tablet app.  It is the scaffolding used to test an [Android Library](https://developer.android.com/studio/projects/android-library.html) called Android Library.  It consists of one class, an Activity named [`MainActivity`](https://github.com/PhenoLibs/AndroidLibraryUser/blob/master/app/src/main/java/org/wheatgenetics/androidlibraryuser/MainActivity.java), inside the package `org.wheatgenetics.androidlibraryuser` inside the [module](https://developer.android.com/studio/projects/index.html#ApplicationModules) named `app`.

### Library
Android Library is the Android Library.  It provides six features: [`Utils`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/androidlibrary/src/main/java/org/wheatgenetics/androidlibrary/Utils.java), [`ChangeLogAlertDialog`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/androidlibrary/src/main/java/org/wheatgenetics/changelog/ChangeLogAlertDialog.java), [`BarcodeScanner`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/androidlibrary/src/main/java/org/wheatgenetics/zxing/BarcodeScanner.java), a [`SharedPreferences`](https://developer.android.com/reference/android/content/SharedPreferences.html) wrapper, [`OtherAppsAlertDialog`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/androidlibrary/src/main/java/org/wheatgenetics/about/OtherAppsAlertDialog.java), and Scale.  `Utils` is inside the package `org.wheatgenetics.androidlibrary`, `ChangeLogAlertDialog` is inside the package `org.wheatgenetics.changelog`, and `BarcodeScanner` is inside the package `org.wheatgenetics.zxing`.  The `SharedPreferences` wrapper is inside the `org.wheatgenetics.sharedpreferences` package.  `OtherAppsAlertDialog` is in `org.wheatgenetics.about` and Scale is in `org.wheatgenetics.usb`.

### 2.  `ChangeLogAlertDialog`
`ChangeLogAlertDialog` uses [`ChangeLog`](https://github.com/PhenoLibs/JavaLibraryBuilder/blob/master/javalib/src/main/java/org/wheatgenetics/changelog/ChangeLog.java).  This means Android Library User must use Java Library.  To see how, visit [Using](https://github.com/PhenoLibs/JavaLibraryBuilder/wiki/Using) in its Wiki.

### 3.  `BarcodeScanner`
`BarcodeScanner` is a thin wrapper around the impressive [Zebra Crossing project](https://github.com/zxing/zxing).

`BarcodeScanner` is an interface to the [Barcode Scanner](https://play.google.com/store/apps/details?id=com.google.zxing.client.android) app.  It uses the [Intent](https://developer.android.com/reference/android/content/Intent.html) mechanism to communicate with it.  If Barcode Scanner is not installed the user will be prompted to install it.

Because Android Library contains everything in [ZXing Library](https://github.com/PhenoLibs/ZXingLibraryBuilder) using Android Library means there is no need to use ZXing Library.  You may want to not use Android Library and instead use ZXing Library if you just want `BarcodeScanner` without the other things that Android Library provides.

Android Library consists of not only the three classes described above but also two resources that can be used in your user interface.  They are the options menu named `camera_options_menu` and the options menu item named `cameraOptionsMenuItem`.  Both of them can be accessed by using the `org.wheatgenetics.androidlibrary.R` class.

### 4.  `SharedPreferences` Wrapper
The `SharedPreferences` wrapper is actually two wrappers: [`BaseSharedPreferences`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/androidlibrary/src/main/java/org/wheatgenetics/sharedpreferences/BaseSharedPreferences.java) and [`UpdateVersionSharedPreferences`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/androidlibrary/src/main/java/org/wheatgenetics/sharedpreferences/UpdateVersionSharedPreferences.java).  (You should use one or the other but not both.)  Although `BaseSharedPreferences` is abstract it has no abstract methods that *must* be overridden&mdash;it is abstract simply because by itself it does nothing useful.  `UpdateVersionSharedPreferences` descends from `BaseSharedPreferences` and adds the `updateVersion` `int` shared preference.

### 5.  `OtherAppsAlertDialog`
[`OtherAppsAlertDialog`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/androidlibrary/src/main/java/org/wheatgenetics/about/OtherAppsAlertDialog.java) displays [phenoApps](http://wheatgenetics.org/apps).  Use it by passing it an instance of [`OtherApps`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/androidlibrary/src/main/java/org/wheatgenetics/about/OtherApps.java).  When you instantiate `OtherApps` you normally tell it what app you are so that `OtherApps` can suppress it (prevent it from being displayed), hence the name: show the *other* apps.  It is possible, however, to display all the apps by using the `NONE` `Index`.

### 6.  Scale
[`Scale`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/androidlibrary/src/main/java/org/wheatgenetics/usb/Scale.java) works with [ELANE USB Plus 5kg](http://www.elane.net/index.php?go=usb_plus5kg&category=usb_scales) scales.  Use `formattedRead()` to read data and have it in a formatted form (weight in grams).

[`DeviceReader`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/androidlibrary/src/main/java/org/wheatgenetics/usb/DeviceReader.java) works in the background to continuously read the scale.  In order to use it a programmer must initialize it by giving it a `formattedRead()` callback method that calls `Scale`&rsquo;s `formattedRead()` method.  To make it start reading call `execute()`.  To make it stop reading call `cancel()`.

`Scale` and `DeviceReader` are two ways to work with a scale.  You should use one or the other but not both.

The Scale code uses [`Utils`](https://github.com/PhenoLibs/JavaLibraryBuilder/blob/master/javalib/src/main/java/org/wheatgenetics/javalib/Utils.java).  This means Android Library User must use Java Library.  To see how, visit [Using](https://github.com/PhenoLibs/JavaLibraryBuilder/wiki/Using) in its Wiki.

The app that imports Android Library and wants to work with a scale must make two resource changes: `device_filter.xml` and `AndroidManifest.xml`.

First: If the `xml/` directory doesn&rsquo;t already exist inside `app/src/main/res/` then you must create it.  Then, create `device_filter.xml` inside of the directory with the following contents:

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <usb-device vendor-id="31612"/>
</resources>
```

Second: Add the following elements to `app/src/main/AndroidManafest.xml`:

```xml
<manifest . . .>
    <uses-feature android:name="android.hardware.usb.host"/>
    .
    .
    .
    <application . . .>
        <activity android:name=".MainActivity">
            <intent-filter>
                <action android:name="android.hardware.usb.action.USB_DEVICE_ATTACHED"/>
            </intent-filter>

            <meta-data
                android:name="android.hardware.usb.action.USB_DEVICE_ATTACHED"
                android:resource="@xml/device_filter"/>
            .
            .
            .
        </activity>
    </application>
</manifest>
```
