In this page you can find all informations about the build and the deploy processes. If you want to install the Http-Proxy application into your web server you must first open the prompt and go to the directory containing the POM.xml file. After that you must simply execute the follow command:

    you@prompt:~$ cd http-proxy/
    you@prompt:~/http-proxy$ mvn clean install

The next step is to open your Servlet Container and deploy the file with .war extension created with the previous command.

If you want to generate the Eclipse project from the POM file it's necessary to open the prompt, go to the folder containing the POM.xml file and execute the follow command:

    you@prompt:~/http-proxy$ mvn eclipse:eclipse

With this command Maven creates all the Eclipse project's files and after that you are able to import the project into Eclipse.

