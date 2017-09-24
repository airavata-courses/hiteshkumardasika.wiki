# airavata-assignment1

![Description](https://github.com/airavata-courses/hiteshkumardasika/blob/Assignment_2/Assignment_2.png)<br/>
**To checkout the Assignment 1 Codebase, Please go to Assignment_1 branch.**<br/><br/>
The project contains three micro services written in Java,Python and Go respectively.
<h2>Pre-requisite</h2>

Install go

Install Java

Install Docker

<code>docker run --name mysql-cont -p 3306:3306 -e MYSQL_ROOT_PASSWORD=root -d mysql:5.5</code>

<h1> Micro-Service One: JAVA </h1>
<br/>
<p> Go to microservice_one directory. Execute the run_msone.sh using the command <br/>
 <code> bash run_msone.sh</code>

The Microservice is a spring application. It is located in microservice_one directory.
<br/>
<code> docker run -it -p 5484:8080 --name app_new --link mysql-cont:db ms_one </code>

<h2>Micro-service Two: Python</h2>

This microservice is a flask-mysql application. It is located in microservice_two directory.<br/>
<code>cd microservice_two</code><br/>
<code>cd docker</code><br/>
<code>docker build -t ms2 . </code><br/>
<code>docker run -it -p 5001:5000 --name app_2 --link mysql-cont:db ms2</code>

<h3>Micro-service Three: Go </h3>

This microservice is in go language. It is located in microservice_three directory

 <code>cd microservice_three</code>
 
 <code>bash run_msthree.sh</code>

<h1> API GATEWAY </h1><br/>
<p>Go to api_gateway directory and execute the following command. <br/>
<code> bash run_gateway.sh </code>


<h1>Accessing the UI</h1>

Open INDEX.html. It has links to register and login. Register first and then it is redirected to login.

Enter the username and password to login and now it is redirected to todo.html

It has a textbox to enter the todo and store it in the server.<br/><br/>

A textbox displays the text that is entered. You can delete an item from the todoList.<br/>
Select the id from the textbox containing the list items. The first number displayed is the item ID.<br/>
Enter that id in the textbox and press the delete Item button. The item will be deleted

