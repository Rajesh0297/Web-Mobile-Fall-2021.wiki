# I had built a MEAN stack application for a library management system.
## I functionalities to add, amend, delete, and book details in this application. and even see all of the books that have been added.
# GitHub Repository

https://github.com/Rajesh0297/Web-Mobile-Fall-2021/tree/main/web/ICP7/source%20code


### To implement this task we have to use Data base. Here I have used Mango DB. 
**Database Connection to Mongo DB**

I installed MongoDB on our local PC, and we configured a storage location for the application's data using the code itself. To save the data, we used our locals. We also have the option of storing data in the cloud.

Link to Download Mango DB: https://www.mongodb.com/download-center/community 

We followed all of the steps to connect to the database after installation.
We need to enter the connection path that we used in our node after launching the MongoDB Compass (app.js).
After that, we clicked connect and could see the database and collections.
![](https://github.com/Rajesh0297/Web-Mobile-Fall-2021/blob/1368295cc8f8dafef444f067b7b3de2b924c05a5/web/ICP7/Screenshots/1.png)

**Node Js:**
It is a server-side programming language that provides a JavaScript runtime environment. It's a scripting language with a lot of capability. 
Node is used to connect to the database and takes each client's request one at a time, then sends the response to the client based on the path.
Because JavaScript is asynchronous and runs on a single thread, it sends data in chunks, and the user must wait for the entire data set to load and be presented.
![](https://github.com/Rajesh0297/Web-Mobile-Fall-2021/blob/1368295cc8f8dafef444f067b7b3de2b924c05a5/web/ICP7/Screenshots/2.png)
![](https://github.com/Rajesh0297/Web-Mobile-Fall-2021/blob/1368295cc8f8dafef444f067b7b3de2b924c05a5/web/ICP7/Screenshots/3.png)
**Angular**

Book entries are created by accepting all of the user's input and then using an API call to add the book's details to the database.
![](https://github.com/Rajesh0297/Web-Mobile-Fall-2021/blob/1368295cc8f8dafef444f067b7b3de2b924c05a5/web/ICP7/Screenshots/4.png)
![](https://github.com/Rajesh0297/Web-Mobile-Fall-2021/blob/1368295cc8f8dafef444f067b7b3de2b924c05a5/web/ICP7/Screenshots/5.png)
**EDIT:**
The book's details are retrieved using the ngOnInit() lifecycle method and displayed to the user. After that, the user can change the existing data and save the book's details to the database. The database is updated with new and updated values.
![](https://github.com/Rajesh0297/Web-Mobile-Fall-2021/blob/1368295cc8f8dafef444f067b7b3de2b924c05a5/web/ICP7/Screenshots/6.png)
![](https://github.com/Rajesh0297/Web-Mobile-Fall-2021/blob/1368295cc8f8dafef444f067b7b3de2b924c05a5/web/ICP7/Screenshots/7.png)
![](https://github.com/Rajesh0297/Web-Mobile-Fall-2021/blob/1368295cc8f8dafef444f067b7b3de2b924c05a5/web/ICP7/Screenshots/8.png)
**DELETING THE BOOK:** 
Books are removed by matching the parameters to an id that is retrieved from the URL. Only one book is removed because the id value is unique.
![](https://github.com/Rajesh0297/Web-Mobile-Fall-2021/blob/1368295cc8f8dafef444f067b7b3de2b924c05a5/web/ICP7/Screenshots/9.png)
![](https://github.com/Rajesh0297/Web-Mobile-Fall-2021/blob/1368295cc8f8dafef444f067b7b3de2b924c05a5/web/ICP7/Screenshots/10.png)
**OUTPUT**
![](https://github.com/Rajesh0297/Web-Mobile-Fall-2021/blob/1368295cc8f8dafef444f067b7b3de2b924c05a5/web/ICP7/Screenshots/11a.png)
![](https://github.com/Rajesh0297/Web-Mobile-Fall-2021/blob/1368295cc8f8dafef444f067b7b3de2b924c05a5/web/ICP7/Screenshots/12.png)
![](https://github.com/Rajesh0297/Web-Mobile-Fall-2021/blob/1368295cc8f8dafef444f067b7b3de2b924c05a5/web/ICP7/Screenshots/13.png)
![](https://github.com/Rajesh0297/Web-Mobile-Fall-2021/blob/1368295cc8f8dafef444f067b7b3de2b924c05a5/web/ICP7/Screenshots/14.png)
![](https://github.com/Rajesh0297/Web-Mobile-Fall-2021/blob/1368295cc8f8dafef444f067b7b3de2b924c05a5/web/ICP7/Screenshots/15a.png)
![](https://github.com/Rajesh0297/Web-Mobile-Fall-2021/blob/1368295cc8f8dafef444f067b7b3de2b924c05a5/web/ICP7/Screenshots/16.png)
![](https://github.com/Rajesh0297/Web-Mobile-Fall-2021/blob/1368295cc8f8dafef444f067b7b3de2b924c05a5/web/ICP7/Screenshots/17.png)
![](https://github.com/Rajesh0297/Web-Mobile-Fall-2021/blob/1368295cc8f8dafef444f067b7b3de2b924c05a5/web/ICP7/Screenshots/18.png)
![](https://github.com/Rajesh0297/Web-Mobile-Fall-2021/blob/1368295cc8f8dafef444f067b7b3de2b924c05a5/web/ICP7/Screenshots/19.png)
![](https://github.com/Rajesh0297/Web-Mobile-Fall-2021/blob/1368295cc8f8dafef444f067b7b3de2b924c05a5/web/ICP7/Screenshots/20.png)
![](https://github.com/Rajesh0297/Web-Mobile-Fall-2021/blob/1368295cc8f8dafef444f067b7b3de2b924c05a5/web/ICP7/Screenshots/21.png)
![](https://github.com/Rajesh0297/Web-Mobile-Fall-2021/blob/1368295cc8f8dafef444f067b7b3de2b924c05a5/web/ICP7/Screenshots/22.png)
![](https://github.com/Rajesh0297/Web-Mobile-Fall-2021/blob/1368295cc8f8dafef444f067b7b3de2b924c05a5/web/ICP7/Screenshots/23.png)
![](https://github.com/Rajesh0297/Web-Mobile-Fall-2021/blob/1368295cc8f8dafef444f067b7b3de2b924c05a5/web/ICP7/Screenshots/24%20(1).png)
![](https://github.com/Rajesh0297/Web-Mobile-Fall-2021/blob/1368295cc8f8dafef444f067b7b3de2b924c05a5/web/ICP7/Screenshots/25.png)
![](https://github.com/Rajesh0297/Web-Mobile-Fall-2021/blob/1368295cc8f8dafef444f067b7b3de2b924c05a5/web/ICP7/Screenshots/26.png)
![](https://github.com/Rajesh0297/Web-Mobile-Fall-2021/blob/1368295cc8f8dafef444f067b7b3de2b924c05a5/web/ICP7/Screenshots/27.png)