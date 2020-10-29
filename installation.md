To start to develop SAP UI5 code, we need to meet the following prerequisites: Java\
Click [here](https://www.oracle.com/java/technologies/javase-downloads.html) to install Java Platform, Standard Edition Runtime Environment (JRE) Version 7 (at least version 1.7) or Version 8 in the 64-bit version and follow the installation instruction.\
If you are using a higher version of java(you can enter "java -version" in the command shell to check it), you shall add this in the orion.ini file:
>     -vm 
>      <C:\Program Files\Java\jdk1.8.0_101\bin>
>     -vmargs … 

Here we will be using WEB IDE to create SAP UI5 code, so go to [this page](https://tools.hana.ondemand.com/) to download WEB IDE.


And scroll down to the bottom, choose SAPUI5\
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/1603910591.jpg)




Then we need to choose the corresponding version to download\
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/sapui5-download.jpg)

After we get the ZIP file, we extract it to somewhere, I just extracted it to the root of the C drive. And then let's go to the directory, we'll see the file structure as below:
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/WEBIDE-folder.jpg)
If we open the orion.ini file, we can configure the port and host we want to listen to\
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/orioninit.jpg)
Then open the browser and go to the port which we are listening to, like "http://host:port/webide/index.html". And now we need an account to log in\
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/WEBIDE-login.jpg)

After you create your account, you should be able to log in and see the following page:
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/dashboard.jpg)
Now since we have WEB IDE installed on our computer, let's move to the next chapter:[how to create our Odata Service for SAP UI5]()