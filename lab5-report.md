# lab5
## Students Information
Tiancheng Xie , ID:25

Chen Sun    ,   ID:23
## Goal
### 1.Create your own firebase account enable authentication using email and password 

![my](https://github.com/scvnq/demo1/blob/master/L5/Screen%20Shot%202019-03-01%20at%202.03.47%20PM.png)

### 2. PluginUse at least one Cordova plugin related to your project

Plugins：LocalNotification

Adding Plugin(localnotification):  ionic cordovaplugin  add cordova-plugin-local-notification6.

ionic cordovaplugin add cordova-plugin-local-notification

npm install @ionic-native/local-notifications

Add it successfully

![](https://github.com/scvnq/demo1/blob/master/L5/Screen%20Shot%202019-03-01%20at%209.04.49%20PM.png)


### 3. Save the results obtained from the step -2 into any of the cloud services like firebase Real Time Database/storage to the user’s respective account such that when he login again it should display the previously stored data.

This is LocalNotification-home.ts

![](https://github.com/scvnq/demo1/blob/master/L5/Screen%20Shot%202019-03-01%20at%208.49.27%20PM.png)

This is LocalNotification-home.html

![](https://github.com/scvnq/demo1/blob/master/L5/Screen%20Shot%202019-03-01%20at%208.52.53%20PM.png)


### 4.Deploy the application to Web/Android/Ionic
We use ionic&angular completed this app. It can work on the website and we  generate it into an apk file.It also can work on android. 

WEBSITE:login&register
register:
![](https://github.com/scvnq/demo1/blob/master/L5/Screen%20Shot%202019-03-01%20at%202.09.13%20PM.png)
login successful:
![](https://github.com/scvnq/demo1/blob/master/L5/Screen%20Shot%202019-03-01%20at%202.12.59%20PM.png)
User information is stored in firebase
![](https://github.com/scvnq/demo1/blob/master/L5/Screen%20Shot%202019-03-01%20at%202.17.08%20PM.png)

Android:

This page can be seen when the user successfully logs in with the Android phone

![](https://github.com/scvnq/demo1/blob/master/L5/WechatIMG355.jpeg)

Click notification button, the data will storage in the user's firebase account. when I login again it should display the previously stored data
![](https://github.com/scvnq/demo1/blob/master/L5/WechatIMG356.jpeg)
### Additional points: If you use another authentication than email/password
Add login with Google mailbox authentication
npm install @ionic-native/GooglePlus
![](https://github.com/scvnq/demo1/blob/master/L5/Screen%20Shot%202019-03-01%20at%209.42.51%20PM.png)
![](https://github.com/scvnq/demo1/blob/master/L5/Screen%20Shot%202019-03-01%20at%209.41.33%20PM.png)
The page display：
![](https://github.com/scvnq/demo1/blob/master/L5/Screen%20Shot%202019-03-01%20at%202.19.03%20PM.png)
Then in the firebase，we can see the user information with Google mailbox
![](https://github.com/scvnq/demo1/blob/master/L5/Screen%20Shot%202019-03-01%20at%202.20.15%20PM.png)

## Conclusion

We installed all the requirements, but there are still many incompatibility problem with OS system. So, some of our features are displayed in the android emulator.With the efforts of my partner and I, we completed  the lab.