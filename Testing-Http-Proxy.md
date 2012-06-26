In this section you should find some informations about the test process of Http Proxy application.
About this, it's important to know that in order to run some tests on Http Proxy, it's necessary to run the application with Jetty executing the follow command:

    you@prompt:~$ cd http-proxy/
    you@prompt:~/http-proxy$ mvn jetty:run

or alternatively start it from the IDE with the file `Start.java`.

After this, you must open the IDE and run the test case you want, right clicking in the desired test case and doing "Run As->JUnit Test".