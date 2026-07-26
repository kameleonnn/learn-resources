# Java

[SDKman!](https://sdkman.io/) - the best way to manage JDKs and SDKs on Linux IMHO

## JavaFX
In order to be able to use JFX in your project, it must use a JDK that includes it. I personally use the Azul Systems ones with _fx_ at the end of version number with Maven, but other configs are very much feasible.
[OpenJFX API docs (JFX26)](https://openjfx.io/javadoc/26/) - up to date documentation for JFX
[OpenJFX Getting started with JavaFX](https://openjfx.io/openjfx-docs/)
[dev.java JFX fundamentals page](https://dev.java/learn/javafx/core/) - very comprehensive guide to JFX
[Scene Builder](https://gluonhq.com/tools/) - drag&drop JFX GUI building with FXML. **Warning!** _The .deb version has a depency that cannot be satisfied on Debian 12 (possibly 13 as well). Luckily, it is one that is completely unnecessary for the program. You can easily repackage it so that it is no longer a problem._
[fx:include](https://ennerf.medium.com/lessons-learned-using-javafx-and-fxml-f425f962fb4e) - genuinely life changing information for me, made my code 2x more understandable
