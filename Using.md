
To use Android Library Android Library User did three things.

## Used Java Library
Performed steps described in [Using](https://github.com/PhenoLibs/JavaLibraryBuilder/wiki/Using) Java Library Wiki page.

## Project `build.gradle` File
Found the `allprojects` object.  Inside of it found the `repositories` object.  Added
```javascript
maven { url "https://dl.bintray.com/pheno-apps/pheno-apps-android-library" }
```
to `repositories`.

## Module `build.gradle` File
Found the `dependencies` object.  Added
```javascript
implementation "org.phenoapps:androidlibrary:1.0.0"
```
to `dependencies`.
