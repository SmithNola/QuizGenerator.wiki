# JavaFX Project Setup

## A: Intelliji Default Setup

1. *Select Project Structure:*
   1. On Intellij's Welcome screen, click configure settings cog icon, and select `Structure for new Project` option
   2. In an already open project, click `File` and then `Project Structure`
   3. Right-click on project root folder and select `Open module settings`
2. *Project Structure> Platform settings > Global Libaries:*
   1. Press the `+` button
      1. For Java option:
         1. Download JavaFX 11 SDK [link](https://gluonhq.com/products/javafx/)
         2. Extract file contents
         3. Select all the `.jar` files in `javafx-sdk-11/lib`
      2. For Maven Option:
         1. Search `org.openjfx` and select `base, controls, fxml, graphics, media, swing, and web` jars
         2. You will need to do this one by one, and then combine them all into the same library in `Global Libraries` window
3. *Project Structure > Project:*
   1. Set the `Project SDK` and `Project Language Level` to 11
4. *Project Structure > Global Libraries:*
   1. Right click on JavaFX library created in Step#2 and select `Add to Modules`
5. *Configure module file*
   1. With `module-info`
      1. Right click default package folder then Select `New File > module-info.java`
      2. Paste this code in to the module-info file
      ```java
      module YourProjectName {
        requires javafx.fxml;
        requires javafx.controls;

        opens sample;
        }
        ```

   2. Without `module-info`
      1. Select Run > Edit Configuration
      2. In the `VM options` field, specify: `--module-path %PATH_TO_FX% --add-modules javafx.controls,javafx.fxml`, where `%PATH_TO_FX%` should be replaced by the file location of your `javafx-sdk-11/lib` folder
      3. Add `--add-exports javafx.graphics/com.sun.javafx.sg.prism=ALL-UNNAMED`
      4. Select OK
      5. See [link](https://www.jetbrains.com/help/idea/javafx.html#vm-options) for an example
6. *Run App*

## B: Maven Setup

* *TO-DO*