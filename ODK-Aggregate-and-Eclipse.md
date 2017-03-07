Every effort has been made to strip Eclipse-dependencies from this fork of ODK Aggregate, so that it can be more easily included in command-line based continuous integration workflows.

However, you will naturally want to use some sort of IDE when developing ODK Aggregate, so here is how to get started with Eclipse.

* Start with a clean Eclipse workspace.
* [Download Google Web Toolkit SDK](http://www.gwtproject.org/download.html) (Currently 2.7.0) and store in a directory of your choice.
* [Install the Google Plugin for Eclipse](https://developers.google.com/eclipse/docs/download) 
* Go to Window -> Preferences -> Google -> Web Toolkit and add the location to the GWT SDK you just downloaded.
* Go to File -> Import -> Maven -> Existing Maven Projects and select the aggregate source code folder.  Import this and all of its subprojects.


... this document still in progress... 