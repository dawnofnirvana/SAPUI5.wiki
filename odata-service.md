Before we go to the hand-on tutorial of creating an Odata service, let's go through Odata and SAP Netweaver Gateway quickly.

Odata is an open standard that connects with SAP using the HTTP protocol, and SAP Netweaver Gateway is a technology that connects devices, platforms to SAP using Odata service. For more detailed definition or notion of those things, you can click [here](https://sapyard.com/odata-and-sap-netweaver-gateway-part-i-introduction/).

Once we log into the SAP S4 system, use Tcode SEGW (gateway service builder) to build a service. And I'll just skip the tiresome method of creation
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/SEGW.png)
Click on the button above, and fill the information needed below<br/>
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/SEGW-createproject.jpg)
<br/>
Now we can see three subfolders in our data model, please take note the Entity Type is our own structure, Entity Set is an internal table. But now they are all empty, so let's right click on the "Data Model" file, and then choose Import->DDIC Structure<br/>
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/DDIC1.jpg)<br/>
Choose the attributes which we want to include in our structure<br/>
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/DDIC2.jpg)<br/>
Now we can define the key<br/>
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/DDIC3.jpg)<br/>
After we save it, we can open Service Implementation folder and the operations have been auto-generated. Now I assume we don't need any more entity, we can register this service, hit the button as below:
(pic)<br/>
And we'll see the success message. Since now we have implemented the service, we need to add it into catalog. <br/>
One good thing is that we don't need to maintain System Alias or to activate ICF nodes because there's someone already did this. On the other hand, our system has Embeded Deployment, therefore we can open "Service Maintainence" folder and click on GW_HUB, hit the "register" button and we are good now.
(pic)
Click on the "SAP Gateway Client" button or use t-code '/IWFND/GW_CLIENT' to test the service we just created.
(pic)
 
