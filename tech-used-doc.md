Technology used:
1. Apache Tomcat,
2. Java
3. Struts
4. MySQL
5. jQuery

1.1. Apache Tomcat:
	Apache Tomcat is an open source web server that is developed by Apache software foundation. It basically make our Java Web applications to run on host and server based system and it is configured on local host port 8080. It generally runs JSP, Servlet etc. There is a built in web container called Catalina in the tomcat bin directory. It loads all http related request and has privilege to instantiate the GET and POST method's object . It also uses cynote I.e a http connector through network layer of the computer. All the execution is managed by JSP engine.

1.2. Installation:

1.2.1. Ubuntu Linux:

	For Ubuntu you can install Tomcat via the following commands.

>               sudo apt-get install tomcat7
> 		sudo apt-get install tomcat7-admin
> 		sudo apt-get install tomcat7-docs
> 		sudo apt-get install tomcat7-examples

1.2.2. Windows:

	Download the Windows installer for Tomcat7 from the Apache Tomcat Homepage and run the installer.

1.3. Managing Apache Tomcat:

1.3.1. Start Tomcat on Ubuntu (Linux):

	In Ubuntu the Tomcat server is started automatically. To restart Tomcat use the following command.

> 	# Restart
> 	sudo /etc/init.d/tomcat7 restart
> 	# Stop
> 	sudo /etc/init.d/tomcat7 stop

1.3.2. Start Tomcat on Windows:

	To start Tomcat use tomcat7.exe in the bin directory.

1.3.3. Test Tomcat:

The default port for Tomcat is 8080. After starting Tomcat on your local machine, you can validate if Tomcat is running the URL:

		> http://localhost:8080

1.3.4. Admin console

 	Tomcat provides a webbased adminstration console which can be started via the following link: 

	> http://localhost:8080/manager/html

	The available users can be found in the tomcat-users.xml file of the Tomcat configuration directory, i.e., the /etc/tomcat/tomcat-users.xml file under Ubuntu.

	On Ubuntu the user for the administrator console is not created automatically, you have to add the user entry manually to the /etc/tomcat7/tomcat-users.xml. The following listing gives an example for a user. To get more information try to login and see the resulting error message. Once you entered a user and a password, restart the Tomcat server to ensure your new user is activated.

> 		<role rolename="manager-gui" />
> 		<user username="tomcat" password="s3cret" roles="manager-gui" />

	The default user for the Tomcat administration console under Windows is admin with the admin password.

1.3.5. Deployment

	The standard deployment format for webapplications is a .war file. If you create a war application just put this application into the webapps folder. The next time tomcat starts it will unpack the war and make the application available.

	Web applications may require external libraries. Typically, web applications contain their own libraries but if you want to make certain libraries available for all applications you can put them into the folder "lib" and a subfolder below "lib". These libraries are then available for all web applications.


1.4. Developing Java web applications:

	The Java language at one point shifted it's focus from Applets and small/networked device programming to server side programming. The first API to be introduced towards this shift was the Servlet API.

	Servlets were great because you could write code to handle requests, invoke some business logic and generate the response html. The last of this is where things got complicated. If you have ever tried to generate a response HTML in a servlet, you know it's very cumbersome and unreadable, because all the HTML is being spitted out as strings. Also very often all the pages in a website have some common structure, like the header, footer, etc.

	JSP inverts this problem. Servlets were found to be great for writing business logic, but not for generating the view, because you were writing HTML as strings within a Java program. JSP's were created so developers could write HTML in an HTML like environment. JSP's also introduced several other constructs like tags, to allow front end developers to make use of looping, and conditional logic and several other things using a structure (tags) they were already familiar with.

	JSP's are compiled into Servlets, and that Servlet is what is executed in the server. You can mostly achieve a certain piece of programming logic using either JSP or Servlet, but Servlets are more suited to coding business logic, while JSP's are more suited to code the view. The ideal way is to use them together using the Model II design pattern.

1.5. Tomcat as HTTP Server:

	Tomcat also contains a HTTP connector which can be used to serve static HTML pages. The standard directory which will be served is below the Tomcat webapps/ROOT installation directory. Place static content into this directory.

	To allow directory browsing via Apache Tomcat change the listings parameter in the file conf/web.xmlfrom false to true.

> 	 <servlet>
>     	  		<servlet-name>default</servlet-name>
>      	     <servlet-class>org.apache.catalina.servlets.DefaultServlet</servlet-class>
>         			<init-param>
>            			 <param-name>debug</param-name>
>             			<param-value>0</param-value>
>        			 </init-param>
>         <init-param>
>             <param-name>listings</param-name>
>             <param-value>true</param-value>
>         </init-param>
>         <load-on-startup>1</load-on-startup>
>     </servlet>

