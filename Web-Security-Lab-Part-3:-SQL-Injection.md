### Summary: Demonstrate how to test for SQL injection vulnerabilities

1. Go to SQL Injection 

![image](https://user-images.githubusercontent.com/113212665/218342976-b58bb2de-589c-4a25-b94f-a7763a906b4d.png)

### **Basic Injection**

_In order to exploit SQL injection vulnerabilities, we need to figure out how the query is built in order to inject our parameter in a situation that the query will remain true._

* Input a 1 into the User ID box

![image](https://user-images.githubusercontent.com/113212665/218343031-4ef0ffab-718f-4b94-b6a8-a0bf0ce68df4.png)

_ This means that this command is being executed in the database **SELECT First_Name,Surname FROM table WHERE**_ 

### **Testing for SQL Injection Vulnerabilities**

Test code **'=>** and **1=1#**

![image](https://user-images.githubusercontent.com/113212665/218343219-68156772-9a83-4f98-971b-fc8034c4867c.png)

* code '=> gives me a fatal error 

![image](https://user-images.githubusercontent.com/113212665/218343427-a9c079d7-33a4-45ef-ab65-831288339380.png)

Test code ' or 1=1# (when I did the code ' or 1=1# => it returned the same thing) 

![image](https://user-images.githubusercontent.com/113212665/218343491-f9156d2b-910f-48ba-9dab-b827232dbc82.png)

