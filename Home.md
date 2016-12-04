# ASP.NET Backlog

## What is Backlog?

Backlog is a service that helps users keep track of their games. It offers a simple (and hopefully intuitive) user interface based on Material Design. The MySQL database is provided by AWS RDS service and the application is running on AWS Elastic Beanstalk environment. This application is based on my [WPF Backlog application](https://github.com/Crowmoore/WPF-Backlog) and it is written in ASP.NET as a part of ASP.NET Programming -course at JAMK University of Applied Sciences.

## Creator

I, Joel Kortelainen, am a 3rd year software engineering student at JAMK.

## How to access Backlog?

Head over to http://backlog.joel.kortelainen.pro/ and register. That's it! You can now start adding games to the database. I'm not sure how long I'll keep the service up, it really depends on what the monthly cost ends up being.

## Features

* Registering system
* MySQL database as a data storage
* Full CRUD system for data managing
* Data filtering; filter results by title, genre or completion status.
* Data pagination

## Database

![database](http://i.imgur.com/oXIU5c4.png)

## Screenshots

This is the main view of the application  
![main](http://i.imgur.com/UaEnFPf.jpg)  

Add a new game by clicking the + icon in the bottom right corner  
![add-new](http://i.imgur.com/XxxlSXG.png)  

This open a modal for inserting the game information  
![new](http://i.imgur.com/BTFicqC.png)  

Editing and deleting entries becomes available by clicking the top right of each game card  
![edit_delete](http://i.imgur.com/q6244YG.png)