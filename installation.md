To start to develop SAP UI5 code, we need to meet the following prerequisites: Java

Here we will be using WEB IDE to create SAP UI5 code, so go to [this page](https://tools.hana.ondemand.com/) to download WEB IDE.


And scroll down to the bottom, choose SAPUI5
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/1603910591.jpg)


Then we need to choose the corresponding version to download
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/sapui5-download.jpg)

After we get the ZIP file, we extract it to somewhere, I just extracted it to the root of C drive. And then let's go to the directory, we'll see the file structure as below:
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/WEBIDE-folder.jpg)
If we open the orion.ini file, we can configure the port and host we want to listen to
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/orioninit.jpg)
Then open browser and go to the 


The standard workflow would be to:
.Create the [Business Data Model](https://github.com/dawnofnirvana/Bonita_Project-SAPRequest-/wiki/Business-Data-and-Modeling)
.Add business variables to the process definition
.Generate contracts based on business variables
.Generate Bonita forms based on contracts
.(create web interfaces, define user roles, create connectors)