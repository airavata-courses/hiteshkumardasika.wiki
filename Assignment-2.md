# airavata-assignment2
The app is live on <h3>129.114.104.33<h3><br/>
![Description](https://github.com/airavata-courses/hiteshkumardasika/blob/Assignment_2/Assignment_2.png)<br/>

**To checkout the Assignment 2 Codebase, Please go to Assignment_2 branch.**<br/><br/>

The project has a jenkinsfile in the master branch. Before using that file, jenkins needs to have a slave configured which should have java and docker installed in it<br/><br/>
Steps which are not yet implemented is automate the launch of slave instances and proceeding through jenkins which is ideally a CI/CD<br/>
The project contains three micro services written in Java,Python and Go respectively.
<h2>Pre-requisite</h2>

Install go

Install Java

Install Docker

<code>docker run --name mysql-cont --net="host" -p 3306 -e MYSQL_ROOT_PASSWORD=root -d mysql:5.5</code><br/>

<code>docker run -d --hostname my-rabbit --name some-rabbit --net="host" -p 5672 -p 15672 rabbitmq:3-management</code>

<h1> Micro-Service One: JAVA </h1>
<br/>
<p> Go to microservice_one directory. Execute the run_msone.sh using the command <br/>
 <code>cd microserviceone</code><br/>
 <code> bash run_msone.sh</code>

<h1>Micro-service Two: Python</h1>

This microservice is a flask-mysql application. It is located in microservice_two directory.<br/>
 <code>cd microservice_two</code><br/>

 <code> bash run_mstwo.sh</code>

<h1>Micro-service Three: Go </h1>

This microservice is in go language. It is located in microservice_three directory

 <code>cd microservice_three</code><br/>
 <code> bash run_msthree.sh</code>

<h1> API GATEWAY</h1>
<code>cd api_gateway</code><br/>
<code>bash run_gateway.sh</code><br/>
<h1>Accessing the UI</h1>

Open INDEX.html. It has links to register and login. Register first and then it is redirected to login.

Enter the username and password to login and now it is redirected to todo.html

It has a textbox to enter the todo and store it in the server.

