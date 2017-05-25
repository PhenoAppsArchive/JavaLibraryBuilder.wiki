
Keep reading this page for an overview.  Jump to [Developing](Developing) to find out what you must do to further develop Java Library Builder and the Java Library.  Go to [Using](Using) to see how to use the Java Library from another Android project.

Java Library Builder is a minimal Android Phone and Tablet app.  It is the scaffolding used to build and test a [Java Library](https://developer.android.com/studio/projects/android-library.html) called Java Library.  The app also contains the library itself.  The builder part consists of one class, [`MainActivity`](https://github.com/PhenoLibs/JavaLibraryBuilder/blob/master/app/src/main/java/org/wheatgenetics/javalibrarybuilder/MainActivity.java), inside the package `org.wheatgenetics.javalibrarybuilder` inside the [module](https://developer.android.com/studio/projects/index.html#ApplicationModules) named `app`.

Java Library is the Java Library.  It consists of two classes: [`Utils`](https://github.com/PhenoLibs/JavaLibraryBuilder/blob/master/javalib/src/main/java/org/wheatgenetics/javalib/Utils.java) and [`ChangeLog`](https://github.com/PhenoLibs/JavaLibraryBuilder/blob/master/javalib/src/main/java/org/wheatgenetics/changelog/ChangeLog.java).  `Utils` is inside the package `org.wheatgenetics.javalib` and `ChangeLog` is inside the package `org.wheatgenetics.changelog`.  Both classes are inside the module named `javalib`.

