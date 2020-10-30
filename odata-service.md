Before we go to the hand-on tutorial of creating an Odata service, let's go through Odata and SAP Netweaver Gateway quickly.

Odata is an open standard that connects with SAP using the HTTP protocol, and SAP Netweaver Gateway is a technology that connects devices, platforms to SAP using Odata service. For more detailed definition or notion of those things, you can click [here](https://sapyard.com/odata-and-sap-netweaver-gateway-part-i-introduction/).

Once we log into the SAP S4 system, use Tcode SEGW (gateway service builder) to build a service. And I'll just skip the tiresome method of creation
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/SEGW.png)
Click on the button above, and fill the information needed below
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/SEGW-createproject.jpg)
Now we can see three subfolders in our data model, please take note the Entity Type is our own structure, Entity Set is an internal table. But now they are all empty, so let's right click on the "Data Model" file, and then choose Import->DDIC Structure
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/DDIC1.jpg)
Choose the attributes which we want to include in our structure
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/DDIC2.jpg)
Now we can define the key
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/DDIC3.jpg)
 
