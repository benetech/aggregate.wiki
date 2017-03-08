Every effort has been made to strip Eclipse-dependencies from this fork of ODK Aggregate, so that it can be more easily included in command-line based continuous integration workflows.

However, you will naturally want to use some sort of IDE when developing ODK Aggregate, so here is how to get started with Eclipse.

* Start with a clean Eclipse workspace.
* [Download Google Web Toolkit SDK](http://www.gwtproject.org/download.html) (Currently 2.7.0) and store in a directory of your choice.
* [Install the Google Plugin for Eclipse](https://developers.google.com/eclipse/docs/download) 
* Go to Window -> Preferences -> Google -> Web Toolkit and add the location to the GWT SDK you just downloaded.
* Go to File -> Import -> Maven -> Existing Maven Projects and select the aggregate source code folder.  Import this and all of its subprojects.

At this point you can right click on projects and select Run As -> maven install to run Maven commands.

The Maven directory structure does not mesh exactly with the directory structure used in GWT documentation.  Here's how to set up a "Run As" configuration to run ODK Aggregate in DevMode.  Some of these instructions come from "[Google-Eclipse Plugin: Adding entry points to project](http://stackoverflow.com/questions/13211207/google-eclipse-plugin-adding-entry-points-to-project)."

1. Open Run -> Run Configurations
1. Create a new "Java Application" Run Configuration
1. Enter the following information:
    1. Tab "Main"
        1. Project: `aggregate-src`
        1. Main class: `com.google.gwt.dev.DevMode`
    1. Tab "Arguments"
        1. Program arguments: `-war ../war-base org.opendatakit.aggregate.AggregateUI`
    1. Tab "Classpath"
        1. Under "Bootstrap Entries" should be your JRE System Library (currently targeting Java 8)
        1. Under "User Entries"
           1. You can remove the "aggregate-src" folder
           1. (using Advanced add folder button) aggregate-src/src/main/java.  Move this to the top.
           1. (using Advanced add folder button) aggregate-src/target/classes  Move this second from the top.
           1. Maven Dependencies (should already be there)
           1. Select "Add External Jars"
               1. Browse to your Google Web Toolkit SDK folder and select all of the files that start with gwt or validation and end in .jar.  We could probably cut this list down a bit but it doesn't seem to hurt to add them all.
    1. Tab "Environment" 
           1. To use a database other than the database defined in your settings jar files, add environment variables here to define your database connection.  Here are example values for a database called odk_dev (with the same username and password.)
               1. Name: JDBC_URL Value: `jdbc:postgresql://localhost/odk_dev?autoDeserialize=true`
               1. Name: JDBC_USERNAME Value: `odk_dev`
               1. Name: JDBC_PASSWORD Value: `odk_dev`
               1. Name: JDBC_SCHEMA Value: `odk_dev`

Once you've completed the configuration, apply and run your changes.  It should launch a web server at http://127.0.0.1:8888 and open a GUI app called "GWT Development Mode".  When you go to the web page at http://127.0.0.1:8888, it should start with a message saying "Compiling aggregateui" and then go to the ODK Aggregate page as normal.
