# Lab8

## Students Information

Tiancheng Xie , ID:25

Chen Sun , ID:23

## Goal:

### Perform User Authentication with Email and Password using JWT token. 

Home.html
![](https://github.com/scvnq/demo1/blob/master/lab8/L8_img/Screen%20Shot%202019-03-22%20at%208.31.13%20PM.png)

Create the jwt token：
![](https://github.com/scvnq/demo1/blob/master/lab8/L8_img/Screen%20Shot%202019-03-22%20at%208.38.33%20PM.png)

Check header or url parameters or post parameters for token,then decode the token.If token has decoded .next call next() so that respective route is called.
![](https://github.com/scvnq/demo1/blob/master/lab8/L8_img/Screen%20Shot%202019-03-22%20at%208.42.34%20PM.png)

### Result:
Home page:
![](https://github.com/scvnq/demo1/blob/master/lab8/L8_img/Screen%20Shot%202019-03-22%20at%206.01.42%20PM.png)

On click of button validate the token and return the payload. 
![](https://github.com/scvnq/demo1/blob/master/lab8/L8_img/Screen%20Shot%202019-03-22%20at%206.01.24%20PM.png)

### Conclusion：
 Through experiments, I think JWT is very simple in composition and occupies very few bytes, so it is very convenient for transmission