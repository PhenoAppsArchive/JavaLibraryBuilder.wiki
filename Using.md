
To use Java Library you must do two or three things.

## Project `build.gradle` File
Find the `allprojects` object.  Inside of it find the `repositories` object.  Add
```javascript
maven { url "https://dl.bintray.com/pheno-apps/pheno-apps-java-client-library" }
```
to `repositories`.

## Module `build.gradle` File
Find the `dependencies` object.  Add
```javascript
implementation "org.phenoapps:javalib:1.0.2"
```
to `dependencies`.

## Edit `AndroidManifest.xml`
Certain uses of `PermissionDir` and uses of `Utils.get()` and `Utils.threadedGet()` require the adding of the following elements to `app/src/main/AndroidManifest.xml`:

```xml
<manifest . . .>
    .
    .
    .
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.INTERNET"               />
    .
    .
    .
</manifest>
```