1.6. Web Application:

	In computing, a web application or web app is a client–server software application in which the client (or user interface) runs in a web browser. Common web applications include webmail, online retail sales, online auctions, wikis, instant messaging services and many other functions.

	Applications are usually broken into logical chunks called "tiers", where every tier is assigned a role. Traditional applications consist only of 1 tier, which resides on the client machine, but web applications lend themselves to an n-tiered approach by nature. Though many variations are possible, the most common structure is the three-tiered application. In its most common form, the three tiers are called presentation, application and storage, in this order. A web browser is the first tier (presentation), an engine using some dynamic Web content technology (such as ASP, CGI, ColdFusion, Dart, JSP/Java, Node.js, PHP, Python or Ruby on Rails) is the middle tier (application logic), and a database is the third tier (storage). The web browser sends requests to the middle tier, which services them by making queries and updates against the database and generates a user interface.

	For more complex applications, a 3-tier solution may fall short, and it may be beneficial to use an n-tiered approach, where the greatest benefit is breaking the business logic, which resides on the application tier, into a more fine-grained model. Another benefit may be adding an integration tier that separates the data tier from the rest of tiers by providing an easy-to-use interface to access the data. For example, the client data would be accessed by calling a "list_clients()" function instead of making an SQL query directly against the client table on the database. This allows the underlying database to be replaced without making any change to the other tiers.

	There are some who view a web application as a two-tier architecture. This can be a "smart" client that performs all the work and queries a "dumb" server, or a "dumb" client that relies on a "smart" server. The client would handle the presentation tier, the server would have the database (storage tier), and the business logic (application tier) would be on one of them or on both.While this increases the scalability of the applications and separates the display and the database, it still doesn't allow for true specialization of layers, so most applications will outgrow this model.





2.1 Java:

	Java is a computer programming language. It enables programmers to write computer instructions using English based commands, instead of having to write in numeric codes. It’s known as a “high-level” language because it can be read and written easily by humans. Like English, Java has a set of rules that determine how the instructions are written. These rules are known as its “syntax”. Once a program has been written, the high-level instructions are translated into numeric codes that computers can understand and execute.

2.2 Creator of Java:

	In the early nineties, Java was created by a team led by James Gosling for Sun Microsystems. It was originally designed for use on digital mobile devices, such as cell phones. However, when Java 1.0 was released to the public in 1996, its main focus had shifted to use on the Internet. It provided more interactivity with users by giving developers a way to produce animated webpages . Over the years it has evolved as a successful language for use both on and off the Internet. A decade later, it’s still an extremely popular language with over 6.5million developers worldwide.

2.3 Reason to choose Java:

Java was designed with a few key principles in mind:

Easy to Use: The fundamentals of Java came from a programming language called c++. Although c++ is a powerful language, it was felt to be too complex in its syntax, and inadequate for all of Java's requirements. Java built on, and improved the ideas of c++, to provide a programming language that was powerful and simple to use
Reliability: Java needed to reduce the likelihood of fatal errors from programmer mistakes. With this in mind, object-oriented programming was introduced. Once data and its manipulation were packaged together in one place, it increased Java’s robustness.

Secure: As Java was originally targeting mobile devices that would be exchanging data over networks, it was built to include a high level of security. Java is probably the most secure programming language to date
Platform Independent: Programs needed to work regardless of the machine they were being executed on. Java was written to be a portable language that doesn't care about the operating system or the hardware of the computer.
	The team at Sun Microsystems were successful in combining these key principles, and Java's popularity can be traced to it being a robust, secure, easy to use, and portable language.

2.4.1 JVM:
	JVM (Java Virtual Machine) is an abstract machine. It is a specification that provides runtime environment in which java bytecode can be executed.
	JVMs are available for many hardware and software platforms. JVM, JRE and JDK are platform dependent because configuration of each OS differs. But, Java is platform independent.

The JVM performs following main tasks:
* Loads code
* Verifies code
* Executes code
* Provides runtime environment

2.4.2 JRE:

JRE is an acronym for Java Runtime Environment.It is used to provide runtime environment.It is the implementation of JVM. It physically exists. It contains set of libraries + other files that JVM uses at runtime.
Implementation of JVMs are also actively released by other companies besides Sun Micro Systems.











2.4.3 JDK:

JDK is an acronym for Java Development Kit.It physically exists.It contains JRE + development tools.


2.4.4. Types of Java Applications:

