This page provides information on developing the Magic Lantern Android Studio **actors.jar** library.

# Table of Contents

* [Dependencies](#dependencies)
* [Build Application Framework Actors Library](#build-application-framework-actors-library)
  * [Export Jars](#export-jars)
    * [Export Sources Jar](#export-sources-jar)
  * [Stage Jars](#stage-jars)
* [Unit Testing](#unit-testing)

## Dependencies

The following Magic Lantern Android Studio libraries must first be built prior to building the actors.jar library.

* Android Magic Lantern Core Math Utility Library, **mlmath.jar** (see build instructions for [mlmath.jar](https://github.com/magic-lantern-android-studio/core-math/wiki/Developer-Home-Page))
* Android Magic Lantern Core Runtime Engine Library, **mlert.jar** (see build instructions for [mlert.jar](https://github.com/magic-lantern-android-studio/core-runtime/wiki/Developer-Home-Page))
* Android Magic Lantern Application Framework Base Library, **parts.jar** (see build instructions for [parts.jar](https://github.com/magic-lantern-android-studio/parts-base/wiki/Developer-Home-Page))
* Android Magic Lantern Application Framework Media Reference Library, **mrefs.jar** (see build instructions for [mrefs.jar](https://github.com/magic-lantern-android-studio/parts-mrefs/wiki/Developer-Home-Page))
* Android Magic Lantern Application Framework Property Library, **props.jar** (see build instructions for [props.jar](https://github.com/magic-lantern-android-studio/parts-props/wiki/Developer-Home-Page))

## Build Application Framework Actors Library

To build the Magic Lantern Base library, ***actors.jar***, open the existing Android Studio project found at **"~/MagicLantern/parts-actors"**. In the Android Studio launch screen, select **"Open an Existing Project"**. In the **"Open File or Project"** dialog panel, navigate to *"~/MagicLantern/parts-actors"* directory and select **"OK"**. This will bring up the main Android Studio IDE, showing the *"parts-actors"* project in the **"Project"** window (you may need to expand this Window to see the project). By default, the project should successfully build.

> Note: You may need to install the build tools and sync the project before the build is successful. The **"Messages Gradle Sync"** window will display an Error if this is the case.

### Export Jars

Export the jar by running the **"exportJar"** Gradle task. To do this, open the **"Gradle"** window and navigate to the **"parts-actors->app->Tasks->other"** folder. There you should see an *"exportJar"* task; run the task by selecting it (double-click). The *actors.jar* library will be created in the project's *"app/release"* directory.

#### Export Sources Jar

The source files may also be exported to a jar by running the **"exportSourcesJar"** Gradle task. To do this, open the **"Gradle"** window and navigate to the **"core-math->app->Tasks->other"** folder. There you should see an *"exportSourcesJar"* task; run the task by selecting it (double-click). The *actors-sources.jar* library will be created in the project's *"app/release"* directory.

### Stage Jars

Copy the *actors.jar* library to the other Magic Lantern projects that are dependent upon it. This can be done by running the ***"~/MagicLantern/mle-tools/scripts/stagelibs.py"*** python script. Pass in the name of the project, **parts-actors**, to copy the jar library:

~~~
$ cd ~/MagicLantern
$ ~/MagicLantern/mle-tools/scripts/stagelibs.py parts-actors
~~~

The output should look like:
~~~
Staging parts-actors...
	Updating titles-imagetest
	Updating titles-modeltest
	Updating titles-hellocube
	Updating titles-cubetest
...Done
~~~
