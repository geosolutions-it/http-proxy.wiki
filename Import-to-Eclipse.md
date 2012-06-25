If you want to generate the Eclipse project from the POM file it's necessary to open the prompt, go to the folder containing the POM.xml file and execute the follow command:

`mvn eclipse:eclipse`

With this command Maven creates all the Eclipse project's files and after that you are able to import the project into Eclipse. In order to do this you must open the IDE, go to the menu bar and click `File->Import->Existing Projects into Workspace` and select the folder containing the project. After this you can see the project's folder into the Package Explore of Eclipse.
