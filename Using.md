
To use Android Library Android Library User did four things.

## Used Java Library
Performed steps described in [Using](https://github.com/PhenoLibs/JavaLibraryBuilder/wiki/Using) Java Library Wiki page.

## Got `.aar` File
Got `androidlibrary-release.aar` so that it was stored on the local filesystem: cloned the project and then built it.  `androidlibrary-release.aar` was in `androidlibrary/build/outputs/aar/`.

## Imported
1. Selected &ldquo;File&rdquo; | &ldquo;New&rdquo; | &ldquo;New Module...&rdquo;.
2. &ldquo;New Module&rdquo;: Selected &ldquo;Import .JAR/.AAR Package&rdquo;.
3. &ldquo;File name:&rdquo; Browsed to the file gotten in the previous step.
4. &ldquo;Subproject name:&rdquo; Left `androidlibrary-release` filled in.

## Added Dependency
1. Selected &ldquo;File&rdquo; | &ldquo;Project Structure...&rdquo; | &ldquo;app&rdquo; | &ldquo;Depencencies&rdquo;.
2. Selected &ldquo;+&rdquo; | &ldquo;3 Module Dependency&rdquo;.
3. Selected the subproject name designated in step four, above (i.e., &ldquo;:androidlibrary-release&rdquo;).