There are mainly 4 type of applications that can be created using java programming:

	1) Standalone Application

		It is also known as desktop application or window-based application. An application that we need to install on every machine such as media player, antivirus etc. AWT and Swing are used in java for creating standalone applications.

	2) Web Application

		An application that runs on the server side and creates dynamic page, is called web application. Currently, servlet, jsp, struts, jsf etc. technologies are used for creating web applications in java.

	3) Enterprise Application

		An application that is distributed in nature, such as banking applications etc. It has the advantage of high level security, load balancing and clustering. In java, EJB is used for creating enterprise applications.

	4) Mobile Application

		An application that is created for mobile devices. Currently Android and Java ME are used for creating mobile applications.




2.5.1 Setting Up the Java Path for Windows:

Assuming you have installed Java in c:\Program Files\java\jdk directory −

Right-click on 'My Computer' and select 'Properties'.

Click the 'Environment variables' button under the 'Advanced' tab.

Now, alter the 'Path' variable so that it also contains the path to the Java executable. Example, if the path is currently set to 'C:\WINDOWS\SYSTEM32', then change your path to read 'C:\WINDOWS\SYSTEM32;c:\Program Files\java\jdk\bin'.

2.5.2. Setting Up the ava Path for Linux, UNIX, Solaris, FreeBSD:

	Environment variable PATH should be set to point to where the Java binaries have been installed. Refer to your shell documentation, if you have trouble doing this.

	Example, if you use bash as your shell, then you would add the following line to the end of your '.bashrc: export PATH = /path/to/java:$PATH'

3. MySQL:

3.1 RDBMS:

	A Relational DataBase Management System (RDBMS) is a software that:
 Enables you to implement a database with tables, columns and indexes.
 Guarantees the Referential Integrity between rows of various tables.
 Updates the indexes automatically.

 Interprets an SQL query and combines information from various tables.

3.2 MySQL:

	MySQL is a fast, easy-to-use RDBMS being used for many small and big businesses. MySQL is developed, marketed, and supported by MySQL AB, which is a Swedish company. MySQL is becoming so popular because of many good reasons:
* MySQL is released under an open-source license. So you have nothing to pay to use it.
* MySQL is a very powerful program in its own right. It handles a large subset of the functionality of the most expensive and powerful database packages.
* MySQL uses a standard form of the well-known SQL data language.
* MySQL works on many operating systems and with many languages including PHP, PERL, C, C++, JAVA, etc.
* MySQL works very quickly and works well even with large data sets.
* MySQL is very friendly to PHP, the most appreciated language for web development.
* MySQL supports large databases, up to 50 million rows or more in a table. The default file size limit for a table is 4GB, but you can increase this (if your operating system can handle it) to a theoretical limit of 8 million terabytes (TB).
* MySQL is customizable. The open-source GPL license allows programmers to modify the MySQL software to fit their own specific environments.

3.3. Features:

	MySQL is offered under two different editions: the open source MySQL Community Server and the proprietary Enterprise Server. MySQL Enterprise Server is differentiated by a series of proprietary extensions which install as server plugins, but otherwise shares the version numbering system and is built from the same code base.
Major features as available in MySQL 5.6:
* A broad subset of ANSI SQL 99, as well as extensions
* Cross-platform support
* Stored procedures, using a procedural language that closely adheres to SQL/PSM
* Triggers
* Cursors
* Updatable views
* Online DDL when using the InnoDB Storage Engine.
* Information schema
* Performance Schema that collects and aggregates statistics about server execution and query performance for monitoring purposes.
* A set of SQL Mode options to control runtime behavior, including a strict mode to better adhere to SQL standards.
* X/Open XA distributed transaction processing (DTP) support; two phase commit as part of this, using the default InnoDB storage engine
* Transactions with savepoints when using the default InnoDB Storage Engine. The NDB Cluster Storage Engine also supports transactions.
* ACID compliance when using InnoDB and NDB Cluster Storage Engines[64]
* SSL support
* Query caching
* Sub-SELECTs (i.e. nested SELECTs)
* Built-in replication support (i.e., master-master replication and master-slave replication) with one master per slave, many slaves per master. Multi-master replication is provided in MySQL Cluster, and multi-master support can be added to unclustered configurations using Galera Cluster.
* Full-text indexing and searching
* Embedded database library
* Unicode support
* Partitioned tables with pruning of partitions in optimizer
* Shared-nothing clustering through MySQL Cluster
* Multiple storage engines, allowing one to choose the one that is most effective for each table in the application.
* Native storage engines InnoDB, MyISAM, Merge, Memory (heap), Federated, Archive, CSV, Blackhole, NDB Cluster.
* Commit grouping, gathering multiple transactions from multiple connections together to increase the number of commits per second.

	The developers release minor updates of the MySQL Server approximately every two months. The sources can be obtained from MySQL's website or from MySQL's GitHub repository, both under the GPL license.

