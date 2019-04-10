# Lab9 Report
##  Students Information
Tiancheng Xie , ID:25

Chen Sun , ID:23

##  Goal:
•Create aLogin PageUsing PUG Template Engine.

•On Click of login button display details of user by retrieving from Cookie in NodeJS. 

•Load CSS files using express.static() method. 

1.Installing Pug 

npm install pug --save

To set pug as template engine.
![](https://github.com/scvnq/demo1/blob/master/L9/Screen%20Shot%202019-04-09%20at%208.13.57%20PM.png)

use Pug -Template Engine -Syntax  to create page
![](https://github.com/scvnq/demo1/blob/master/L9/Screen%20Shot%202019-04-09%20at%208.16.50%20PM.png)

This is the HTML page that we get
![](https://github.com/scvnq/demo1/blob/master/L9/Screen%20Shot%202019-04-09%20at%208.17.18%20PM.png)
Create a directory named“public”and store the CSS files in it.

![](https://github.com/scvnq/demo1/blob/master/L9/Screen%20Shot%202019-04-09%20at%208.33.58%20PM.png)

CSS file can be accessed by this code：
![](https://github.com/scvnq/demo1/blob/master/L9/Screen%20Shot%202019-04-09%20at%208.23.37%20PM.png)

Install cookie parser middleware by npm install --save cookie-parser

Add these into index.js
![](https://github.com/scvnq/demo1/blob/master/L9/Screen%20Shot%202019-04-09%20at%208.26.42%20PM.png)

##  Result:
Login.page

![](https://github.com/scvnq/demo1/blob/master/L9/Screen%20Shot%202019-04-09%20at%208.27.42%20PM.png)

jump to home.page
![](https://github.com/scvnq/demo1/blob/master/L9/Screen%20Shot%202019-04-09%20at%208.27.49%20PM.png)

cookie
![](https://github.com/scvnq/demo1/blob/master/L9/Screen%20Shot%202019-04-09%20at%208.28.35%20PM.png)

## Conclusion:
The pug template engine is flexible and interesting for converting templates into HTML files. It is worth learning and studying.