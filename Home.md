
Keep reading this page for an overview.  Jump to [Developing](Developing) to find out what you must do to further develop Android Library User.  Go to [Using](Using) to see how to use the Android Library.

### Scaffolding
Android Library User is a minimal Android Phone and Tablet app.  It is the scaffolding used to test an [Android library](https://developer.android.com/studio/projects/android-library.html) called Android Library.  It consists of classes in three packages.  Two classes, [`MainActivity`](https://github.com/PhenoLibs/AndroidLibraryUser/blob/master/app/src/main/java/org/wheatgenetics/androidlibraryuser/MainActivity.java) and [`WebViewActivity`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/app/src/main/java/org/wheatgenetics/androidlibrarybuilder/WebViewActivity.java), are inside the first package, `org.wheatgenetics.androidlibraryuser`, inside the [module](https://developer.android.com/studio/projects/index.html#ApplicationModules) named `app`.  The other packages, `org.wheatgenetics.usb` and `org.wheatgenetics.androidlibraryuser.mstrdtl`, are also inside `app`.

### 1.  Overview and Utility Classes
Android Library is the Android library.  It provides seven features: utility classes, [`PermissionDir`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/androidlibrary/src/main/java/org/wheatgenetics/androidlibrary/PermissionDir.java) and [`RequestDir`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/androidlibrary/src/main/java/org/wheatgenetics/androidlibrary/RequestDir.java), [`ChangeLogAlertDialog`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/androidlibrary/src/main/java/org/wheatgenetics/changelog/ChangeLogAlertDialog.java), [`BarcodeScanner`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/androidlibrary/src/main/java/org/wheatgenetics/zxing/BarcodeScanner.java), a [`SharedPreferences`](https://developer.android.com/reference/android/content/SharedPreferences.html) wrapper, [`AboutAlertDialog`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/androidlibrary/src/main/java/org/wheatgenetics/about/AboutAlertDialog.java), `Scale`, and master-detail items.  Utility classes and `Dir`s are inside the package `org.wheatgenetics.androidlibrary`, `ChangeLogAlertDialog` is inside the package `org.wheatgenetics.changelog`, and `BarcodeScanner` is inside the package `org.wheatgenetics.zxing`.  The `SharedPreferences` wrapper is inside the `org.wheatgenetics.sharedpreferences` package.  `AboutAlertDialog` is in `org.wheatgenetics.about` and `Scale` is in `org.wheatgenetics.usb`.  Master-detail items are in `org.wheatgenetics.androidlibrary.mstrdtl`.

Four of the utility classes are `AlertDialog` base classes.  A [class diagram](AlertDialog.png) shows some of their members and how they are related to each other.

Four of the utility classes are `EditorActionListener` classes.  A [class diagram](EditorActionListener.png) shows some of their members and how they are related to each other.

### 2.  `PermissionDir` and `RequestDir`

##### 2.a) `PermissionDir`
`org.wheatgenetics.androidlibrary.PermissionDir` is an indirect subclass of `org.wheatgenetics.javalib.Dir`.  `org.wheatgenetics.javalib.Dir` is a superclass of `org.wheatgenetics.androidlibrary.PermissionDir`.  The superclass has a `permissionGranted()` method whose purpose is to find out if permission to write to external public storage has been granted.  Since determining if this permission has been granted or not granted can only be accomplished at the Android (not the Java) layer the superclass&rsquo;s method always returns false without actually checking.  The subclass&rsquo;s method does check and returns true if permission has been granted and false if permission has not been granted.

The subclass also overrides `createIfMissing()`.  Inside the body of the overridden method `super.createIfMissing()` is called so that the new method does the same thing as the old method: create the `PermissionDir` if it isn&rsquo;t already created.  Afterwards, the new method calls `org.wheatgenetics.androidlibrary.Utils.makeFileDiscoverable()` on `blankHiddenFile` so that the `PermissionDir` will be discoverable.

##### 2.b) `RequestDir`
`RequestDir` is an indirect subclass of `org.wheatgenetics.javalib.Dir`.  The superclass has a `requestPermission()` method whose purpose is to request from the user permission to write to external public storage.  Since requesting this permission can only be accomplished at the Android (not the Java) layer the superclass&rsquo;s method always returns false to indicate that permission was not requested.  The subclass&rsquo;s method does request permission and returns true to indicate that it did so.

When each `RequestDir` instance is created it is initialized with an `activity` and a `requestCode`.  Inside `requestPermission()` this `activity` and `requestCode` are passed when `android.support.v4.app.ActivityCompat.requestPermissions()` is called.  If `activity` overrides `onRequestPermissionsResult(int, String[], int[])` it can receive back this `requestCode`.  This would be useful if `activity` creates multiple `RequestDir`s with different `requestCode`s.  `activity` could then request permission from multiple places knowing that after permission has been granted requesting it again has no effect.  `activity` is therefore freed from having to remember if it has already requested permission and can then always request permission whether it needs it or not.

### 3.  `ChangeLogAlertDialog`
`ChangeLogAlertDialog` uses [`ChangeLog`](https://github.com/PhenoLibs/JavaLibraryBuilder/blob/master/javalib/src/main/java/org/wheatgenetics/changelog/ChangeLog.java).  This means Android Library User must use Java Library.  To see how, visit [Using](https://github.com/PhenoLibs/JavaLibraryBuilder/wiki/Using) in its Wiki.

### 4.  `BarcodeScanner`
`BarcodeScanner` is a thin wrapper around the impressive [Zebra Crossing project](https://github.com/zxing/zxing).

`BarcodeScanner` is an interface to the [Barcode Scanner](https://play.google.com/store/apps/details?id=com.google.zxing.client.android) app.  It uses the [Intent](https://developer.android.com/reference/android/content/Intent.html) mechanism to communicate with it.  If Barcode Scanner is not installed the user will be prompted to install it.

Because Android Library contains everything in [ZXing Library](https://github.com/PhenoLibs/ZXingLibraryBuilder) using Android Library means there is no need to use ZXing Library.  You may want to not use Android Library and instead use ZXing Library if you just want `BarcodeScanner` without the other things that Android Library provides.

Android Library consists of not only the three classes described above but also two resources that can be used in your user interface.  They are the options menu named `camera_options_menu` and the options menu item named `cameraOptionsMenuItem`.  Both of them can be accessed by using the `org.wheatgenetics.androidlibrary.R` class.  This is what `MainActivity` does.

### 5.  `SharedPreferences` Wrapper
The `SharedPreferences` wrapper is actually two wrappers: [`BaseSharedPreferences`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/androidlibrary/src/main/java/org/wheatgenetics/sharedpreferences/BaseSharedPreferences.java) and [`UpdateVersionSharedPreferences`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/androidlibrary/src/main/java/org/wheatgenetics/sharedpreferences/UpdateVersionSharedPreferences.java).  (You should use one or the other but not both.)  Although `BaseSharedPreferences` is abstract it has no abstract methods that *must* be overridden&mdash;it is abstract simply because by itself it does nothing useful.  `UpdateVersionSharedPreferences` descends from `BaseSharedPreferences` and adds the `updateVersion` `int` shared preference.

### 6.  `AboutAlertDialog`
[`AboutAlertDialog`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/androidlibrary/src/main/java/org/wheatgenetics/about/AboutAlertDialog.java) <span style="white-space:nowrap">a) displays</span> messages and provides access to <span style="white-space:nowrap">b) `ChangeLogAlertDialog`</span> and <span style="white-space:nowrap">c) `OtherAppsAlertDialog`.</span>

##### 6.a) Display Messages
If you populate the constructor&rsquo;s `msgs[]` parameter your messages will be displayed by `AboutAlertDialog`.  Caveat: Only the first three messages will be displayed.  Also, `AboutAlertDialog` will not break if `msgs == null` or `msgs.length == 0`.  In those cases `AboutAlertDialog` will be shown but without messages.

##### 6.b) Provide Access to `ChangeLogAlertDialog`
The constructor&rsquo;s `versionName` parameter forms part of the text of the link that, when tapped, shows a `ChangeLogAlertDialog`.  Before you get too impressed with `AboutAlertDialog` let me confess that you are the one who actually shows the `ChangeLogAlertDialog` via the constructor&rsquo;s `versionOnClickListener`.  The reason for this apparent laziness is given below.

##### 6.c) Provide Access to `OtherAppsAlertDialog`
`AboutAlertDialog` has a link that, when tapped, shows an `OtherAppsAlertDialog`.  `AboutAlertDialog` passes the value you pass in its constructor&rsquo;s `suppressIndex` parameter to `OtherAppsAlertDialog`.

[`OtherAppsAlertDialog`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/androidlibrary/src/main/java/org/wheatgenetics/about/OtherAppsAlertDialog.java) displays [phenoApps](http://wheatgenetics.org/apps).  When `AboutAlertDialog` instantiates `OtherAppsAlertDialog` `AboutAlertDialog` tells `OtherAppsAlertDialog` what app it is in so that it can suppress it (prevent it from being displayed), hence the name: show the *other* apps.  It is possible, however, to display all the apps by using the `NONE` `Index`.

`OtherAppsAlertDialog` can be used directly: it is not necessary to use `AboutAlertDialog` in order to display other phenoApps.  If you want to use `OtherAppsAlertDialog` directly, you may find the [dependency diagram](AboutAlertDialog.png) useful.

##### 6.d) Apparent Laziness
`AboutAlertDialog` works hard to provide access to `OtherAppsAlertDialog` but does very little work to provide access to `ChangeLogAlertDialog`.  This was done because the code that Android Library is written for already has code that displays `ChangeLogAlertDialog` but has *no* code that displays `OtherAppsAlertDialog`.  Rather than duplicating the existing code `AboutAlertDialog` wants you to share that code with it.

### 7.  `Scale`
[`Scale`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/androidlibrary/src/main/java/org/wheatgenetics/usb/Scale.java) works with [ELANE USB Plus 5kg](http://www.elane.net/index.php?go=usb_plus5kg&category=usb_scales) and [ELANE USB PS2000 5kg](http://www.elane.net/index.php?go=usb_ps2000_5kg&category=usb_scales) scales.  Use `formattedRead()` to read data and have it in a formatted form (weight in grams).

[`ScaleReader`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/androidlibrary/src/main/java/org/wheatgenetics/usb/ScaleReader.java) works in the background to continuously read the scale.  To make it start reading call `execute()`.  To make it stop reading call `cancel()`.

`Scale` and `ScaleReader` are two ways to work with a scale.  You should use one or the other but not both.

The Scale code uses [`Utils`](https://github.com/PhenoLibs/JavaLibraryBuilder/blob/master/javalib/src/main/java/org/wheatgenetics/javalib/Utils.java).  This means Android Library User must use Java Library.  To see how, visit [Using](https://github.com/PhenoLibs/JavaLibraryBuilder/wiki/Using) in its Wiki.

The app that imports Android Library and wants to work with a scale must make two resource changes: `device_filter.xml` and `AndroidManifest.xml`.

First, `device_filter.xml`: If the `xml/` directory doesn&rsquo;t already exist inside `app/src/main/res/` then you must create it.  Then, create `device_filter.xml` inside of the directory with the following contents:

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <usb-device vendor-id="31612" />
</resources>
```

(`31612` is ELANE&rsquo;s vendor id.)

Second, `AndroidManifest.xml`: Add the following elements to `app/src/main/AndroidManifest.xml`:

```xml
<manifest . . .>
    <uses-feature android:name="android.hardware.usb.host" android:required="false" />
    .
    .
    .
    <application . . .>
        <activity android:name=".MainActivity">
            <intent-filter>
                <action android:name="android.hardware.usb.action.USB_DEVICE_ATTACHED" />
            </intent-filter>

            <meta-data
                android:name="android.hardware.usb.action.USB_DEVICE_ATTACHED"
                android:resource="@xml/device_filter" />
            .
            .
            .
        </activity>
    </application>
</manifest>
```

### 8.  Master-Detail Items
Master-detail items are described by the three interfaces `Item`, `Items`, and `ItemsProvider`.  They work in conjunction with the [Android Library](https://github.com/PhenoLibs/AndroidLibraryBuilder).

