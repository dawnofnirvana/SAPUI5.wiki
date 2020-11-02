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
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/runtime-creation%20.jpg)<br/>
And we'll see the success message. Since now we have implemented the service, we need to add it to catalog. <br/>
One good thing is that we don't need to maintain System Alias because there's someone already did this( We can register it under S4FIN and activate the ICF node). On the other hand, our system has Embedded Deployment, therefore we can open "Service Maintainence" folder and click on S4GATEWAY, hit the "register" button and we are good now.
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/register-service.jpg)<br/>
Click on the "SAP Gateway Client" button or use t-code '/IWFND/GW_CLIENT' to test the service we just created.
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/SAP-gateway-client.jpg)<br/>
In the above image, our URI  had format XML, but I changed it to JSON and then executed it so the result was telling. And the "metadata" in our URI means the structure and properties of the whole skeleton, here it showed the entity we created. However getting the entityset is not yet implemented, so let's go back to the service builder, and right click on the Service Implemention->POHeaderSet->GetEntitySet(Query), choose "go to ABAP workbench", then right click on Methods->Inherited Methods->POHEADERSET_GET_ENTITYSET, choose "Redfine". And here's where our ABAPers' working on the logical part to manipulate the data. We write code like below, then save and activate it.<br/>
```   SELECT * UP TO 10 ROWS FROM ekko INTO CORRESPONDING FIELDS OF TABLE et_entityset. ```<br/><br/>
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/redefination.jpg)
Go back to the gateway client, execute URI request as below, then we can see the result of top 10 entries by our customized function.<br/>
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/get-poheaderset.jpg)

So till now we have learned the simplest way to create a simple demo Odata service and how to register and test it, at next chapter I'll show how to write complex code for query.
