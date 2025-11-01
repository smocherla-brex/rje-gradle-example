# Android Project with rules_jvm_external's Gradle resolver

This is a simple project created from Android Studio with one of the pre-defined templates and used to illustrate the Gradle resolver with
rules_jvm_external being helpful in adapting it to a Bazel project. The templated project comes with Gradle, so changes are done to add a MODULE.bazel file and the necessary build files.

The main changes worth noting are the maven dependency resolution in MODULE.bazel

```
maven.install(
    name = "my_maven",
    # Pulled from gradle/libs.versions.toml
    artifacts = [
        "androidx.core:core:1.10.1",
        "androidx.core:core-ktx:1.10.1",
        "androidx.appcompat:appcompat:1.6.1",
        "androidx.constraintlayout:constraintlayout:2.1.4",
        "androidx.navigation:navigation-fragment-ktx:2.6.0",
        "androidx.navigation:navigation-ui-ktx:2.6.0",
        "androidx.fragment:fragment-ktx:1.6.1",
        "com.google.android.material:material:1.10.0",
        "junit:junit:4.13.2",
        "androidx.test.espresso:espresso-core:3.5.1",
    ],
    lock_file = "//:maven_install.json",
    repositories = [
        "https://maven.google.com/",
        "https://repo1.maven.org/maven2/",
    ],
    resolver = "gradle",
)
```

which uses the Gradle resolver here. If you remove the `resolver` attribute or set it to `maven` and then run

`REPIN=1 bazel run @my_maven//:pin`, it will fail transitive dependency resolution as AndroidX dependencies and their POM files do not work very well
with the existing resolvers.

With `resolver` set to gradle however, the lockfile pinning works well with `REPIN=1 bazel run @my_maven//:pin` and additionally the main app also builds correctly

with `bazel build //app/src/main:app` working with those dependencies pulled in.