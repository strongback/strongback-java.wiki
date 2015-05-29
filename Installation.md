_**We have not yet released a distribution, and are working hard to make it available. Until then, this page describes what we hope to provide.**_

Strongback is distributed as a single ZIP file that should be extracted to the local directory. We recommend extracting Strongback into your home directory, right next to the the "wpilib" directory created by the WPILib Eclipse plugins. Each developer will need to do this and to all use the same version of Strongback, but it keeps the Strongback files out of your robot codebase.

The following is the layout of the installation directory for Strongback:

    strongback
       /java
           /ant
               build.properties
               build.xml
           /javadoc
               ...
           /lib
               strongback.jar
               strongback-sources.jar
           /lib-proc
               strongback-postprocess.jar
               strongback-postprocess-sources.jar
           /lib-tests
               strongback-testing.jar
               strongback-testing-sources.jar
               junit.jar
               junit-sources.jar
               metrics-core.jar
               metrics-core-sources.jar
           README.md
           CONTRIBUTORS.txt
           COPYRIGHT.txt
           LICENSE.txt

The next step is to update your Eclipse installation with variables that point to the Strongback directories. In Eclipse:

1. Open preferences via **Eclipse > Preferences** on OS X or **Window > Preferences** on Linux and Microsoft Windows)
1. Filter for or navigate to the **Java > Build Path > Classpath Variables** page
1. Click the **New...** button
1. In the **Name** field, type `strongback`, then click the **Folder** button and navigate to the `strongback/lib` directory on your file system. Click **OK** to dismiss the **New Variable Entry** dialog box.
1. Click the **New...** button again
1. In the **Name** field, type `strongback-testing`, then click the **Folder** button and navigate to the `strongback/lib-testing` directory on your file system.  Click **OK** to dismiss the **New Variable Entry** dialog box.
1. Click **OK** to save and dismiss the **Preferences** dialog box.

### Configure Robot Project

To use Strongback in your robot codebase, first create an Eclipse project for your robot using one of the WPILib Eclpse plugin's **New Project** wizards. Then edit the `build.xml` file in that project and add the following line just *before* the `</project>` line at the end of the file:

    <property file="${user.home}/strongback/ant/build.properties"/>

This updates the Ant build file with tasks that include Strongback and enable running unit tests.

Then update the project's build properties so that the Eclipse compiler can find Strongback libraries:

1. Select the project in the **Package Explorer** tab and choose **Project > Properties** from the Eclipse menu bar (or **Properties** from the pop-up menu).
1. Filter for or navigate to the **Java Build Path**, and select the **Libraries** tab
1. Click the **Add Variable...** button
1. In the **New Classpath Variable Entry** dialog click the `strongback` variable. Click **OK** to dismiss the **New Classpath Variable Entry** dialog box.
1. Click the **Order and Export** tab, and check the `wpilib`, `networktables`, and `strongback` list items.
1. Click **OK** to save and dismiss the project properties dialog box.

You now can use any of the Strongback classes in your code. The next step is to add unit tests, and the easiest way to do that is by adding a separate Eclipse project.

### Create Robot Test Project

The WPILib plugins for Eclipse set up the robot projects in a way that makes it very difficult to add tests. Instead, we recommend putting your tests in a separate Eclipse project that lives alongside your robot project.

In Eclipse, create a new Java project:

1. Choose **File > New Java Project** from the Eclipse menu bar
1. Enter the name for the new project (we suggest adding "-tests" to the name of your robot project)
1. Click the **Next** button
1. Click the **Projects** tab, and click the **Add...** button
1. In the **Required Project Selection** dialog box, check your robot project and click **OK** to close the dialog box.
1. Click the **Libraries** tab, and click the **Add Variable...** button
1. In the **New Classpath Variable Entry** dialog click the `strongback-testing` variable, and click **OK** to dismiss the **New Classpath Variable Entry** dialog box.
1. Click **Finish** to complete the project.

You can now create new unit tests in this project, and they can use any of the Strongback testing classes. See [[Testing Robot Code]] for more information.