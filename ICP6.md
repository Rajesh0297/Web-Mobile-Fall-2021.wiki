Introduction to routers, services, HTTP, and RESTful APIs in Angular. We will be using 2 APIs called Foursquare and EDAMAM in our application.
* Foursquare API
* Sign-up an account to use API (https://foursquare.com/developers/apps) 
* EDAMAM API
* Sign-up an account to use API (https://developer.edamam.com/edamam-docs-recipe-api)
* Use Recipe Search API
* To run application, navigate through source folder in command prompt and run ng-serve
* Application will open browser to http://localhost:4200/ where you can view page

# Task 1 & 2

* Create an application in Angular which displays nearby restaurants
* Create an application in Angular which displays recipes

# Git Hub Repository
https://github.com/Rajesh0297/Web-mobile-Fall-2021/tree/main/web/ICP6/SOURCECODE
## Screenshots

### Home Page View
![](https://github.com/Rajesh0297/Web-mobile-Fall-2021/blob/d00e39c3ba8a2a9417919e2a8c66a72954eb831c/web/ICP6/screenshots/1.png)

Logic used for find geographical location of the user. Here I have used ngOnInit() function to get latitude and longitude of the user.
![](https://github.com/Rajesh0297/Web-Mobile-Fall-2021/blob/2a6dd03f835e059dc9cd93291e5e0952259b0b1d/web/ICP6/screenshots/13.png)
## Recipe Search page where you can enter the recipe and place to view it's content
## Execution steps when we click on go button
![](https://github.com/Rajesh0297/Web-Mobile-Fall-2021/blob/a76a953101ab64ef0c2a3bd01f8bd084a4e7c651/web/ICP6/screenshots/14.png)
### When user clicked on GO it call's to getVenus() function. Here,
1. It validates whether the user is an authorized user or not. If yes it goes inside the logic.
2. If recipe value is not NULL then it execute the logic to get the list of recipes. In this logic i have used for loop and hits to store the results. 
![](https://github.com/Rajesh0297/Web-Mobile-Fall-2021/blob/2a6dd03f835e059dc9cd93291e5e0952259b0b1d/web/ICP6/screenshots/12.png)
### Search without giving any specific place gives result of recipes only
![](https://github.com/Rajesh0297/Web-Mobile-Fall-2021/blob/a76a953101ab64ef0c2a3bd01f8bd084a4e7c651/web/ICP6/screenshots/2.png)
### Recipes include name, serving, calories, diet type, and list of ingredients
![](https://github.com/Rajesh0297/Web-Mobile-Fall-2021/blob/a76a953101ab64ef0c2a3bd01f8bd084a4e7c651/web/ICP6/screenshots/3.png)
![](https://github.com/Rajesh0297/Web-Mobile-Fall-2021/blob/a76a953101ab64ef0c2a3bd01f8bd084a4e7c651/web/ICP6/screenshots/4.png)
### Search for recipe along with location gives you results of recipes and restaurants where you can dine-in.
![](https://github.com/Rajesh0297/Web-Mobile-Fall-2021/blob/a76a953101ab64ef0c2a3bd01f8bd084a4e7c651/web/ICP6/screenshots/5.png)
### If you click on map icon, you will be given direction to that location
![](https://github.com/Rajesh0297/Web-Mobile-Fall-2021/blob/a76a953101ab64ef0c2a3bd01f8bd084a4e7c651/web/ICP6/screenshots/6.png)


