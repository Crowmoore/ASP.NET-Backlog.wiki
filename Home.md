# ASP.NET Backlog

## What is Backlog?

Backlog is a service that helps users keep track of their games. It offers a simple (and hopefully intuitive) user interface based on Material Design. The MySQL database is provided by AWS RDS service and the application is running on AWS Elastic Beanstalk environment. This application is based on my [WPF Backlog application](https://github.com/Crowmoore/WPF-Backlog) and it is written in ASP.NET as a part of ASP.NET Programming -course at JAMK University of Applied Sciences.

## Creator

I, Joel Kortelainen, am a 3rd year software engineering student at JAMK.

## How to access Backlog?

Head over to http://backlog.joel.kortelainen.pro/ and register. That's it! You can now start adding games to the database. I'm not sure how long I'll keep the service up, it really depends on what the monthly cost ends up being.

## Features

### Implemented

* Registering system
* MySQL database as a data storage
* Full CRUD system for data managing
* Data filtering; filter results by title, genre or completion status.
* Data pagination
* AWS hosting

### Not implemented

* Email verification
* Game progression statistics

## Tools and technologies

* Microsoft Visual Studio Community 2015
* .NET Framework 4.6
* jQuery 2.1.1
* Materialize.js 0.97.8
* Materialize.css 0.97.8
* GIMP 2 for graphical assets
* AWS RDS MySQL database
* AWS Elastic Beanstalk
* AWS EC2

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

## Amazon Web Services

As mentioned in the opening paragraph, the application runs on 64bit Windows Server 2012 running IIS 8.5, provided by Amazon Elastic Beanstalk. It it hosted on Amazon Elastic Compute Cloud (EC2) instance under my personal domain. The MySQL database is provided by Amazon Relation Database Service (RDS). The database was previously running on JAMK's internal  Labranet, but since Labranet is inaccessible from outside sources I decided to migrate the database to RDS.  
It took some time to learn the AWS ropes and set up everything correctly, around 12 hours I think. But in the end it was definitely worth it.

## Security

### Account

Username must be between 1-10 characters long and cannot include any special character.  
Password must be between 6-20 characters long and also cannot include any special character.    

Passwords are hashed via SHA1 cryptographic hashing function. A separate hash is generated on registeration for account verification, but sadly I didn't have enough time to implement the verification email system.  

The validity of the email address is being checked via regular expression, so it just verifies that the email is in correct form instead of checking that it actually exists.

### Navigation

When the user logs in, their username is stored in a session variable. On each page of the application where user specific data is being handled, the username is being checked and the user is automatically redirected to the login screen if needed. In order to correctly end the session, user needs to click the sign out button.

### Database

Database queries are made with prepared statements in order to ensure the safety of the database. When editing the entries, the data of each entry is stored in an application variable and nothing gets passed via URL variables.

## Error handling

Any possible errors and other information that might be relevant to the user gets thrown to the UI layer and is displayed in a highly visible section of the page. This information includes e.g. game was added/deleted from the database and database connection cannot be established.

## Classes

There are only 3 custom classes in this project

### Database.cs

This class, as the name suggests, handles the all the database related stuff. Possible errors are thrown to the UI layer and displayed to the user. 

### Validator.cs

Validator class validates the user inputs when registering. It checks the sanity of the username, password and the email address. The registering only happens when the validator returns true for all three sections.

### Registeration.cs

The registeriation class gets called after the submitted information passes the validation. This class generates the verification hash and calls the database class to add a new user.

## Development time

|Topic | Time (hours) |
|------|--------------|
|Project setup, login & register views | 3 |
|Material design, login & register logics | 5 |
|Main view with dummy data | 5 |
|Database controls | 3 |
|Figuring out a nice way to edit data | 10 |
|Search functionality | 3 |
|Resolving VS designer file corruption | 3 |
|Implement data editing | 2 |
|Learning and implementing AWS publishing | 10 |
|Setup and migrate database to AWS | 5 |
|Pagination | 1 |
|Final touches and fixes | 3 |
|Total | 53 |

## Final words

I'm fairly happy of how the project ended up. Of course in order for this to be an actual service, there are still features that need implementing e.g. email verification system, ability to recover lost password and change the password. Also a proper mobile support would have been nice. The application currently works on mobile but it is definitely not a very user friendly experience.  

I'm happy about the visual look of the application. What I really wanted to do, was to include the data editing within the game cards but after a few hours of prototyping I just couldn't get it to work nicely.  
Another thing worth mentioning is the Amazon hosting. It took some time to figure out, but in the end it paid off. Being able to publish straight from the IDE and have the application up and running within minutes is pretty nice.  

One thing that requires further study is binding data to dynamically created elements and reading it. It works on some occasions but I had a few situations where I just couldn't figure it out.  

Overall the application has a few hits and a few misses. Around 20 hours more work and the features I mentioned could be implemented. My rating is 3/5 on an amateur scale.
