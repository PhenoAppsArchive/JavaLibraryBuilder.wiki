
To use Java Library you must do three things.

## Get `.jar` File
Get `javalib.jar` so that it is stored on your local filesystem.  If you clone the project and then build it, `javalib.jar` will be in `javalib/build/libs/`.

## Import
1. Select &ldquo;File&rdquo; | &ldquo;New&rdquo; | &ldquo;New Module...&rdquo;.
2. &ldquo;New Module&rdquo;: Select &ldquo;Import .JAR/.AAR Package&rdquo;.
3. &ldquo;File name:&rdquo; Browse to the file you got in the previous step.
4. &ldquo;Subproject name:&rdquo; I suggest you leave `javalib` filled in.

## Add Dependency
1. Select &ldquo;File&rdquo; | &ldquo;Project Structure...&rdquo; | &ldquo;app&rdquo; | &ldquo;Depencencies&rdquo;.
2. Select &ldquo;+&rdquo; | &ldquo;3 Module Dependency&rdquo;.
3. Select the subproject name you designated in step four, above (e.g., &ldquo;:javalib&rdquo;).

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
