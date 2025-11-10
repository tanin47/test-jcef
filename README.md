This repo shows a working example of [JetBrains's jcef](https://github.com/JetBrains/jcef).

1. Download a JetBrains Runtime with jcef here: https://github.com/JetBrains/JetBrainsRuntime/releases/tag/jbr-release-21.0.9b895.147
2. Unzip it.
3. In `gradle.properties`, set `org.gradle.java.home` to the JDK home of the JetBrains Runtime.
4. Run `./gradlew run` and you should see an embedded Chrome.

This works on Mac ARM and solves the two issues on Mac:

1. https://github.com/jcefmaven/jcefsampleapp/issues/11
2. https://github.com/chromiumembedded/java-cef/issues/109
