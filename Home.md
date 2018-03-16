Search
  
VikrantDhimatePreferencesLogout
Fusion LokanathBagh
FusionHomeNewUserFindPageRecentChangesHelpContentsHelpIndexLokanathBagh
Edit (Text)InfoSubscribeAdd LinkAttachments  
Web container, web application, Spring, JSON, REST call, RabbitMQ and Spring amqp, Hibernate and Postgres and Java
My plan is to add some Java sample code here for my future reference and also whoever wants to refer it if he/she finds it useful.I wrote this Java sample program to get hands on as part of my learning fusion. I believe this will help to get bit of grip on fusion Java code and framework used in it, who is new to fusion. So let me begin like this...

Environment set up
You need a system where Java compiler and Java run time environment is configured. I have tried on Windows and Linux. Below Java command can be used to check if Java compiler and runtime environment is configured. I have tested these program on 64 bit Java version 1.7.0_51. So it is better to use same version of Java as mine.

C:\>java -version
java version "1.7.0_51"
Java(TM) SE Runtime Environment (build 1.7.0_51-b13)
Java HotSpot(TM) 64-Bit Server VM (build 24.51-b03, mixed mode)
Simple server and client program in Java
This program is very simple TCP/IP programming with Server.java as server program and Client.java as client program. You compile and run the server program first and then run client program. Steps are given to to compile and run these simple java code.

Server.java

Toggle line numbers
   1 import java.net.*;
   2 import java.io.*;
   3 public class Server
   4 {
   5    public static void main(String [] args)
   6    {
   7       int port = Integer.parseInt(args[0]);
   8       ServerSocket serverSocket;
   9  try
  10       {
  11        serverSocket = new ServerSocket(port);
  12        Socket server = serverSocket.accept();
  13        DataInputStream in = new DataInputStream(server.getInputStream());
  14        System.out.println(in.readUTF());
  15        DataOutputStream out = new DataOutputStream(server.getOutputStream());
  16        out.writeUTF("Thank you..Goodbye!");
  17        server.close();
  18                                    
  19       }catch(IOException e)
  20       {
  21          e.printStackTrace();
  22       }
  23    }
  24 }
Client.java

Toggle line numbers
   1 import java.net.*;
   2 import java.io.*;
   3 public class Client
   4 {
   5    public static void main(String [] args)
   6    {
   7       String serverName = args[0];
   8       int port = Integer.parseInt(args[1]);
   9       try
  10       {
  11          Socket client = new Socket(serverName, port);
  12          OutputStream outToServer = client.getOutputStream();
  13          DataOutputStream out = new DataOutputStream(outToServer);
  14 
  15          out.writeUTF("Hello from client");
  16          InputStream inFromServer = client.getInputStream();
  17          DataInputStream in = new DataInputStream(inFromServer);
  18          System.out.println("Server says " + in.readUTF());
  19          client.close();
  20 
  21       }catch(IOException e)
  22       {
  23          e.printStackTrace();
  24       }
  25    }
  26 }
  27 
Compile and run server program first
First compile the java program using javac command. Command javac takes file name Server.java as parameter. Run the compiled program using java command. Command java here accepts class file name Server.class as first parameter (.class is omitted here) and 9999 as TCP/IP port number. Specifying port number 9999 has no rational, it can be any permissible number.

C:\test>javac Server.java
C:\test>java Server 9999
Hello from client
C:\test>
Compile and run client program second
It is similar to the compiling and running server program as above. File name Client.java is passed as parameter to command javac. To run the client program class file Client (.class omitted) is passed as first parameter. Remaining two parameters are host name/host IP where server program is running and port number. As both server and client programs are running on the same system, second parameter I have passed is localhost. If server is running on other host namely test.hp.com, then this string can be passed as parameter or IP address(For example : 192.168.0.13) can be passed. Third parameter is port number which should be same as specified while running the server program. In this case port number is 9999. Though it is a simple program but powerful enough to exchange these simple "Hello from client"/"Thank you..Goodbye!" message between two systems which are placed anywhere and networked using TCP/IP protocol.

C:\test>javac Client.java
C:\test>java Client localhost 9999
Server says Thank you..Goodbye!
C:\test>
Output from my system
attachment:ServerClientRunWindow.jpg

This type of primitive above coding is not used in Fusion

HTTP Client program in Java to get data from web server using HTTP protocol
This java program will send request to running web server and get data. This is similar to client Java program above. But this client is bit aware about HTTP protocol. You can see how \r\n characters are appended in the message to make message as HTTP message request. This is a simple HTTP request to get an index page from web server.

HttpClient.java

Toggle line numbers
   1 import java.net.*;
   2 import java.io.*;
   3 public class HttpClient
   4 {
   5    public static void main(String [] args)
   6    {
   7       String serverName =  "www.w3schools.com"; // Default
   8       if (args[0] != "" ) { serverName = args[0]; }
   9       int port = Integer.parseInt(args[1]);
  10       try
  11       {
  12          Socket client = new Socket(serverName, port);
  13          OutputStream outToServer = client.getOutputStream();
  14          DataOutputStream out = new DataOutputStream(outToServer);
  15          out.writeBytes("GET / HTTP/1.1\r\nHost:" + serverName + "\r\n\r\n");
  16          InputStream inFromServer = client.getInputStream();
  17          DataInputStream in = new DataInputStream(inFromServer);
  18          for(;;) {
  19               String fs = String.format("%c", in.readByte());
  20               System.out.print(fs); // Press CTRL/C to terminate the socket read operation in infinite loop
  21          }
  22       }catch(IOException e)
  23       {
  24          e.printStackTrace();
  25       }
  26    }
  27 }
Compile and run HttpClient program
Invoked the command javac to compile the java client program. Java program file HttpClient.java is passed as parameter. To run the program invoke java command and pass three parameters. HttpClient is first parameter(.class omitted). Second parameter is host name (here it is www.w3schools.com) and third parameter is TCP/IP port number which is 80. www.w3schools.com still provides service on 80. Most of the web server now listen to secure port 443. Data received from server will be printed on console. Data should be HTML in text format. Program keeps waiting for data from server. CTRL/C key should be pressed to terminate the program execution.

Press CTRL/C to terminate operation in infinite loop
C:\test>javac HttpClient.java
C:\test>java HttpClient  www.w3schools.com 80
HTTP/1.1 200 OK
Cache-Control: Public,public
Content-Type: text/html
Date: Sun, 15 Nov 2015 08:41:03 GMT
Expires: Sun, 15 Nov 2015 09:41:03 GMT
Last-Modified: Sun, 15 Nov 2015 08:00:45 GMT
Server: ECS (sjc/4E8D)
Vary: Accept-Encoding
X-Cache: HIT
X-Powered-By: ASP.NET
Content-Length: 27359


<!DOCTYPE html>
<html lang="en-US">
.
.
.
</body>
</html>

We do not use HTTP protocol directly in Fusion code.

HTTP server program in Java to send response to HTTP protocol request
This java program will act as web server. Any simple HTTP request requested by any browser, it will send response in HTTP format.

HttpServer.java

Toggle line numbers
   1 import java.net.*;
   2 import java.io.*;
   3 public class HttpServer
   4 {
   5    public static void main(String [] args)
   6    {
   7       int port = Integer.parseInt(args[0]);
   8       ServerSocket serverSocket;
   9  try
  10       {
  11        String fs = "";
  12        serverSocket = new ServerSocket(port);
  13        Socket server = serverSocket.accept();
  14        DataInputStream in = new DataInputStream(server.getInputStream());
  15        for(;;) {
  16         fs = fs + String.format("%c", in.readByte());
  17         if (fs.indexOf("\r\n\r\n") != -1 ) { break;}            
  18         }
  19        System.out.print(fs);
  20        DataOutputStream out = new DataOutputStream(server.getOutputStream());
  21        out.writeBytes("HTTP/1.1 200 OK\r\nContent-Type: text/html\r\n\r\n<html><body><h1> This is a simple http server response.</h1></body></html>");
  22        server.close();                             
  23       }catch(IOException e)
  24       {
  25          e.printStackTrace();
  26       }
  27    }
  28 }
Compile and run HttpServer program
Compile this HttpServer program using command javac. Specify file HttpServer.java as parameter to this javac command. Run this compiled program by invoking command java. Pass two parameters two this command. First one is class file HttpServer (extension .class is omitted) and second parameter is TCP/IP port number. In this example port number specified is 8080, nothing rational, it cane be ay permissible number.

