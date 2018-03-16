**Steps for inserting the data and searching the data from mongodb using nodejs**

1. Create a Node JS application
2. Go to the path where the application is created through the node js terminal
3. Install all the dependencies modules to connect the Mongo Database

**Creating MLab Account**

4. Create an Mlab account and verify the email address
5. Now create and register a new database name. I have created "aseproject" as my data base
6. Then create a collection and register the Database user by giving the username and password
7. Now enable the data api in Mlab account from the account profile using Enable data access API
8. Now we can get the URL from Mlab account to connect to the Mongo database from any third party applications.

**Inserting Data into Mongo DB**

9. Create a JS file for inserting the data into Mongo DB in the Node JS application
10. Create a mongo client to connect the mongo db using the url created
11. Define all the parameters to insert the data into the Mongo Database like class id, first name,last name, phone no, email, address,city,state.
12. Using the database collection and database name insert each data into Mongo DB
13. Now print the data inserted into the console if the insertion is success

**Searching Data  from Mongo DB**

14. Create a JS file to search the data from Mongo DB
15. Create a mongo client to connect the mongo db using the url created
16. Using the Mongo DB collections and database search the data from database using the find function 
17. Give the phone number as the search parameter in the find function to get the data from Mongo
18. Now iterate the document from Mongo and print the details like first name,last name,phoneno, email, class id,state and city in the console.

**Screenshots**

![Insert Data](https://raw.githubusercontent.com/sharathk91/ASE-ICP-Spring-2018/master/ICP%209/Documentation/4.png)

![Inserted data into Mongo](https://raw.githubusercontent.com/sharathk91/ASE-ICP-Spring-2018/master/ICP%209/Documentation/1.png)

![Inserted 2nd document](https://raw.githubusercontent.com/sharathk91/ASE-ICP-Spring-2018/master/ICP%209/Documentation/2.png)

![Searched Data from mongo db](https://raw.githubusercontent.com/sharathk91/ASE-ICP-Spring-2018/master/ICP%209/Documentation/3.png)