3.4. Connection to database with Java:

	The interface for accessing relational databases from Java is Java Database Connectivity (JDBC). Via JDBC you create a connection to the database, issue database queries and update as well as receive the results.

	JDBC provides an interface which allows you to perform SQL operations independently of the instance of the used database. To use JDBC, you require the database specific implementation of the JDBC driver.

3.4.5. MySQL JDBC driver:

To connect to MySQL from Java, you have to use the JDBC driver from MySQL. The MySQL JDBC driver is called MySQL Connector/J. You find the latest MySQL JDBC driver under the following URL: 

> http://dev.mysql.com/downloads/connector/j.







4.1. Struts:

	 Apache Struts 1 is an open-source web application framework for developing Java EE web applications. It uses and extends the Java Servlet API to encourage developers to adopt a model–view–controller (MVC) architecture. It was originally created by Craig McClanahan and donated to the Apache Foundation in May, 2000. Formerly located under the Apache Jakarta Project and known as Jakarta Struts, it became a top-level Apache project in 2005.

	The WebWork framework spun off from Apache Struts aiming to offer enhancements and refinements while retaining the same general architecture of the original Struts framework. However, it was announced in December 2005 that Struts would re-merge with WebWork. WebWork 2.2 has been adopted as Apache Struts 2, which reached its first full release in February 2007.

4.2 Design goals and overview:

	In a standard Java EE web application, the client will typically call to the server via a web form. The information is then either handed over to a Java Servlet which interacts with a database and produces an HTML-formatted response, or it is given to a JavaServer Pages (JSP) document that intermingles HTML and Java code to achieve the same result. Both approaches are often considered inadequate for large projects because they mix application logic with presentation and make maintenance difficult.

	The goal of Struts is to separate the model (application logic that interacts with a database) from the view (HTML pages presented to the client) and the controller (instance that passes information between view and model). Struts provides the controller (a servlet known as ActionServlet) and facilitates the writing of templates for the view or presentation layer (typically in JSP, but XML/XSLT and Velocity are also supported). The web application programmer is responsible for writing the model code, and for creating a central configuration file struts-config.xml that binds together model, view, and controller.

	Requests from the client are sent to the controller in the form of "Actions" defined in the configuration file; if the controller receives such a request it calls the corresponding Action class that interacts with the application-specific model code. The model code returns an "ActionForward", a string telling the controller what output page to send to the client. Information is passed between model and view in the form of special JavaBeans. A powerful custom tag library allows it from the presentation layer to read and write the content of these beans without the need for any embedded Java code.

	Struts is categorized as a Model 2 request-based web application framework

	Struts also supports internationalization by web forms, and includes a template mechanism called "Tiles" that (for instance) allows the presentation layer to be composed from independent header, footer, menu navigation and content components.



5.1 jQuery:

	jQuery is not a language, but it is a well written JavaScript code. As quoted on official jQuery website, "it is a fast and concise JavaScript Library that simplifies HTML document traversing, event handling, animating, and Ajax interactions for rapid web development."

	In order to work with jQuery, you should be aware of the basics of JavaScript, HTML and CSS.It was  released in January 2006 at BarCamp NYC by John Resig.

5.2 Why jQuery?

	jQuery is very compact and well written JavaScript code that increases the productivity of the developer by enabling them to achieve critical UI functionality by writing very small amount of code.

* It helps to improve the performance of the application
* It helps to develop most browser compatible web page
* It helps to implement UI related critical functionality without writing hundreds of lines of codes
* It is fast
* It is extensible – jQuery can be extended to implement customized behavior
* Other advantages of jQuery are:
* No need to learn fresh new syntaxes to use jQuery, knowing simple JavaScript syntax is enough
* Simple and cleaner code, no need to write several lines of codes to achieve complex functionality

5.3 How to Use jQuery?

	jQuery usually comes as a single JavaScript file containing everything comes out of the box with jQuery. It can be included within a web page using the following mark-up:

	To Load Local jQuery File

> 	<script type="text/javascript" src="jQuery-1.4.1-min.js"></script>

	Ideally, this markup is kept in under <head></head> tag of your web page, however you are free to keep anywhere you want. In summary, there should not be more than one <script> tag with jQuery file reference in the source code of the rendered web page in the browser.

***