C:\test>javac HttpServer.java
C:\test>java HttpServer 8080
GET / HTTP/1.1
Host: 127.0.0.1:8080
Connection: keep-alive
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8
Upgrade-Insecure-Requests: 1
User-Agent: Mozilla/5.0 (Windows NT 6.1; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/46.0.2490.86 Safari/537.36
Accept-Encoding: gzip, deflate, sdch
Accept-Language: en-US,en;q=0.8
Open any browser which supports http protocol and type http://127.0.0.1:8080/ in address bar. You should see below output as shown in the picture. After serving one request HttpServer program terminates. We have to run the again to serve another request. However it cane be tweaked easily to server any number of request one by one. Also it can be tweaked to handle multiple request at the same time using thread. If we the response text sent, there are characters pairs \r\n embedded in the response. We have to send message in that format because browser expects in that format as this is the open application protocol using whcih web server and we browser exchanges information.

Response received from this simple web server displayed in a browser
attachment:simpleHttpResponse.jpg

We do not use this type of HTTP web server in Fusion. This is too primitive.

HTTP protocol and web server/container
Now we will move away from Java primitive programming to create web server and client program. We will now use already ready made available web server and write web application in Java and deploy that application on web container. We will see what is web container. We will start with downloading web container and creating a static web page which display message such as "This is a simple http server response.". There are many web container available in the market. Some of them are Apache/Tomcat, Jetty, JBoss, etc. Let us download from link which Jetty version 8 and is used in fusion. http://download.eclipse.org/jetty/8.1.17.v20150415/dist/jetty-distribution-8.1.17.v20150415.zip. Unzip it. Create a directory webapps\test and create a file webapps\test\index.html containing html tags as mentioned below. Start the Jetty web container as below.

C:\jetty8\jetty-distribution-8.1.17.v20150415>mkdir webapps\test
C:\jetty8\jetty-distribution-8.1.17.v20150415>type webapps\test\index.html
          <html>
            <body>
                 <h1>This is a simple http server response.</h1>
            </body>
          </html>
C:\jetty8\jetty-distribution-8.1.17.v20150415>java -jar start.jar
2015-11-15 18:32:15.284:INFO:oejs.Server:jetty-8.1.17.v20150415
2015-11-15 18:32:15.300:INFO:oejdp.ScanningAppProvider:Deployment monitor C:\jetty8\jetty-distribution-8.1.17.v20150415\webapps at interval 1
2015-11-15 18:32:15.315:INFO:oejd.DeploymentManager:Deployable added: C:\jetty8\jetty-distribution-8.1.17.v20150415\webapps\test
2015-11-15 18:32:15.799:INFO:oejdp.ScanningAppProvider:Deployment monitor C:\jetty8\jetty-distribution-8.1.17.v20150415\contexts at interval 1
2015-11-15 18:32:15.814:INFO:oejd.DeploymentManager:Deployable added: C:\jetty8\jetty-distribution-8.1.17.v20150415\contexts\javadoc.xml
2015-11-15 18:32:15.846:INFO:oejs.AbstractConnector:Started SelectChannelConnector@0.0.0.0:8080 
Now open a browser and in address bar type http://localhost:8080/test/index.html. Here multiple request can be handled. Page index.html cane be accessed from many browsers running on same system/ other networked system. But the page we served is static page. Also we do not specify HTTP protocol character pair \r\n. It is taken care by Jetty container.

Login to appliance run command #dir /ci/jetty* these are the Jetty instance directory to store logs, proeprties, etc. CentOS command #ps -eaf |grep jetty shows number of Jetty instance running on Appliance.

Response received from this Jetty web server displayed in a browser
attachment:simpleHttpResponseFromJetty.jpg

We do use Jetty container in Fusion. But not in this way.

Web container and web application
Now we will create a web application. We will use java only. We know how to write client/server program using java and exchange messages between them. Web application is organized in a directory file with some set of class files and xml file which is understood by web container. In fact we are supposed to provide some information in some xml file to web container. So let me start first by creating some necessary directories and files in them.

Creating necessary directories and files

C:\test>mkdir mywebapp
C:\test>cd mywebapp
C:\test\mywebapp>mkdir WEB-INF
C:\test\mywebapp>cd WEB-INF
C:\test\mywebapp\WEB-INF>mkdir classes
C:\test\mywebapp\WEB-INF>mkdir lib
C:\test\mywebapp\WEB-INF>cd classes
C:\test\mywebapp\WEB-INF\classes>mkdir com\bagh
C:\test\mywebapp\WEB-INF\classes>
Directories creation is over. Now we will write our first web application using Java. Create a XML file. Also download a jar file and copy to appropriate directory. Compile our web application and create file call war file and deploy the war file. We call it deploying the war file. Actually web container will locate the war file and load it for execution and trigger the execution. Reflection API is used to find the routine name.

HelloClient.java

Toggle line numbers
   1 package com.bagh;
   2 import java.io.*;
   3 import javax.servlet.ServletException;
   4 import javax.servlet.http.*;
   5 public class HelloClient extends HttpServlet { 
   6      public void doGet(HttpServletRequest request,  HttpServletResponse response)  throws ServletException, IOException 
   7      {  
   8        response.setContentType("text/html");  
   9        PrintWriter out = response.getWriter( );  
  10        out.println("<html><head><title>Hello Client</title></head><body><h1>This is a simple http server response.</h1></body></html>" );  
  11         out.close(); 
  12      } 
  13 }
Save the java file HelloClient.java in directory WEB-INF\classes\com\bagh. Download the file http://central.maven.org/maven2/javax/servlet/javax.servlet-api/3.1.0/javax.servlet-api-3.1.0.jar and save it in directory WEB-INF\lib. Now it is time to compile HelloClient.java and create web application(a war file). Below are the steps to do that. Before that we have to create one web.xml file and save it in directory WEB-INF

web.xml

<?xml version="1.0" encoding="ISO-8859-1"?>
<web-app>       
     <servlet>          
         <servlet-name>helloclient</servlet-name>
         <servlet-class>com.bagh.HelloClient</servlet-class>                    
          <init-param>
               <param-name>foo</param-name>     
               <param-value>bar</param-value>  
           </init-param>        
    </servlet>  
     <servlet-mapping>          
         <servlet-name>helloclient</servlet-name>               
         <url-pattern>/hello</url-pattern>
     </servlet-mapping>
</web-app>
If we see web.xml there is a tag <servlet-class>, in this tag we are telling container that in class com.bagh.HelloClient routine doGet is defined. And also we are telling container through xml tag <url-pattern> that any request which has prefix /hello, call the routine doGet which is present in class com.bagh.HelloClient.

Multi threading is handled by Jetty container. If multiple requests came, multiple instance of routine doGet will be running in different thread. So routine doGet is automatically capable to handle many request at a time which facilitated Jetty container. Any thing is to be shared inside routine doGet it has to be synchronized. For example if you want to count number of request handle by routine doGet in global variable, it's update has to be synchronized.

C:\test\mywebapp\WEB-INF\classes>javac -cp ".;..\lib\*" com\bagh\HelloClient.java
C:\test\mywebapp\WEB-INF\classes>cd ..
C:\test\mywebapp\WEB-INF>cd ..
C:\test\mywebapp>jar cvf mywebapp.war WEB-INF
added manifest
adding: WEB-INF/(in = 0) (out= 0)(stored 0%)
adding: WEB-INF/classes/(in = 0) (out= 0)(stored 0%)
adding: WEB-INF/classes/com/(in = 0) (out= 0)(stored 0%)
adding: WEB-INF/classes/com/bagh/(in = 0) (out= 0)(stored 0%)
adding: WEB-INF/classes/com/bagh/HelloClient.class(in = 818) (out= 485)(deflated 40%)
adding: WEB-INF/classes/com/bagh/HelloClient.java(in = 562) (out= 296)(deflated 47%)
adding: WEB-INF/classes/javac(in = 0) (out= 0)(stored 0%)
adding: WEB-INF/lib/(in = 0) (out= 0)(stored 0%)
adding: WEB-INF/lib/javax.servlet-api-3.1.0.jar(in = 95806) (out= 84372)(deflated 11%)
adding: WEB-INF/web.xml(in = 512) (out= 210)(deflated 58%)
Deploying the war file mywebapp.war
Copy the war file mywebapp.war to directory C:\jetty8\jetty-distribution-8.1.17.v20150415\webapps. Our web application is deployed. Start the Jetty container if it not already running. Use command C:\jetty8\jetty-distribution-8.1.17.v20150415>java -jar start.jar

If all goes well, below message will be displayed in the console

Message in the console

2015-11-15 23:21:14.521:INFO:oejd.DeploymentManager:Deployable added: C:\jetty8\jetty-distribution-8.1.17.v20150415\webapps\mywebapp.war
2015-11-15 23:21:14.534:INFO:oejw.WebInfConfiguration:Extract jar:file:/C:/jetty8/jetty-distribution-8.1.17.v20150415/webapps/mywebapp.war!/ to C:\Users\baghbagh\AppData\Local\Temp\jetty-0.0.0.0-8080-
mywebapp.war-_mywebapp-any-\webapp
Message in my system
attachment:warFileDeployedConsole.jpg

Checking output in browser
Type http://localhost:8080/mywebapp/hello in the address bar of browser

attachment:warFileDeployedBrowser.jpg

We do use Jetty container in Fusion. But not in this way. Also our web application does not look like this in Fusion

Web container, web application, Spring, JSON and REST call
Here onwards we will not use primitive method to compile java program, war file, copying dependency jar file to lib directory, etc.. We will be using library jar files approved by Atlas. So we should have correct settings.xml in directory C:\Users\<User name>\.m2. If you do not know what is settings.xml ask somebody who knows about it. And we will be using maven to do build which is to compile and create war file. We will be using Atlas library so we should be connected to HPE office network. We will be using Maven version 3.2.1 and Java version 1.7.0_51. If you do not know how to set up maven ask for help some body who has done that.

Let us check maven version installed in our system using below command..

C:\>mvn --version
Apache Maven 3.2.1 (ea8b2b07643dbb1b84b6d16e1f08391b666bc1e9; 2014-02-14T23:07:52+05:30)
Maven home: C:\opt\apache-maven-3.2.1
Java version: 1.7.0_51, vendor: Oracle Corporation
Java home: C:\opt\java\jre
Default locale: en_US, platform encoding: Cp1252
OS name: "windows 7", version: "6.1", arch: "amd64", family: "windows"
C:\>
Our aim is to create war(Web archive file) file using maven and get java code compiled through maven. Maven expects certain directory structure and java program files and other required files to be present in appropriate directories. So we will proceed like this. Let us first create required directories using below 3 commands.

C:\test\spring-json>mkdir src\main\java\com\rb
C:\test\spring-json>mkdir src\main\resources
C:\test\spring-json>mkdir src\main\webapp\WEB-INF
Directory com\rb is to make java compiler happy and we will put java program file MyController.java in it. In the beginning of file MyController.java there is package name mentioned which is com.rb. So directory com\rb and package name com.rb are related. Other directories are to make maven happy so that it can create war file with required directory structure.

MyController.java

Toggle line numbers
   1 package com.rb;
   2 import org.codehaus.jackson.annotate.JsonTypeName;
   3 import org.springframework.stereotype.Controller;
   4 import org.springframework.web.bind.annotation.RequestBody;
   5 import org.springframework.web.bind.annotation.RequestMapping;
   6 import org.springframework.web.bind.annotation.RequestMethod;
   7 import org.springframework.web.bind.annotation.ResponseBody;
   8 import com.hp.ci.mgmt.logs.debug.DebugLog;
   9 import com.hp.ci.rest.annotations.PublicAPI;
  10 
  11 @JsonTypeName("welcome")
  12 class EmployeeDTO {
  13         public String[] getFriends() {
  14                 return friends;
  15         }
  16         public void setFriends(String[] friends) {
  17                 this.friends = friends;
  18         }
  19         String friends[] = {"Tom", "Jerry"};
  20         String myName = "Lokanath Bagh";
  21         public EmployeeDTO() {  
  22         }
  23         public String getMyName() {
  24                 return myName;
  25         }
  26         public void setMyName(String myName) {
  27                 this.myName = myName;
  28         }
  29         public int getLuckyNumber() {
  30                 return luckyNumber;
  31         }
  32         public void setLuckyNumber(int luckyNumber) {
  33                 this.luckyNumber = luckyNumber;
  34         }
  35         int luckyNumber = 123;
  36 }
  37 
  38 @Controller
  39 public class MyController {
  40         private static DebugLog LOG = new DebugLog("MyController", MyController.class);
  41     @PublicAPI
  42          @RequestMapping(value = "/helloget", method = RequestMethod.GET, consumes="application/json", produces="application/json")
  43           public @ResponseBody EmployeeDTO  findEmployeeGet() {
  44                 LOG.debug("BAGH:Got the request");
  45                 return new EmployeeDTO();
  46          }
  47     @RequestMapping(value = "/helloput", method = RequestMethod.PUT, consumes="application/json", produces="application/json")
  48     public @ResponseBody EmployeeDTO helloWorld(
  49                 @RequestBody final EmployeeDTO resource) {
  50         resource.setMyName(resource.getMyName() + "  Put Extra");
  51         return resource;
  52     }
  53 
  54     @RequestMapping(value = "/hellopost", method = RequestMethod.POST, consumes="application/json", produces="application/json")
  55     public @ResponseBody EmployeeDTO hellopost(
  56                 @RequestBody final EmployeeDTO resource) {
  57         resource.setMyName(resource.getMyName() + "  Post Extra");
  58         return resource;
  59     }
  60 
  61     @RequestMapping(value = "/hellopatch", method = RequestMethod.PATCH, consumes="application/json", produces="application/json")
  62     public @ResponseBody EmployeeDTO hellopatch(
  63                 @RequestBody final EmployeeDTO resource) {
  64         resource.setMyName(resource.getMyName() + "  Patch Extra");
  65         return resource;
  66     }
  67 }
In file MyController.java there are some key points I want to highlight. The annotation @Controller is a hint to spring to scan the class file and get other annotation and related attributes of members of a class. Similarly annotation @RequestMapping, @ResponseBody are more hits to spring. Using information present in @RequestMapping annotation spring collects information about routine names and calls that routine if http(s) request is made on a specific URI. Here spring will call the routine findEmployeeGet if request is made by REST client/CURL for URI /sumit/rest/helloget and for method GET. Similarly we have other method such as PUT, POST, PATCH and their associated URI in the java program MyController.java.

There is a class named EmployeeDTO. It has got three member variables friends, myName and luckyNumber. All of them have getter and setter methods. This is important. Otherwise spring will through error during runtime.

rest-servlet.xml

<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
        xmlns:context="http://www.springframework.org/schema/context"
        xmlns:mvc="http://www.springframework.org/schema/mvc" 
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xmlns:ci="http://www.hp.com/ci"
        xmlns:tx="http://www.springframework.org/schema/tx"
        xsi:schemaLocation="
        http://www.springframework.org/schema/beans     
        http://www.springframework.org/schema/beans/spring-beans-3.0.xsd
        http://www.springframework.org/schema/context 
        http://www.springframework.org/schema/context/spring-context-3.0.xsd
        http://www.springframework.org/schema/mvc
        http://www.springframework.org/schema/mvc/spring-mvc-3.0.xsd
        http://www.hp.com/ci http://www.hp.com/ci/ci.xsd
        http://www.springframework.org/schema/tx 
        http://www.springframework.org/schema/tx/spring-tx-3.0.xsd">
        <context:component-scan base-package="com.rb"/>    
        <mvc:annotation-driven />
        <tx:annotation-driven />
</beans>
They key points I want to highlight here is that the XML tag context:component-scan. We are telling spring to scan the java package com.rb(see file MyController.java) and looks spring related annotation.

web.xml

<?xml version="1.0" encoding="UTF-8"?>
<!-- (C) Copyright 2013-2014 Hewlett Packard Enterprise Development LP -->
<web-app id="WebApp_ID" version="2.4" xmlns="http://java.sun.com/xml/ns/j2ee" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://java.sun.com/xml/ns/j2ee http://java.sun.com/xml/ns/j2ee/web-app_2_4.xsd">
    <context-param>
        <param-name>contextConfigLocation</param-name>
        <param-value>
            /WEB-INF/rest-servlet.xml
        </param-value>
    </context-param>
    <listener>
        <listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
    </listener>
    <servlet>
        <servlet-name>rest</servlet-name>
        <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
        <load-on-startup>1</load-on-startup>
    </servlet>    
    <servlet-mapping>
        <servlet-name>rest</servlet-name>
        <url-pattern>/rest/*</url-pattern>
    </servlet-mapping>
    <welcome-file-list>
        <welcome-file>index.html</welcome-file>
    </welcome-file-list>

</web-app>
See the XML tag servlet-class. The value is org.springframework.web.servlet.DispatcherServlet. This is the class name where routine doGet is defined. We are telling Jetty container to look for doGet routine in this class. If you above in one of our example we have defined doGet routine in class com.bagh.HelloClient. See another XML tag url-pattern, we are telling Jetty container that any request which in the form /sumit/rest/* call the routine doGet which is defined in class org.springframework.web.servlet.DispatcherServlet.

Now the routine doGet defined in class org.springframework.web.servlet.DispatcherServlet will further distribute the request based on @RequestMapping annotation. Spring routine doGet will call appropriate routine based URI requested or through error to requester.

Another tag is param-value inside tag context-param. This is the parameters to spring. We are telling Jetty container that make this parameter available (a file name rest-servlet.xml) spring. Actually spring looks for file "rest" plus "-servlet.xml" in directory WEB-INF by default. The string "rest" is the value of XML tag servlet-name. We are telling spring in file rest-servlet.xml which class to scan to look for annotation.

pom.xml

<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.bagh</groupId>
  <artifactId>sumit</artifactId>
  <packaging>war</packaging>
  <version>0.0.1-SNAPSHOT</version>
  <name>buni Maven Webapp</name>
  <url>http://maven.apache.org</url>

    <parent>
        <artifactId>build</artifactId>
        <groupId>com.hp.ci.mgmt</groupId>
        <version>3.00.00-SNAPSHOT</version>
        <relativePath>../build</relativePath>
    </parent>
    
  <dependencies> 
        <dependency>
            <groupId>com.hp.ci.atlas</groupId>
            <artifactId>messaging-sdk</artifactId>
        </dependency>
  </dependencies>
  <build>
    <finalName>sumit</finalName>
  </build>
</project>
Here we are telling maven about the dependencies file, the version, war file name, etc. Dependency files means all spring, hibernate, rabbitmq, etc. We are using all the libraries (jar files) used in fusion version 3.00.00-SNAPSHOT. Inside build project we defined atlas version, java compiler version used and many other things. If you have clone fusion repository you can see the pom.xml inside build directory.

Copy the java program file MyController.java to directory src\main\java\com\rb. Copy files web.xml and rest-servlet.xml to directory src\main\webapp\WEB-INF. Copy pom.xml to root directory, here it is C:\test\spring-json>.

Now build the project using mvn command. If all goes well, mvn will print BUILD SUCCESS, somewhere in the end.

C:\test\spring-json>mvn clean install
.
.
.

[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 9.378 s
[INFO] Finished at: 2015-11-16T21:59:13+05:30
[INFO] Final Memory: 33M/446M
[INFO] ------------------------------------------------------------------------
If build is success there should be war file created. File path would be C:\test\spring-json\target\sumit.war. Copy the file sumit.war to directory C:\jetty8\jetty-distribution-8.1.17.v20150415\webapps. Start the Jetty container using command C:\jetty8\jetty-distribution-8.1.17.v20150415>java -jar start.jar. If all goes well below message will be displayed in the console somewhere in the end.

C:\jetty8\jetty-distribution-8.1.17.v20150415>java -jar start.jar
.
.
.
22:20:24.573 [main] INFO  o.s.web.servlet.DispatcherServlet - FrameworkServlet 'rest': initialization completed in 344 ms
22:20:24.573 [main] DEBUG o.s.web.servlet.DispatcherServlet - Servlet 'rest' configured successfully
.
.
.
It is time to test the output from our web application. We will use curl command to test this web application. On Windows we have to use double quote ", single quote ' will not work.

GET REST method test

C:\test\spring-json>curl -g -x "" -k -sS -X GET -H "Accept-Language:en" -H "Content-Type:application/json" -H "Accept:application/json" http://localhost:8080/sumit/rest/helloget
{"luckyNumber":123,"friends":["Tom","Jerry"],"myName":"Lokanath Bagh"}
POST REST method test
{ 
C:\>curl -g -x "" -k -i -X POST -H "Content-Type:application/json" -H "Accept:application/json"  http://localhost:8080/sumit/rest/hellopost -d "{\"luckyNumber\":123,\"friends\":[\"Tom\",\"Jerry\"],\"m
yName\":\"Lokanath Bagh\"}"
HTTP/1.1 200 OK
Date: Mon, 16 Nov 2015 18:09:44 GMT
Content-Type: application/json
Transfer-Encoding: chunked
Server: Jetty(8.1.17.v20150415)

{"friends":["Tom","Jerry"],"luckyNumber":123,"myName":"Lokanath Bagh  Post Extra"}
C:\>
PATCH REST method test

C:\>curl -g -x "" -k -i -X PATCH -H "Content-Type:application/json" -H "Accept:application/json"  http://localhost:8080/sumit/rest/hellopatch -d "{\"luckyNumber\":123,\"friends\":[\"Tom\",\"Jerry\"],\
"myName\":\"Lokanath Bagh\"}"
HTTP/1.1 200 OK
Date: Mon, 16 Nov 2015 18:11:42 GMT
Content-Type: application/json
Transfer-Encoding: chunked
Server: Jetty(8.1.17.v20150415)

{"friends":["Tom","Jerry"],"luckyNumber":123,"myName":"Lokanath Bagh  Patch Extra"}
C:\>
You can download the complete maven project by clicking the link spring-json.7z . Then unzip it and go to directory where is file pom.xml is present and run the command "mvn clean install" to build the war file. You can also import to eclipse as maven project and do build, file editing, etc. .

Web container, web application, Spring, JSON, REST call, RabbitMQ and Spring amqp
In fusion we use RabbitMQ to pass message from web application to another web application. Message is passed in JOSN format. In stead of using RabbitMQ directly we the framework provided by springframework called amqp (Advanced Message Queuing Protocol ). Our aim will be to call CURL command pass some data and write that data to RabbitMQ and read that asynchronously and write to Jetty console. So let us begin first creating required directories which we have done previously.


C:\test\spring-rabbitmq>mkdir src\main\java\com\rb
C:\test\spring-rabbitmq>mkdir src\main\resources
C:\test\spring-rabbitmq>mkdir src\main\webapp\WEB-INF
Modify the file MyRabbitConfig.java in two below lines of code. File MyRabbitConfig.java is present down. Take data from file /ci/pre-ha-data/messaging/amqp-setting.properties. This file is present on the appliance where OneView is running and RabbitMQ server is running. You can install RabbitMQ in your system and use it. If you have done already, you can use RabbitMQ default user name and password as guest/guest. Otherwise take user name and password from file /ci/pre-ha-data/messaging/amqp-setting.properties .

        final String userName = "scmbadmin";
        final String userPwd = "USER_PASSWORD_CHANGE_ME";

[root@localhost ~]# cat /ci/pre-ha-data/messaging/amqp-setting.properties
.
.
.
amqp.server.username=scmbadmin
# 'USER PASSWORD CHANGE ME'
amqp.server.password=USER_PASSWORD_CHANGE_ME
.
.
.
MyController.java
Copy this file to directory src\main\java\com\rb .

Toggle line numbers
   1 package com.rb;
   2 
   3 import javax.annotation.Resource;
   4 
   5 import org.codehaus.jackson.annotate.JsonTypeName;
   6 import org.springframework.amqp.rabbit.core.RabbitTemplate;
   7 import org.springframework.stereotype.Controller;
   8 import org.springframework.web.bind.annotation.RequestBody;
   9 import org.springframework.web.bind.annotation.RequestMapping;
  10 import org.springframework.web.bind.annotation.RequestMethod;
  11 import org.springframework.web.bind.annotation.ResponseBody;
  12 
  13 import com.hp.ci.mgmt.logs.debug.DebugLog;
  14 import com.hp.ci.mgmt.messaging.model.ResourceStateMessage;
  15 import com.hp.ci.rest.annotations.PublicAPI;
  16 
  17 @JsonTypeName("welcome")
  18 class EmployeeDTO {
  19         public String[] getFriends() {
  20                 return friends;
  21         }
  22         public void setFriends(String[] friends) {
  23                 this.friends = friends;
  24         }
  25 
  26         String friends[] = {"Tom", "Jerry"};
  27         String myName = "Lokanath Bagh";
  28         public EmployeeDTO() {          
  29         }
  30         public String getMyName() {
  31                 return myName;
  32         }
  33         public void setMyName(String myName) {
  34                 this.myName = myName;
  35         }
  36 
  37         public int getLuckyNumber() {
  38                 return luckyNumber;
  39         }
  40         public void setLuckyNumber(int luckyNumber) {
  41                 this.luckyNumber = luckyNumber;
  42         }
  43         int luckyNumber = 123;
  44 }
  45 
  46 @Controller
  47 public class MyController {
  48         private static DebugLog LOG = new DebugLog("MyController", MyController.class);
  49         @Resource(name = "rabbitTemplate")
  50         private RabbitTemplate template;
  51 
  52     @RequestMapping(value = "/helloput", method = RequestMethod.PUT, consumes="application/json", produces="application/json")
  53     public @ResponseBody EmployeeDTO helloWorld(
  54                 @RequestBody final EmployeeDTO resource) {
  55         resource.setMyName(resource.getMyName() + "  Put Extra");
  56         ResourceStateMessage dto = new ResourceStateMessage();
  57         dto.setResourceUri(resource.getMyName() + ", again Put Extra");
  58         template.convertAndSend("TEST_LOK_TOPIC_ECHANGE", "lok.cid", dto);
  59         return resource;
  60     }
  61 }
MyRabbitConfig.java
Copy this file to directory src\main\java\com\rb .

Toggle line numbers
   1 package com.rb;
   2 
   3 import java.util.Collections;
   4 import java.util.concurrent.Executors;
   5 
   6 import org.codehaus.jackson.map.ObjectMapper;
   7 import org.springframework.amqp.core.AcknowledgeMode;
   8 import org.springframework.amqp.core.AmqpAdmin;
   9 import org.springframework.amqp.core.AmqpTemplate;
  10 import org.springframework.amqp.core.Binding;
  11 import org.springframework.amqp.core.Binding.DestinationType;
  12 import org.springframework.amqp.core.Queue;
  13 import org.springframework.amqp.core.TopicExchange;
  14 import org.springframework.amqp.rabbit.connection.CachingConnectionFactory;
  15 import org.springframework.amqp.rabbit.connection.Connection;
  16 import org.springframework.amqp.rabbit.connection.ConnectionFactory;
  17 import org.springframework.amqp.rabbit.connection.ConnectionListener;
  18 import org.springframework.amqp.rabbit.core.RabbitAdmin;
  19 import org.springframework.amqp.rabbit.core.RabbitTemplate;
  20 import org.springframework.amqp.rabbit.listener.SimpleMessageListenerContainer;
  21 import org.springframework.amqp.rabbit.listener.adapter.MessageListenerAdapter;
  22 import org.springframework.amqp.support.converter.MessageConverter;
  23 import org.springframework.context.annotation.Bean;
  24 import org.springframework.context.annotation.Configuration;
  25 import org.springframework.util.Assert;
  26 
  27 import com.hp.ci.mgmt.logs.debug.DebugLog;
  28 import com.hp.ci.mgmt.messaging.BaseResourceScmbListener;
  29 import com.hp.ci.mgmt.messaging.model.ResourceStateMessage;
  30 import com.hp.ci.mgmt.messaging.rabbit.configuration.CustomJsonMessageConverter;
  31 import com.hp.ci.mgmt.messaging.rabbit.handler.DefaultSCMBJsonMappingExceptionHandler;
  32 
  33 @Configuration
  34 public class MyRabbitConfig {
  35         private static DebugLog LOG = new DebugLog("MyRabbitConfig", MyRabbitConfig.class);
  36         private static boolean isRabbitRunning = false;
  37         
  38         private String lokQueue = "LOK_AT_RD_QUEUE";    
  39     private String lokExchange = "TEST_LOK_TOPIC_ECHANGE";
  40     private String lokRouteKey = "lok.cid";
  41  
  42     @Bean
  43     public ConnectionFactory rabbitConnectionFactory()
  44     {
  45         final CachingConnectionFactory connectionFactory = new CachingConnectionFactory("localhost");
  46         connectionFactory.setChannelCacheSize(10);
  47         final String userName = "scmbadmin";
  48         final String userPwd = "USER_PASSWORD_CHANGE_ME";
  49         connectionFactory.setUsername(userName);
  50         connectionFactory.setPassword(userPwd);
  51         connectionFactory.addConnectionListener(new RabbitConnectionListener());
  52         LOG.debug("BAGH:Rabbitmq connection factory created. " + connectionFactory);
  53         return connectionFactory;
  54     }
  55 
  56     @Bean
  57     public AmqpAdmin amqpAdmin(ConnectionFactory rabbitConnectionFactory)
  58     {
  59         final RabbitAdmin admin = new RabbitAdmin(rabbitConnectionFactory);
  60         admin.setAutoStartup(false);
  61         LOG.debug("BAGH:RabbitAdmin create with autoStartup = " + admin.isAutoStartup());
  62         return admin;
  63     }
  64    
  65         @Bean
  66         TopicExchange exchange() {
  67                 return new TopicExchange(lokExchange);
  68         }
  69         
  70     @Bean
  71     public  TopicExchange createExchange(AmqpAdmin amqpAdmin, TopicExchange exchange) {
  72     final RabbitAdmin admin = (RabbitAdmin) amqpAdmin;
  73         admin.declareExchange(exchange);
  74         LOG.info("BAGH:Created exchange : {}", exchange);
  75         return exchange;
  76     }
  77   
  78     @Bean 
  79     public Queue queue(AmqpAdmin amqpAdmin) {
  80         RabbitAdmin admin = (RabbitAdmin )amqpAdmin;
  81         Queue queue1 = new Queue(lokQueue, true, false, false);
  82         admin.declareQueue(queue1);
  83         return queue1;            
  84     }
  85     @Bean
  86     public Binding  createBinding(AmqpAdmin amqpAdmin, TopicExchange exchange, Queue queue)
  87     {
  88         RabbitAdmin admin = (RabbitAdmin )amqpAdmin;
  89         final Binding binding = new Binding(queue.getName(), DestinationType.QUEUE,
  90                         exchange.getName(), lokRouteKey,
  91                 Collections.<String, Object> emptyMap());
  92         admin.declareBinding(binding);
  93         LOG.debug("BAGH:Creating rabbit binding : " + binding);
  94         return binding;
  95     }
  96 
  97 
  98     
  99     @Bean
 100     public ObjectMapper jacksonObjectMapper()
 101     {
 102         return new ObjectMapper();
 103     }
 104  
 105     @Bean
 106     public DefaultSCMBJsonMappingExceptionHandler defaultScmbJsonMappingExceptionHandler()
 107     {
 108         final DefaultSCMBJsonMappingExceptionHandler handler = new DefaultSCMBJsonMappingExceptionHandler();
 109 
 110         handler.setJsonObjectMapper(jacksonObjectMapper());
 111         return handler;
 112     }
 113 
 114     @Bean
 115     public CustomJsonMessageConverter rabbitMessageConverter(TopicExchange exchange)
 116     {
 117         final CustomJsonMessageConverter converter = new CustomJsonMessageConverter();
 118         converter.setJsonObjectMapper(jacksonObjectMapper());
 119 
 120         //add exception handler for scmb exchange.
 121         converter.addJsonMappingExceptionHandler(exchange.getName(), defaultScmbJsonMappingExceptionHandler());
 122 
 123         return converter;
 124     }
 125   
 126     class RabbitConnectionListener implements ConnectionListener {
 127 
 128                 @Override
 129                 public void onCreate(Connection connection) {
 130                         // TODO Auto-generated method stub
 131                         isRabbitRunning = true;
 132                         //createMyListener();
 133                         LOG.debug("BAGH:onCreate");
 134                 }
 135 
 136                 @Override
 137                 public void onClose(Connection connection) {
 138                         // TODO Auto-generated method stub
 139                         LOG.debug("BAGH:onClose");
 140                 }
 141         
 142     }
 143     @Bean
 144     public AmqpTemplate rabbitTemplate(AmqpAdmin amqpAdmin, TopicExchange exchange)
 145     {
 146         final RabbitAdmin rabbitAdmin = (RabbitAdmin) amqpAdmin;
 147         final RabbitTemplate template = rabbitAdmin.getRabbitTemplate();
 148         // all messages are converted to/from JSON.
 149         template.setMessageConverter(rabbitMessageConverter(exchange));
 150         LOG.debug("RabbitTemplate create : " + template);         
 151         return template;
 152     }
 153     
 154     //  return createContainer(listener, null, 0, queueNames);
 155     @Bean 
 156     LokListenerRabbit lokListenerRabbit() {
 157         return new LokListenerRabbit();
 158     }
 159     
 160     @Bean
 161     public SimpleMessageListenerContainer swmonListenerContainer(Queue queue, TopicExchange exchange)
 162     {
 163         return createScmbContainer(lokListenerRabbit(), exchange, queue.getName());
 164     }
 165     
 166     public SimpleMessageListenerContainer createScmbContainer(
 167             final BaseResourceScmbListener listener, TopicExchange exchange, final String... queueNames)
 168     {
 169         return createContainer(listener,exchange, queueNames);
 170     }
 171  
 172     public SimpleMessageListenerContainer createContainer(
 173             final Object listener, TopicExchange exchange, final String... queueNames)
 174     {
 175         return createContainer(listener, null, 0, exchange, queueNames);
 176     }
 177 
 178     public SimpleMessageListenerContainer createContainer(
 179             final Object listener,
 180             final MessageConverter customMessageConverter,
 181             final int concurrentConsumers, TopicExchange exchange, final String... queueNames)
 182     {
 183 
 184         if (null == queueNames || 0 == queueNames.length)
 185         {
 186             throw new IllegalArgumentException(
 187                     "Cannot configure SimpleMessageListenerContainer without a queue name!");
 188         }
 189 
 190         for (final String queueName : queueNames)
 191         {
 192             Assert.hasLength(queueName, "A queue name was not specified.");
 193         }
 194         final MessageListenerAdapter adapter = new MessageListenerAdapter(
 195                 listener);
 196         if (customMessageConverter == null)
 197         {
 198             adapter.setMessageConverter(rabbitMessageConverter(exchange));
 199         }
 200         else
 201         {
 202             adapter.setMessageConverter(customMessageConverter);
 203         }
 204 
 205         final SimpleMessageListenerContainer container = new SimpleMessageListenerContainer();
 206 
 207         container.setConnectionFactory(rabbitConnectionFactory());
 208         container.setQueueNames(queueNames);
 209         container.setMessageListener(adapter);
 210         container.setRecoveryInterval(50000);
 211         container.setReceiveTimeout(5000000);
 212         container.setAcknowledgeMode(AcknowledgeMode.AUTO);
 213         container.setChannelTransacted(true);
 214         // if concurrentConsumers > 0 , set it . Else will use default.
 215         if (concurrentConsumers > 0)
 216         {
 217             container.setConcurrentConsumers(concurrentConsumers);
 218             // this code is specifically for index module, where in case of
 219             // heavy listening load, sometime thread simply hangs.So of
 220             // precaution set it high.
 221             container.setTaskExecutor(Executors
 222                     .newFixedThreadPool(concurrentConsumers * 3));
 223         }
 224         //Try to restart it. 
 225         //adminFactory.startContainerWithRetry(container);
 226         container.start();
 227         LOG.info("Created rabbitmq message listener: " + container);
 228         return container;
 229     }
 230     
 231     class LokListenerRabbit  implements BaseResourceScmbListener {
 232 
 233         @Override
 234         public void handleMessage(ResourceStateMessage dto) {
 235                 // TODO Auto-generated method stub
 236 
 237                 LOG.info("BAGH:LokListenerRabbit: Got message = " + dto.getResourceUri());
 238         }
 239 
 240     }
 241 }
web.xml
Copy this file directory src\main\webapp\WEB-INF .

<?xml version="1.0" encoding="UTF-8"?>
<!-- (C) Copyright 2013-2014 Hewlett Packard Enterprise Development LP -->
<web-app id="WebApp_ID" version="2.4" xmlns="http://java.sun.com/xml/ns/j2ee" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://java.sun.com/xml/ns/j2ee http://java.sun.com/xml/ns/j2ee/web-app_2_4.xsd">


    <context-param>
        <param-name>contextConfigLocation</param-name>
        <param-value>
            /WEB-INF/rest-servlet.xml
        </param-value>
    </context-param>

    <listener>
        <listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
    </listener>

    <servlet>
        <servlet-name>rest</servlet-name>
        <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
        <load-on-startup>1</load-on-startup>
    </servlet>
    
    <servlet-mapping>
        <servlet-name>rest</servlet-name>
        <url-pattern>/rest/*</url-pattern>
    </servlet-mapping>

    <welcome-file-list>
        <welcome-file>index.html</welcome-file>
    </welcome-file-list>

</web-app>
rest-servlet.xml
Copy this file directory src\main\webapp\WEB-INF .

<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
        xmlns:context="http://www.springframework.org/schema/context"
        xmlns:mvc="http://www.springframework.org/schema/mvc" 
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xmlns:ci="http://www.hp.com/ci"
        xsi:schemaLocation="
        http://www.springframework.org/schema/beans     
        http://www.springframework.org/schema/beans/spring-beans-3.0.xsd
        http://www.springframework.org/schema/context 
        http://www.springframework.org/schema/context/spring-context-3.0.xsd
        http://www.springframework.org/schema/mvc
        http://www.springframework.org/schema/mvc/spring-mvc-3.0.xsd
        http://www.hp.com/ci http://www.hp.com/ci/ci.xsd">

        <context:component-scan base-package="com.rb"/>    
        <mvc:annotation-driven />

</beans>
pom.xml
Copy this file to directory C:\test\spring-rabbitmq>

<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.bagh</groupId>
  <artifactId>buni</artifactId>
  <packaging>war</packaging>
  <version>0.0.1-SNAPSHOT</version>
  <name>buni Maven Webapp</name>
  <url>http://maven.apache.org</url>

    <parent>
        <artifactId>build</artifactId>
        <groupId>com.hp.ci.mgmt</groupId>
        <version>3.00.00-SNAPSHOT</version>
        <relativePath>../build</relativePath>
    </parent>
    
  <dependencies> 
        <dependency>
            <groupId>com.hp.ci.atlas</groupId>
            <artifactId>messaging-sdk</artifactId>
        </dependency>        
  </dependencies>
  <build>
    <finalName>myrabbitmq</finalName>
  </build>
</project>
Complete project
If you want to get complete maven project just click the link spring-rabbitmq.7z . Unzip it you will have all required files in place. Just you have to trigger the build.

Build your war file myrabbitmq
Trigger the maven build sitting on directory C:\test\spring-rabbitmq> whre pom.xml is present. If all goes well you will see BUILD SUCCESS message somewhere in the end.

C:\test\spring-rabbitmq>mvn clean install
[INFO] Scanning for projects...
.
.
.
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 21.015 s
[INFO] Finished at: 2015-11-18T15:01:28+05:30
[INFO] Final Memory: 26M/314M
[INFO] ------------------------------------------------------------------------
C:\test\spring-rabbitmq>
Tunnelling with RabbitMQ server running on Appliance
If you want to use RabbitMQ running on appliance then you have to do tunnel. Create tunnel as below. IP address 15.212.160.139 is appliance IP and port 5672 is the TCP/IP port on which RabbitMQ server is listening.

$ssh -L 5672:localhost:5672 root@15.212.160.139

Deploying war file myrabbitmq
To deploy war, first let us make directory C:\jetty8\jetty-distribution-8.1.17.v20150415\webapps empty to avoid unwanted interference. Copy the war file C:\test\spring-rabbitmq\target\myrabbitmq.war to directory C:\jetty8\jetty-distribution-8.1.17.v20150415\webapps.

Start the Jetty container

C:\jetty8\jetty-distribution-8.1.17.v20150415>java -jar start.jar
REST method PUT test using CURL
Check the URI which is myrabbitmq/rest/helloput. Name myrabbitmq is war file name. String rest have some from web.xml tag servlet-name. String helloput is come form annotation @RequestMapping .

C:\Users\baghbagh>curl -g -x "" -k -i -X PUT -H "Content-Type:application/json" -H "Accept:application/json"  http://localhost:8080/myrabbitmq/rest/helloput -d "{\"luckyNumber\":123,\"friends\":[\"Tom
\",\"Jerry\"],\"myName\":\"Lokanath Bagh\"}"
HTTP/1.1 200 OK
Date: Wed, 18 Nov 2015 04:45:08 GMT
Content-Type: application/json
Transfer-Encoding: chunked
Server: Jetty(8.1.17.v20150415)
{"luckyNumber":123,"myName":"Lokanath Bagh and Sumit  Put Extra","friends":["Tom","Jerry"]}
Output in Jetty console
attachment:spring-rabbitmq-console.jpg

Web container, web application, Spring, JSON, REST call, Hibernate and Postgres
In Fusion we use Hibernate to persist many information in the data base. It is good to play around with small sample code and get some hands on. So here is the example. Let us start with creation of directories. If you want the maven project which has all the files present already click the link spring-hibernate.7z . Unzip it and trigger maven command "mvn clean install" where pom.xml is present. Now go to section Trigger the maven build

In this project what I am going to do is I will implement PUT REST call to insert records into postgress database and GET rest call to retrieve those records in JSON format. We will create tunnel to access postgres database running on OneView appliance.

Let us create the required directories which we have created already.

C:\test\spring-hibernate>mkdir src\main\java\com\rb
C:\test\spring-hibernate>mkdir src\main\resources
C:\test\spring-hibernate>mkdir src\main\webapp\WEB-INF
C:\test\spring-hibernate>mkdir src\main\webapp\WEB-INF\spring
The project files
Below are the files present in this project.

pom.xml
This pom.xml is maven XML file. We specify the dependency library(jar file). We will be using hibernate so we need Atlas approved hibernate libraries. So we have specified artifactId base-db-hibernate. Also we are telling that we want maven to create war by specifying that in tag packaging. Package file name will be hibernate.war which we specify in tag finalName. Copy this file to directory C:\test\spring-hibernate> .

  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.bagh</groupId>
  <artifactId>buni</artifactId>
  <packaging>war</packaging>
  <version>0.0.1-SNAPSHOT</version>
  <name>buni Maven Webapp</name>
  <url>http://maven.apache.org</url>

    <parent>
        <artifactId>build</artifactId>
        <groupId>com.hp.ci.mgmt</groupId>
        <version>3.00.00-SNAPSHOT</version>
        <relativePath>../build</relativePath>
    </parent>
    
  <dependencies> 
        <dependency>
            <groupId>com.hp.ci.atlas</groupId>
            <artifactId>messaging-sdk</artifactId>
        </dependency>
        <dependency>
            <groupId>com.hp.ci.atlas</groupId>
            <artifactId>base-db-hibernate</artifactId>
        </dependency>
  </dependencies>
  <build>
    <finalName>hibernate</finalName>
  </build>
</project>
Bagh.java
This class will be used by hibernate that we are telling through the annotation @Entity. Hibernate expects a table with name Bagh. Bagh table has two columns. One is roll of type int and another one is name. Primary key used here is roll. You can not have duplicate primary key value that postgres will enforce if you try to insert duplicate roll value. Annotation @Id to tell hibernate that this is the primary key. Annotation @Column is another column in the table. Copy this file to directory src\main\java\com\rb .

Toggle line numbers
   1 package com.rb;
   2 
   3 import javax.persistence.Column;
   4 import javax.persistence.Entity;
   5 import javax.persistence.Id;
   6 
   7 
   8 /*
   9  * Create a table using below postgress command 
  10  * -- Table: "crm-core".bagh
  11 
  12 -- DROP TABLE "crm-core".bagh;
  13 
  14 CREATE TABLE "crm-core".bagh
  15 (
  16   name character varying(255),
  17   roll integer NOT NULL,
  18   CONSTRAINT bagh_pkey PRIMARY KEY (roll)
  19 )
  20 WITH (
  21   OIDS=FALSE
  22 );
  23 ALTER TABLE "crm-core".bagh
  24   OWNER TO "crm-core_owner";
  25 GRANT ALL ON TABLE "crm-core".bagh TO "crm-core_owner";
  26 GRANT ALL ON TABLE "crm-core".bagh TO "crm-core_user";
  27 GRANT SELECT ON TABLE "crm-core".bagh TO "crm-core_readonly";
  28  */
  29 @Entity
  30 public class Bagh {
  31 public Bagh(int roll, String name) {
  32                 super();
  33                 this.roll = roll;
  34                 this.name = name;
  35         }
  36 public Bagh() {
  37                 super();
  38                 // TODO Auto-generated constructor stub
  39         }
  40 @Id
  41 int roll;
  42 public int getRoll() {
  43         return roll;
  44 }
  45 public void setRoll(int roll) {
  46         this.roll = roll;
  47 }
  48 public String getName() {
  49         return name;
  50 }
  51 public void setName(String name) {
  52         this.name = name;
  53 }
  54 @Column
  55 String name;
  56 }
MyController.java
This is the class where REST api PUT and GET is implemented. When call is made through CURL command (see below) on URI /hibernate/rest/helloget class EmployeeDTO is returned with data filled from table Bagh and other member variable. URI /hibernate/rest/helloput creates a record using class Bagh. We have one class named MyDao.java which has two routines(getCxpEntity, saveCxpEntity) to save record and retrieve records in the form of Bagh class. These routines call hibernate routine. Class EmployeeDTO has getters and setters for all member variables. Also getters and setters for all members of class Bagh. Class MyController has annotations @Controller which is intercepted by spring and build list of URIs, creates beans, etc. Copy this file to directory src\main\java\com\rb .

Toggle line numbers
   1 package com.rb;
   2 
   3 import java.util.List;
   4 
   5 import javax.annotation.Resource;
   6 
   7 import org.codehaus.jackson.annotate.JsonTypeName;
   8 import org.hibernate.SessionFactory;
   9 import org.springframework.stereotype.Controller;
  10 import org.springframework.web.bind.annotation.RequestBody;
  11 import org.springframework.web.bind.annotation.RequestMapping;
  12 import org.springframework.web.bind.annotation.RequestMethod;
  13 import org.springframework.web.bind.annotation.ResponseBody;
  14 
  15 import com.hp.ci.mgmt.logs.debug.DebugLog;
  16 import com.hp.ci.mgmt.messaging.model.ResourceStateMessage;
  17 import com.hp.ci.rest.annotations.PublicAPI;
  18 
  19 
  20 
  21 @JsonTypeName("welcome")
  22 class EmployeeDTO {
  23 
  24 
  25         public String[] getFriends() {
  26                 return friends;
  27         }
  28         public void setFriends(String[] friends) {
  29                 this.friends = friends;
  30         }
  31 
  32         String friends[] = {"Tom", "Jerry"};
  33         String myName = "Sumit Bagh";
  34         public EmployeeDTO() {
  35                 
  36         }
  37         public String getMyName() {
  38                 return myName;
  39         }
  40         public void setMyName(String myName) {
  41                 this.myName = myName;
  42         }
  43 
  44         public int getLuckyNumber() {
  45                 return luckyNumber;
  46         }
  47         public void setLuckyNumber(int luckyNumber) {
  48                 this.luckyNumber = luckyNumber;
  49         }
  50 
  51         int luckyNumber = 123;
  52         public List<Bagh> getAllEntity() {
  53                 return allEntity;
  54         }
  55         public void setAllEntity(List<Bagh> allEntity) {
  56                 this.allEntity = allEntity;
  57         }
  58 
  59         public List<Bagh> allEntity;
  60 }
  61 
  62 @Controller
  63 public class MyController {
  64         private static DebugLog LOG = new DebugLog("MyController", MyController.class);
  65         static int countRecord = 8888;
  66     @Resource(name = "sessionFactory")
  67     private SessionFactory sessionFactory;
  68     
  69     @Resource(name = "myDao")
  70     private MyDao myDao;
  71     private List<Bagh> testEntity;
  72 
  73     @PublicAPI
  74             @RequestMapping(value = "/helloget", method = RequestMethod.GET, consumes="application/json", produces="application/json")
  75           public @ResponseBody EmployeeDTO  findEmployeeGet() {
  76                 LOG.debug("BAGH:Got the request:sessionFactory=" + sessionFactory);
  77                 ResourceStateMessage dto = new ResourceStateMessage();
  78                 dto.setResourceUri("Some foo message");
  79                 testEntity = myDao.getCxpEntity();
  80                 for (Bagh temp : testEntity) {
  81                         LOG.debug("BAGH:Got the cxp record switchIDs =" + temp.getName()); 
  82                 }
  83                 EmployeeDTO emp = new EmployeeDTO();
  84                 emp.setAllEntity(testEntity);
  85                 return emp;
  86          }
  87 
  88     @RequestMapping(value = "/helloput", method = RequestMethod.PUT, consumes="application/json", produces="application/json")
  89     public @ResponseBody EmployeeDTO helloWorld(
  90                 @RequestBody final EmployeeDTO resource) {
  91         resource.setMyName(resource.getMyName() + "  Put Extra");
  92         ResourceStateMessage dto = new ResourceStateMessage();
  93         dto.setResourceUri(resource.getMyName() + ", again Put Extra");
  94         Bagh newR = new Bagh();
  95         newR.setRoll(countRecord);
  96         countRecord++; // We are in multi threaded environment here.  countRecord increment should be done with synchronize block. You have been warned.  
  97         newR.setName("Lokanath=" + countRecord);
  98         myDao.saveEntity(newR); // This call may fail if record already exists with same primary key, if web application is restarted.
  99         return resource;
 100     }
 101 }
MyDao.java
This class defined two routines getCxpEntity and saveEntity to talk to hibernate. Copy this file to directory src\main\java\com\rb .

Toggle line numbers
   1 package com.rb;
   2 import java.util.List;
   3 import javax.annotation.Resource;
   4 import org.hibernate.LockMode;
   5 import org.hibernate.SessionFactory;
   6 import org.hibernate.criterion.DetachedCriteria;
   7 import org.hibernate.criterion.Order;
   8 import org.springframework.stereotype.Service;
   9 import org.springframework.transaction.annotation.Transactional;
  10 import org.springframework.transaction.annotation.Propagation;
  11 
  12 @Service
  13 @Transactional(propagation = Propagation.REQUIRED)
  14 public class MyDao {
  15 
  16     @Resource(name = "sessionFactory")
  17     private SessionFactory sessionFactory;
  18     @SuppressWarnings("unchecked")
  19     public List<Bagh> getCxpEntity() {
  20         final DetachedCriteria criteria = DetachedCriteria
  21                 .forClass(Bagh.class);
  22         Order defaultOrder;
  23             defaultOrder = Order.asc("roll");
  24 
  25         return criteria.getExecutableCriteria(sessionFactory.getCurrentSession()).setReadOnly(true).setLockMode(LockMode.NONE)
  26                 .setFirstResult(0).setMaxResults(10)
  27                 .addOrder(defaultOrder).list();
  28     }
  29 
  30     public Bagh saveEntity(Bagh temp) {
  31         return (Bagh) sessionFactory.getCurrentSession().merge(temp);   
  32     }
  33 }
hibernate.cfg.xml
This configuration file used to tell hibernate not to allow hibernate users to create table through hibernate. Copy this file \src\main\resources.

<?xml version="1.0" encoding="UTF-8"?>
<!-- (C) Copyright 2013-2014 Hewlett Packard Enterprise Development LP -->
<!DOCTYPE hibernate-configuration PUBLIC "-//Hibernate/Hibernate Configuration DTD 3.0//EN"
                                         "http://hibernate.sourceforge.net/hibernate-configuration-3.0.dtd">
<!-- only need to define properties not already defined in hibernate.properties 
    or ones we want to override -->
<hibernate-configuration>
    <session-factory>
        <property name="show_sql">false</property>
<!--         <property name="hbm2ddl.auto">update</property> -->
    </session-factory>
</hibernate-configuration>
hibernate.properties
This file will be used by hibernate client routine to establish connection to postgress database server ( I call). Postgres user name is postgres and password is empty string. Schema is crm-core. Url is pointing to localhost and TCP/IP port is 9999. We will have to create tunnel to access hibernate where it is actually running(see below). And we have other standard information. Copy this file \src\main\resources.

# (C) Copyright 2014 Hewlett Packard Enterprise Development LP
hibernate.connection.username=postgres
hibernate.connection.password=""
hibernate.default_schema="crm-core"
hibernate.connection.url=jdbc:postgresql://127.0.0.1:9999/fusiondb
hibernate.connection.driver_class=org.postgresql.Driver
hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
hibernate.cache.provider_class=org.hibernate.cache.NoCacheProvider
hibernate-pool.properties
This file holds some hibernate parameter values, such as max and min value. Copy this file \src\main\resources.

# (C) Copyright 2013-2014 Hewlett Packard Enterprise Development LP
# Determines how many connections at a time c3p0 
# will try to acquire when the pool is exhausted. 
acquireIncrement=1

# If this is a number greater than 0, c3p0 will 
# test all idle, pooled but unchecked-out connections, 
# every this number of seconds
idleConnectionTestPeriod=100

# Max size of the pool
maxPoolSize=45

# Min size of the pool
minPoolSize=1

# The initial size of the pool
initialPoolSize=1

# The size of c3p0's PreparedStatement cache. 
# Zero means statement caching is turned off.
maxStatements=0

# The seconds a Connection can remain pooled but unused before 
# being discarded. Zero means idle connections never expire.
maxIdleTime=900

# The number of times an acquire request will be retried
acquireRetryAttempts=30
rest-servlet.xml
This is same as descried above in one of the above project. Telling spring which package to scan to look for annotation and take actions. Also we have two other important tags. Copy this file to src\main\webapp\WEB-INF .

<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
        xmlns:context="http://www.springframework.org/schema/context"
        xmlns:mvc="http://www.springframework.org/schema/mvc" 
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xmlns:ci="http://www.hp.com/ci"
        xmlns:tx="http://www.springframework.org/schema/tx"
        xsi:schemaLocation="
        http://www.springframework.org/schema/beans     
        http://www.springframework.org/schema/beans/spring-beans-3.0.xsd
        http://www.springframework.org/schema/context 
        http://www.springframework.org/schema/context/spring-context-3.0.xsd
        http://www.springframework.org/schema/mvc
        http://www.springframework.org/schema/mvc/spring-mvc-3.0.xsd
        http://www.hp.com/ci http://www.hp.com/ci/ci.xsd
        http://www.springframework.org/schema/tx 
        http://www.springframework.org/schema/tx/spring-tx-3.0.xsd">

        <context:component-scan base-package="com.rb"/>    
        <mvc:annotation-driven />
        <tx:annotation-driven />

</beans>
web.xml
This is same as described in one of the project above. Copy this file to src\main\webapp\WEB-INF .

<?xml version="1.0" encoding="UTF-8"?>
<!-- (C) Copyright 2013-2014 Hewlett Packard Enterprise Development LP -->
<web-app id="WebApp_ID" version="2.4" xmlns="http://java.sun.com/xml/ns/j2ee" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://java.sun.com/xml/ns/j2ee http://java.sun.com/xml/ns/j2ee/web-app_2_4.xsd">


    <context-param>
        <param-name>contextConfigLocation</param-name>
        <param-value>
            /WEB-INF/spring/*-config.xml
        </param-value>
    </context-param>

    <listener>
        <listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
    </listener>

    <servlet>
        <servlet-name>rest</servlet-name>
        <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
        <load-on-startup>1</load-on-startup>
    </servlet>
    
    <servlet-mapping>
        <servlet-name>rest</servlet-name>
        <url-pattern>/rest/*</url-pattern>
    </servlet-mapping>

    <welcome-file-list>
        <welcome-file>index.html</welcome-file>
    </welcome-file-list>

</web-app>
datasource-config.xml
We are telling to create a bean for hibernate which is dataSource. Copy the file directory src\main\webapp\WEB-INF\spring.

<?xml version="1.0" encoding="UTF-8"?>
<!-- (C) Copyright 2013-2014 Hewlett Packard Enterprise Development LP -->
<beans xmlns="http://www.springframework.org/schema/beans" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:context="http://www.springframework.org/schema/context" xmlns:p="http://www.springframework.org/schema/p" xmlns:tx="http://www.springframework.org/schema/tx"
    xmlns:jdbc="http://www.springframework.org/schema/jdbc"
    xsi:schemaLocation="
         http://www.springframework.org/schema/beans
         http://www.springframework.org/schema/beans/spring-beans-3.0.xsd
         http://www.springframework.org/schema/context
         http://www.springframework.org/schema/context/spring-context-3.0.xsd
         http://www.springframework.org/schema/tx
         http://www.springframework.org/schema/tx/spring-tx-3.0.xsd
         http://www.springframework.org/schema/jdbc
         http://www.springframework.org/schema/jdbc/spring-jdbc-3.0.xsd">


    <!-- Hibernate setup for Postgresql -->
    <context:property-placeholder location="classpath:hibernate.properties, classpath:hibernate-pool.properties" />

    <bean id="dataSource" class="com.mchange.v2.c3p0.ComboPooledDataSource" p:user="${hibernate.connection.username}"
        p:password="${hibernate.connection.password}" p:jdbcUrl="${hibernate.connection.url}" p:driverClass="${hibernate.connection.driver_class}"
        destroy-method="close">

        <!-- POOL CONFIGURATION USING c3p0 -->

        <!-- Determines how many connections at a time c3p0
            will try to acquire when the pool is exhausted.
        -->
        <property name="acquireIncrement" value="${acquireIncrement}" />

        <!-- If this is a number greater than 0, c3p0 will
            test all idle, pooled but unchecked-out connections,
            every this number of seconds -->
        <property name="idleConnectionTestPeriod" value="${idleConnectionTestPeriod}" /> <!-- seconds -->

        <!-- Max size of the pool -->
        <property name="maxPoolSize" value="${maxPoolSize}" />

        <!-- Min size of the pool -->
        <property name="minPoolSize" value="${minPoolSize}" />

        <property name="initialPoolSize" value="${initialPoolSize}" />

        <!-- The size of c3p0's PreparedStatement cache. Zero means statement caching is turned off. -->
        <property name="maxStatements" value="${maxStatements}" />

        <!-- The seconds a Connection can remain pooled but unused before being discarded. Zero means idle connections never expire. -->
        <property name="maxIdleTime" value="${maxIdleTime}" /> <!-- seconds -->

        <!-- The number of times an acquire request will be retried before failing -->
        <property name="acquireRetryAttempts" value="${acquireRetryAttempts}" />

        <!-- END c3p0 CONFIGURATION -->

    </bean>
</beans>
infrastructure-config.xml
Again creating bean transactionManager for hibernate. Copy the file directory src\main\webapp\WEB-INF\spring.

<?xml version="1.0" encoding="UTF-8"?>
<!-- (C) Copyright 2013-2014 Hewlett Packard Enterprise Development LP -->
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:context="http://www.springframework.org/schema/context"
    xmlns:p="http://www.springframework.org/schema/p" xmlns:tx="http://www.springframework.org/schema/tx"
    xsi:schemaLocation="
         http://www.springframework.org/schema/beans
         http://www.springframework.org/schema/beans/spring-beans-3.0.xsd
         http://www.springframework.org/schema/context
         http://www.springframework.org/schema/context/spring-context-3.0.xsd
         http://www.springframework.org/schema/tx 
         http://www.springframework.org/schema/tx/spring-tx-3.0.xsd">

    <bean id="transactionManager"
        class="org.springframework.orm.hibernate3.HibernateTransactionManager"
        p:sessionFactory-ref="sessionFactory" p:dataSource-ref="dataSource" />

    <tx:annotation-driven transaction-manager="transactionManager" />

</beans>
sessionfactory-config.xml
Again hibernate bean sessionFactory. Also telling hibernate which package to scan to look for annotation @Entity. In this case it is com.rb . Copy the file directory src\main\webapp\WEB-INF\spring.

<?xml version="1.0" encoding="UTF-8"?>
<!-- (C) Copyright 2013-2014 Hewlett Packard Enterprise Development LP -->
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:context="http://www.springframework.org/schema/context"
    xmlns:p="http://www.springframework.org/schema/p" xmlns:tx="http://www.springframework.org/schema/tx"
    xmlns:jdbc="http://www.springframework.org/schema/jdbc"
    xsi:schemaLocation="
         http://www.springframework.org/schema/beans
         http://www.springframework.org/schema/beans/spring-beans-3.0.xsd
         http://www.springframework.org/schema/context
         http://www.springframework.org/schema/context/spring-context-3.0.xsd
         http://www.springframework.org/schema/tx
         http://www.springframework.org/schema/tx/spring-tx-3.0.xsd
         http://www.springframework.org/schema/jdbc
         http://www.springframework.org/schema/jdbc/spring-jdbc-3.0.xsd">

     <!-- Hibernate session factory  -->
    <bean id="sessionFactory"
          class="org.springframework.orm.hibernate3.annotation.AnnotationSessionFactoryBean"
          p:configLocation="classpath:hibernate.cfg.xml">

        <property name="packagesToScan">
            <list>
                <value>com.rb</value>
            </list>
        </property>

        <property name="dataSource">
            <ref bean="dataSource" />
        </property>
    </bean>

</beans>
Trigger the maven build
Go to directory spring-hibernate where pom.xml is present and trigger mavne build. If all goes all BUILD SUCCESS message wil be displayed somewhere in the end.

C:\test\spring-hibernate>mvn clean install
.
.
.
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 23.648 s
[INFO] Finished at: 2015-11-18T20:46:03+05:30
[INFO] Final Memory: 27M/439M
[INFO] ------------------------------------------------------------------------
Create tunnel to access Hibernate
IP is 15.212.160.139. This is IP of Appliance where is OneView is running and postgres is installed and running.

ssh -L 9999:localhost:5432 root@15.212.160.139
Create table called Bagh
Let us create one table named Bagh using psql command as follows.

Do ssh to IP 15.212.160.139 (Your appliance IP)

[root@localhost ~]# psql -U postgres
postgres=# \c fusiondb
fusiondb=# set schema 'crm-core';
fusiondb=# CREATE TABLE "crm-core".bagh ( name character varying(255), roll integer NOT NULL, CONSTRAINT bagh_pkey PRIMARY KEY (roll)) WITH ( OIDS=FALSE);
fusiondb=# ALTER TABLE "crm-core".bagh OWNER TO "crm-core_owner";
fusiondb=# GRANT ALL ON TABLE "crm-core".bagh TO "crm-core_owner";
fusiondb=# GRANT ALL ON TABLE "crm-core".bagh TO "crm-core_user";
fusiondb=# GRANT SELECT ON TABLE "crm-core".bagh TO "crm-core_readonly";
Deploy the war file hibernate.war
Copy the war file hibernate.war to directory C:\jetty8\jetty-distribution-8.1.17.v20150415\webapps. Make sure there is no other war file or directory present in the directory to avoid unwanted interference.

Start the Jetty container

C:\jetty8\jetty-distribution-8.1.17.v20150415>java -jar start.jar
PUT REST call. Insert two records

C:\test\spring-hibernate>curl -g -x "" -k -i -X PUT -H "Content-Type:application/json" -H "Accept:application/json"  http://localhost:8080/hibernate/rest/helloput -d "{\"luckyNumber\":123,\"friends\":[\"Tom\",\"Jerry\"],\"allEntity\":[],\"myName\":\"Lokanath Bagh\"}"
HTTP/1.1 200 OK
Date: Wed, 18 Nov 2015 14:39:37 GMT
Content-Type: application/json
Transfer-Encoding: chunked
Server: Jetty(8.1.17.v20150415)

{"luckyNumber":123,"myName":"Lokanath Bagh  Put Extra","allEntity":[],"friends":["Tom","Jerry"]}

C:\test\spring-hibernate>curl -g -x "" -k -i -X PUT -H "Content-Type:application/json" -H "Accept:application/json"  http://localhost:8080/hibernate/rest/helloput -d "{\"luckyNumber\":123,\"friends\":[\"Tom\",\"Jerry\"],\"allEntity\":[],\"myName\":\"Lokanath Bagh\"}"
HTTP/1.1 200 OK
Date: Wed, 18 Nov 2015 14:39:43 GMT
Content-Type: application/json
Transfer-Encoding: chunked
Server: Jetty(8.1.17.v20150415)

{"luckyNumber":123,"myName":"Lokanath Bagh  Put Extra","allEntity":[],"friends":["Tom","Jerry"]}
GET REST call. Fetch two records

C:\test\spring-hibernate>curl -g -x "" -k -i -X GET -H "Content-Type:application/json" -H "Accept:application/json"  http://localhost:8080/hibernate/rest/helloget
HTTP/1.1 200 OK
Date: Wed, 18 Nov 2015 14:39:50 GMT
Content-Type: application/json
Transfer-Encoding: chunked
Server: Jetty(8.1.17.v20150415)

{"luckyNumber":123,"myName":"Sumit Bagh","allEntity":[{"name":"Lokanath=8889","roll":8888},{"name":"Lokanath=8890","roll":8889}],"friends":["Tom","Jerry"]}
C:\test\spring-hibernate>
Two records are {"name":"Lokanath=8889","roll":8888} and {"name":"Lokanath=8890","roll":8889}.

Spring, RabbitMQ, Hibernate and Postgres as standalone program
This is the sample program to post a message to RabbitMQ server and read the message back. And write some record to a table in postgres database using hibernate. This is a standalone java program. You can download the complete maven project by clicking the link spring-hibernate-rabbitmq-standalone.7z . Import to eclipse as maven project. Before you could run the application as Java application you have to follow below two steps.

Create two tunnels. One for hibernate and one for RabbitMQ. IP address 15.212.161.214 is your appliance address.

##Hibernate tunnel
#ssh -L 9999:localhost:5432 root@15.212.161.214
## RabbitMQ tunnel
#ssh -L 5672:localhost:5672 root@15.212.161.214 
Create a table namely Bagh on postgres. Login to your appliance and run below commands.

[root@localhost ~]# psql -U postgres
postgres=# \c fusiondb
fusiondb=# set schema 'crm-core';
fusiondb=# CREATE TABLE "crm-core".bagh ( name character varying(255), roll integer NOT NULL, CONSTRAINT bagh_pkey PRIMARY KEY (roll)) WITH ( OIDS=FALSE);
fusiondb=# ALTER TABLE "crm-core".bagh OWNER TO "crm-core_owner";
fusiondb=# GRANT ALL ON TABLE "crm-core".bagh TO "crm-core_owner";
fusiondb=# GRANT ALL ON TABLE "crm-core".bagh TO "crm-core_user";
fusiondb=# GRANT SELECT ON TABLE "crm-core".bagh TO "crm-core_readonly";
Run the imported maven project as Java Application
Below is the output seen in console in eclipse.

.
.
.
23:41:12.795 [SimpleAsyncTaskExecutor-1] INFO  com.rb.MyRabbitConfig - BAGH:LokListenerRabbit: Got message =  Sumit Bagh, hello there
.
.
.
23:41:15.386 [main] DEBUG com.rb.MyApp - BAGH:Got the cxp record switchIDs =Lokanath=8989

Running the program again will not work. You have to delete the inserted record in the first run. Or drop the table Bagh and create it again as mentioned above.

Task creation in Atlas
Here I will tell you how to create Atlas task in the service that Atlas provide. We create task on a resource and each task has unique id (URI). This is some sort of telling user/others that I am making progress. Periodically task creater can update the task so that others can read that and get the progress you are making or any error is encountered, etc. Download the stand alone maven project by clicking the link atlas-task.7z . Unzip and import to eclipse and run this as Java application. But before you can run you have to modify the source file as below, create a tunnel to the system where OneView is running.

Modify the few source files.

File com\auth\TrustedRm.java
Specify password PASSWORD as hpvse1, hponeview or any valid password for root account.

.
.
.
public static final String PASSWORD = "hpvse1";
.
.
.
File \com\rb\MyApp.java
Modify below lines of code as appropriate. Literal APPLIANCE_IP is IP where OneView is running. RESOURCE_URI is a valid interconnect URI which is managed by OneView on appliance which has ip APPLIANCE_IP. APPLIANCE_URL is the URL which points to localhost but we have to create a tunnel as mentioned below. Atlas task web application will be listening to port 80 and protocol is HTTP.

.
.
.
public static final String APPLIANCE_IP = "15.212.161.211"; 
public static final String RESOURCE_URI = "/rest/interconnects/2036b91a-e1c4-4612-b6f7-f82f75831892";
public static final String APPLIANCE_URL = "http://localhost:8080";
.
.
.
Create tunnel. IP 15.212.161.211 is appliance ip where OneView is running.

#ssh -L 8080:localhost:80 root@15.212.161.211
Trigger the build
Go to directory where pom.xml file is present and trigger the below maven command. If all goes file you will see BUILD SUCESS message in the end.

C:\test\atlas-task>mvn clean install
.
.
.
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 21.467 s
[INFO] Finished at: 2015-11-25T18:21:45+05:30
[INFO] Final Memory: 40M/691M
[INFO] ------------------------------------------------------------------------
Running the standalone program and the output
Refresh the project from eclipse and run the program from eclipse as Java Application.

Output on interconnect page on OneView UI. Interconnect URI is /rest/interconnects/2036b91a-e1c4-4612-b6f7-f82f75831892

attachment:atlas-task-OneView-icm-page.jpg

Get the running task using curl command. See the text "name": "Tom says this is a test task.".

#AUTH=$(psql -A -t --dbname=ueproto --user=postgres -c "select session_id from session.session where username='erm'";)
#curl -g -x "" -k -sS -i -X GET  -H "auth:${AUTH}" -H "Content-Type:application/json" -H "Accept:application/json"  https://localhost/rest/tasks?filter="taskState='Running'"
JSON output.

{
    "type": "TaskResourcePaginatedCollection",
    "members": [
        {
            "type": "TaskResource",
            "associatedResourceUri": "/rest/interconnects/2036b91a-e1c4-4612-b6f7-f82f75831892",
            "taskOutput": [],
            "percentComplete": 50,
            "taskState": "Running",
            "taskStatus": null,
            "parentTaskUri": null,
            "taskErrors": [],
            "totalSteps": 0,
            "associatedTaskUri": null,
            "completedSteps": 0,
            "computedPercentComplete": 50,
            "expectedDuration": 0,
            "progressUpdates": [],
            "userInitiated": true,
            "name": "Tom says this is a test task.",
            "owner": "Sumit",
            "eTag": null,
            "created": "2015-11-25T10:56:29.342Z",
            "modified": "2015-11-25T10:56:29.379Z",
            "category": "interconnects",
            "uri": "/rest/tasks/690A9B49-3AC0-415D-8F93-8C3FD400543B"
        }
    ],
    "start": 0,
    "nextPageUri": null,
    "prevPageUri": null,
    "count": 2,
    "total": 2,
    "eTag": null,
    "created": null,
    "modified": null,
    "category": "tasks",
    "uri": "/rest/tasks?count=50&start=0&filter=taskState%3D'Running'"
}
Creating alert using Atlas in standalone program
This is the sample program to create and event on a resource. Here it is on an enclosure. We create an event and post it on enclosure and read that as alert and print the resource URI. Download the maven project by clicking link atlas-alert.7z. Modify the few source files.

File com\auth\TrustedRm.java
Specify password PASSWORD as hpvse1, hponeview or any valid password for root account.

.
.
.
public static final String PASSWORD = "hpvse1";
.
.
.
File \com\rb\MyApp.java
Modify below lines of code as appropriate. Literal APPLIANCE_IP is IP where OneView is running. RESOURCE_URI is a valid interconnect URI which is managed by OneView on appliance which has ip APPLIANCE_IP. APPLIANCE_URL is the URL which points to localhost but we have to create a tunnel as mentioned below. Atlas task web application will be listening to port 80 and protocol is HTTP.

.
.
.
public static final String APPLIANCE_IP = "15.212.161.211"; 
public static final String RESOURCE_URI = "/rest/enclosures/0000000000A66101";
public static final String APPLIANCE_URL = "http://localhost:8080";
.
.
.
Create tunnel. IP 15.212.161.211 is appliance ip where OneView is running.

#ssh -L 8080:localhost:80 root@15.212.161.211
Trigger the build
Go to directory where pom.xml file is present and trigger the below maven command. If all goes file you will see BUILD SUCESS message in the end.

C:\test\atlas-alert>mvn clean install
.
.
.
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 21.467 s
[INFO] Finished at: 2015-11-25T18:21:45+05:30
[INFO] Final Memory: 40M/691M
[INFO] ------------------------------------------------------------------------
Run the program
Run the program as java application from eclipse.

Output in OneView UI in enclosure page having URI /rest/enclosures/0000000000A66101
attachment:alert-event-in-ui-in-enclosure-page.jpg

Creating primitive UI
Here I have created some simple JavaScripts and UI page and get some data from backend and display it in a page. This sample scripts and page will give you a some amount of idea which will help to understant the UI code.

Build the UI project
Clone fusion git repository. Create some branch. Go to directory fusion\ui-js. Run the maven command "mvn clean initialize". Now your have to copy some files and synch the UI code to a fusion running VM.

File src\main\webapp\js\cic\shell-require.js
Copy the file to path src\main\webapp\js\cic . Link to file shell-require.js

/*!
 * (C) Copyright 2011-2015 Hewlett Packard Enterprise Development LP
 */

require({
        baseUrl : './',
        paths : {
                // If you changed something here, you should change it in
                // src/main/build/app.build.js
                // as well as src/test/js/require-base.js
                // and consider if changes need to be made to
                // src/tour/js/tour/tour-require.js
                jquery : 'js/lib/jquery',
                lib : 'js/lib',
                cic : 'js/cic'
        },
        priority : [ 'modernizr', 'jquery' ],
        waitSeconds : 20
// make VPN more resilient
}, [ 'cic/baghtest/LoginResourceSumit', 'jquery', 'lib/jquery.cookie' ],
                function(loginDo) {
                        "use strict";

                        $.ajaxSetup({
                                // Disable caching of AJAX responses for development
                                cache : false
                        });

                        $(document).ready(function() {
                                loginDo.doLogin();

                        });
                });

File src\main\webapp\js\cic\baghtest\LoginResourceSumit.js
Copy the file to path src\main\webapp\js\cic\baghtest as LoginResourceSumit.js. File link : LoginResourceSumit.js

// (C) Copyright 2011-2015 Hewlett Packard Enterprise Development LP
define(['jquery'],
function() { "use strict";
    var LoginResourceSumit = (function() {

        function LoginResourceSumit() {
            var handlers2 = {
                    success : function(item) {
                        var jsonNice = JSON.stringify(item, null, "\t");
                        $("#demojsondata").show();
                        $("#demotextarea").text(jsonNice);
                    },
                    error : function(errorInfo) {
                        alert("errorInfo" + errorInfo);
                    }
                }; 
            var writeOptions = {
                path : '/',
                secure : true
            };
            function setCookie(s, val) {
                writeOptions.secure = (window.location.protocol === "https:");
                $.cookie(s, val, writeOptions);
            }
  
            function getMasterdata() {
                var newOptions = {apiVersion : "300"};
                ajax("/rest/index/resources?sort=name%3Aasc&count=100&start=0&category=enclosures", 'GET', handlers2, newOptions); 
            };
            this.getMasterdata = getMasterdata;

                var handlers = {
                    success : function(loginSessionIdDto) {
                        //alert("loginSessionIdDto" + loginSessionIdDto.sessionID);
                        $("#demo").html("Hello Fusion! sessionID =" + loginSessionIdDto.sessionID);
                        setCookie("token", loginSessionIdDto.sessionID);
                        $("#demotextarea").show();
                        $("#demobutton").show();
                        $("#demobutton").click(getMasterdata);
                    },
                    error : function(errorInfo) {
                        alert("errorInfo" + errorInfo);
                    }
                };


    
            function encodeObject(obj) {
                var key,
                    fieldType;

                if (!obj) {
                    return;
                }

                for (key in obj) {
                    if (obj.hasOwnProperty(key)) {
                        fieldType = typeof(obj[key]);
                        if (fieldType === 'string') {
                            try {
                                obj[key] = encode(obj[key]);
                            }
                            catch (err) {
                                // do nothing. Probably hit this in Firefox for some protected field
                            }
                        }
                        else if (fieldType === 'object') {
                            // recursively encode the object.
                            encodeObject(obj[key]);
                        }
                    }
                }
            }
            function getCookies() {
                var cookies = { },
                    name;
                if (document.cookie && document.cookie != '') {
                    var pairs = document.cookie.split(';');
                    for (var i = 0; i < pairs.length; i++) {
                        var pair = pairs[i].split("=");
                        name = decodeURIComponent(pair[0].replace(/^ /, ''));
                        cookies[name] = decodeURIComponent(pair[1]);
                    }
                }
                return cookies.token;
            }
             /**
             * Create a set of options for an ajax call which is the combination of the standard ones,
             * and any the user passed in. Adds data parameter if included.
             */
            function ajaxOptions (uri,type,handlers,options,data,etag) {
                
                // Determine how to handle options param
                var hasOptions = false,
                    async = true,
                    encodeResults = true,
                    encodeErrors = true;
                
                if (options){
                    if (typeof(options)=='boolean') {
                        hasOptions=false;
                        // Reverse polarity because old method signature was synchronous
                        async = options?false:true;
                    }
                    else {
                        if (typeof(options)=='object') {
                            hasOptions = true;
                            // Allow callers to turn off response encoding just in case untouched responses are needed.
                            if (options.hasOwnProperty('encodeResults')) {
                                encodeResults = options.encodeResults;
                            }
                            if (options.hasOwnProperty('encodeErrors')) {
                                encodeErrors = options.encodeErrors;
                            }
                        }
                    }
                }
                
                // Do initial setup of options, this is the original version of this function
                var finalOptions = {
                    url : uri,
                    type : type,
                    async : async,
                    success : function(data, status, xhr) {
                        if (encodeResults) {
                            encodeObject(data);
                        }
                        if (handlers && handlers.success) {
                            handlers.success(data, status, xhr);
                        }
                        //performance.endOperation(uri);
                    },
                    error : function (jqXHR, textStats, errorThrown) {
                        alert("Error =" + textStats +":"+ errorThrown);
                    },
                    contentType : "application/json",
                    dataType : "json",
                    headers : {
                        "auth" : getCookies(),
                        "Accept-language" : "en"
                    }
                };
                //alert("Auth:"+ finalOptions.headers.auth);
                var myEtag = etag;
                var apiVersion = 1;
                if (hasOptions) {
                    if (options && options.hpEtag) {
                        myEtag = options.hpEtag;
                    }
                    if (options && options.apiVersion) {
                        apiVersion = options.apiVersion;
                    }
                    $.extend(true,finalOptions,options);  
                    delete finalOptions.hpEtag;
                    delete finalOptions.apiVersion;
                }
                if(myEtag){
                    var etagType = (type=="GET")?"If-None-Match":"If-Match";
                    finalOptions.headers[etagType] = myEtag;
                }
                finalOptions.headers['X-API-Version'] = apiVersion.toString();
                if (data){
                    finalOptions.data = data;
                }
                return finalOptions;
            }   
            function ajax(uri, type, handlers, options,data, etag) {
                $.ajax(ajaxOptions(uri, type, handlers, options, data, etag));
            }
            this.doLogin = function() {
                var loginInfoDto = {
                    userName : 'Administrator',
                    password : 'hpvse123',
                    authLoginDomain : 'LOCAL',
                    loginMsgAck : null
                };
                        

                var newOptions = {apiVersion : "200"};
                ajax("/rest/login-sessions", 'POST', handlers, newOptions, JSON.stringify(loginInfoDto)); 
            };
        }
        return new LoginResourceSumit();
    }());
    return LoginResourceSumit;
});

File src\main\webapp\index.html
Copy the file to path src\main\webapp as index.html . Link is simple-ui-index.html

<!DOCTYPE html>
<html class="no-js">
        <head>
                <meta http-equiv="X-UA-Compatible" content="IE=edge" />
                <meta charset="utf-8" />
                <title>OneView</title>
                <!-- (C) Copyright 2011-2015 Hewlett Packard Enterprise Development LP-->
                <meta name="description" content="" />
                <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
                <meta name="mobile-web-app-capable" content="yes">
                <!-- <script type="text/javascript" src="/branding/js/branding.js?v=${buildNumber}"></script>-->
                <script type="text/javascript" data-main="js/cic/shell-require.js" src="js/lib/require.js"></script>
        </head>

        <body>
                <div class="hp-logo"></div>
                <div id="demo" class="hp-spinner">
                        <div  class="hp-spinner-image"></div>
                        <p data-localize="core.loading">
                                Loading ... Please wait Mr. Tom.
                        </p>
                </div>
                <div>
                        <button id="demobutton" style="display:none">
                                Click here to get data from fusion. URI = "/rest/index/resources?sort=name%3Aasc&count=100&start=0&category=enclosures"
                        </button>
                        <div id="demojsondata" style="display:none">
                                JSON data is..
                        </div>
                        <div style="height:800px; width:800px; overflow-x: scroll; padding-bottom:10px; border:3px solid black;">
                                <pre id="demotextarea"> </pre>
                        </div>
                </div>
        </body>
</html>

Synch all these file to VM
Run the below command to synch your UI code to VM. This will change you main UI deployment. If you want to restore the original UI deployed, you have to change the git branch and synch it again.

$ pwd
/cygdrive/c/test/ui-js-test/ui-js

$./sync.sh root@192.168.0.103

Test your code
Go to the browser and type https://192.168.0.103/#/ in the address bar. This sample code expects fusion user name Administrator and password hpvse123. In browser address bar.

attachment:ui-js-browser-bar.jpg

If all goes well you will be asked to click the button to get REST data from a URI. After you click the click button, REST call will be made and JSON data will be retrieved from the URI printed in the browser. VM should have some enclosure discovered already.

attachment:ui-js-browser-output.jpg

Code explanation
Below are explanations for above files used in this example.

File index.html
If you see the body tag there is not much in this body tag. Initially we are displaying message "Loading ... Please wait Mr. Tom.". Other tag <div> are marked as display:none. In div tag with id "demotextarea", there is nothing to display. We have included external JavaScript file js/cic/shell-require.js and js/lib/require.js. We are calling the JavaScript function "require()" in module shell-require.js. We are passing the 3 parameters to it. First parameter is a JavaScript object, second parameter is JavaScript array, and third parameter is a function. Function "require" is defined in external library file js/lib/require.js. Requirejs is a framework which ensures that all required scripts modules are loaded before any script is executed otherwise it would have failed because of dependency files.

File shell-require.js
In this module we are calling function "require" and passing three parameters. Anonymous function function(loginDo) is called with parameter is loginDo by requiredjs framework. Parameter loginDo received the value from file content LoginResourceSumit.js. We call the routine loginDo.doLogin() which is defined in module LoginResourceSumit.js. Again we have placed the routine loginDo.doLogin() inside jquery function $(document).ready() which is called when DOM is loaded otherwise it could lead to some problem.

File LoginResourceSumit.js
In this module we are making jquery AJAX call to get session id and and make few more div tag visible so that you can click to get more data by making another AJAX call. Also we set session id as cookies and subsequent use. We registered handler on button. In the handler we make AJAX call to get more data from server.

Creating UI using MVP(Model View Presenter) model
MVP(Model View Presenter) is guidelines how to organize UI code. Scripts termed as model will talk to backend and get data and store in locally. Keeps polling data and triggers events (Events name given by programmer). For example : itemchange. Scripts terms as presenter will register for events with model scripts. In presenter script business logic is implemented. Presenter will also trigger events based on business logic. View scripts get required data from presenter through events and will talk to DOM and update DOM. View also registers for events from presenter. For example : networkportchange. Some meaning name given by programmer or designer.

Here are the sample directories and sample java scripts organized in MVP model. Which can be copied to OneView running appliance where Apache web server is running. Sample JavaScript code makes rest call to get auth code and using that auth code makes another REST call to get enclosure data.

UI code deployment
Download the project file ui-mvp.7z and unzip it. Go to directory and where synch.sh is present and run the synch command as below to deploy the UI project. This script rudely change your OneView login script , so you have to deploy the UI project from correct UI project directory to restore the OneView UI environment.

IP 15.212.161.230 is appliance IP where fusion is up and running which is all RMs are running.

#./sync.sh root@15.212.161.230
File src\main\webapp\index.html
Let me tell about the line "<script type="text/javascript" data-main="js/cic/shell-require.js" src="js/lib/require.js"></script> " in file index.html. First browser will execute he scripts present in file require.js. This is the frame work used in fusion to make sure that dependant script files loaded before abject defined in that scripts are referenced by other scripts. In this scripts functions requirejs, require and define get defined. All other scripts use them to tell requirejs that this is the dependencies. Then requirejs frmaework will load the scripts js/cic/shell-require.js and there after other fusion UI scripts get loaded on need basis which as user start clicking different pages/menu through hash links.

File src\main\webapp\js\cic\shell-require.js
In this scripts we are telling requirejs that load the file cic/baghtest/view/LoginView and call the routine view.init() which is actually cic/baghtest/view/LoginView.init. Aslo we are telling requirejs to load file js/lib/jquery and file js/lib/jquery.cookie. Another important routine is jquery routine $(document).ready(). Actually routine view.init() will not be called unless all dependant modules loaded. We are passing as function to jquery function $(document).ready() which will be called once page is loaded. If we see file LoginView.js we are telling requirejs by calling routine "define" in the beginning that the file LoginView.js depends on more files. They are "cic/baghtest/model/LoginResourceSumit.js" and "cic/baghtest/presenter/LoginPresenter.js". So requirejs will load them as well.

File src\main\webapp\js\cic\baghtest\view\LoginView.js
This scripts updates DOM using jquery routine. Registers handler for events "logindone" and "gotdata". I have created some random event names. It also calls presenter init routine and also calls resource routine getMasterdata when user clock one of the button appears in the page.

File src\main\webapp\js\cic\baghtest\presenter\LoginPresenter.js
This scripts calls resource routine to do a login by calling routine doLogin. Registers handler for events "logindone" and "gotdata" (Randomly given names). Thought just pass the same data to view but here business logic can be implemented and data can be customised further.

File src\main\webapp\js\cic\baghtest\model\LoginResourceSumit.js
This scripts talks to backend by making ajax call and triggers events "logindone" and "gotdata" (randomly named events). Events are registered mainly by presenter. Here resource actually events should be triggered unless there is change is backend data. That kind of logic is implemented. We are just passing the data to presenter.

Page look is similar to page look of above example
attachment:ui-js-browser-output.jpg

Hash link in the page and page loading
In fusion we load one html file which is index.html and using JavaScript we keep modifying it's content as per the need. Actually in OneView page we have hyper links appears and almost all of them are hash link. When this link is clicked browser will not get the page from server but one hash change event is triggered. Each hashlink has a page and some JavaScript associated with it. We append/overwrite that page and scripts in index.html file. Below is small model of that.

In this example If you click the link we are changing page content and hash link as well.

index.html

<html> 
<header> 

<script>
var testpage1 ='<div> This is page 11111</div> <a href="#page2"> Link to page 22222 </a>';
var testpage2 ='<div> This is page 22222</div> <a href="#page1"> Link to page 11111 </a>';
function hashclick() {
    var hashvalue1 = window.location.href;
    var hashvalue = hashvalue1.split("#");
    if (hashvalue[1] === "page1" ) {
        document.getElementById("hashpageid").innerHTML = testpage1;
    } else {
        document.getElementById("hashpageid").innerHTML = testpage2;
    }
}

window.addEventListener("hashchange", hashclick);
document.addEventListener('DOMContentLoaded', function() {
document.getElementById("hashpageid").innerHTML = testpage1;
}, false);
</script>

</header>

<body> 
    <h3 style="text-align:center;">This is test page for hash link</h3>
    <div id ="hashpageid" style="text-align:center;"></div>
</body>

</html>
Transacted runner project
This is the sample program to write some record to a table in postgres database using hibernate. This is a standalone java program. You can download the complete maven project by clicking the link spring-hibernate-rabbitmq-standalone.tar.gz . Import to eclipse as maven project. Before you could run the application as Java application you have to follow below two steps.

Create tunnel for hibernate. IP address 15.212.161.214 is your appliance address.

##Hibernate tunnel
#ssh -L 9999:localhost:5432 root@15.212.161.214
Create a table namely Bagh on postgres. Login to your appliance and run below commands.

[root@localhost ~]# psql -U postgres
postgres=# \c fusiondb
fusiondb=# set schema 'crm-core';
fusiondb=# CREATE TABLE "crm-core".bagh ( name character varying(255), roll integer NOT NULL, CONSTRAINT bagh_pkey PRIMARY KEY (roll)) WITH ( OIDS=FALSE);
fusiondb=# ALTER TABLE "crm-core".bagh OWNER TO "crm-core_owner";
fusiondb=# GRANT ALL ON TABLE "crm-core".bagh TO "crm-core_owner";
fusiondb=# GRANT ALL ON TABLE "crm-core".bagh TO "crm-core_user";
fusiondb=# GRANT SELECT ON TABLE "crm-core".bagh TO "crm-core_readonly";
Apache client example code
Before you could run the Java class HttpApacheJunkMoreJunk as Java application you have to get auth code manually and modify line ro.authToken("LTE3NTQxNDIwNDUyS_Hdirw7rtHtn2jHNB2Y9yT5LpCR25OV"); as required. Create a tunnel as below. Also make sure that you specify right URI. Project file for download apache-http-client.7z. This is maven project

##Hibernate tunnel
#ssh -L 9999:localhost:80 root@15.212.161.214
Transacted runner project with foreign key and enum issue
This is the sample program to write some record to a table with foreign key in it in postgres database using hibernate. This is a standalone java program. You can download the complete maven project by clicking the link spring-hibernate-rabbitmq-standalone-foreign-key.7z . Import to eclipse as maven project. Before you could run the application as Java application you have to follow below two steps.

Create tunnel for hibernate. IP address 15.212.161.214 is your appliance address.

##Hibernate tunnel
#ssh -L 9999:localhost:5432 root@15.212.161.214
Create a table namely Bagh and Students on postgres. Login to your appliance and run below commands.

[root@localhost ~]# psql -U postgres
postgres=# \c fusiondb
fusiondb=# set schema 'crm-core';
CREATE TABLE "crm-core".bagh ( name character varying(255), roll integer NOT NULL,
 sts character varying(255), CONSTRAINT bagh_pkey PRIMARY KEY (roll)) WITH ( OIDS=FALSE);
ALTER TABLE "crm-core".bagh OWNER TO "crm-core_owner";
GRANT ALL ON TABLE "crm-core".bagh TO "crm-core_owner";
GRANT ALL ON TABLE "crm-core".bagh TO "crm-core_user";
GRANT SELECT ON TABLE "crm-core".bagh TO "crm-core_readonly";

CREATE TABLE "crm-core".students
(
  id integer NOT NULL,
  junkb_roll integer,
  CONSTRAINT students_pkey PRIMARY KEY (id),
  CONSTRAINT fk99294c607e483c95 FOREIGN KEY (junkb_roll)
      REFERENCES "crm-core".bagh (roll) MATCH SIMPLE
      ON UPDATE NO ACTION ON DELETE NO ACTION
)
WITH (
  OIDS=FALSE
);

ALTER TABLE "crm-core".students OWNER TO "crm-core_owner";
GRANT ALL ON TABLE "crm-core".students TO "crm-core_owner";
GRANT ALL ON TABLE "crm-core".students TO "crm-core_user";
GRANT SELECT ON TABLE "crm-core".students TO "crm-core_readonly";
ILT MAT test Sample project
This is the sample program to create MAT test in BTI environment. This is a maven project. Import it and run as JUnit by right clicking on class ILT_MAT in right panel of eclipse. But before you could run modify file testdata\common.properties to point to the appliance where DCS is running and enclosures are imported. spring-hibernate-rabbitmq-standalone-ilt-mat.7z. Import to eclipse as maven project.

The End
