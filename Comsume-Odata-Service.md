In previous chapters, we learned how to create our Odata service involving CRUD and how to test it on gateway client, so let's move back to WEB IDE to consume our Odata service.<br/>
The good news is we don't need to know much Javascript and XML if we just develop a simple application, like displaying the data we get directly from Odata service, because the WEB IDE provides us with layout editor by which we can simply drag and drop elements. But I still recommend those who will be developing front-end to learn some front-end skills so that you can develop some complexity and more features.<br/>
I don't expect everybody to be skilled at Javascript or other front-end skillsets, therefore I'll teach you how to create a simple app with ABAP knowledge only.<br/>

# Create the Project
In the [first chapter](https://github.com/dawnofnirvana/SAPUI5/wiki/installation), we have SAP WEB IDE installed on our computers, let's run the server by clicking on the orion.exe, and go to the port we are listening. Log into WEB IDE link and create a new project from template.
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/project-creation.jpg)
Choose SAPUI5Application template,
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/choose-template.jpg)
Name our app
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/app-name.jpg)
Name the initial page
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/initview-name.jpg)
We would be able to see the file structure like this which follows MVC architecture. 
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/MVCfolder.jpg)
# Add data source and data model
Now let add the data source at first, check the 'manifest.json' file, look at the bottom, you can change the editor here. And click the data source tab  at the top
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/manifest-file.jpg)
Click on the + 
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/data-source.jpg)
Choose our S4FIN system which we configured as our destination, then the system will ask for your credential. Type our username and password.
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/odata-service-login.jpg)
Scroll down and find the Odata service created in the previous chapter, and then click on next
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/choose-odata-service.jpg)
After we add the Odata service, now go to models tab to create the model, click on the button 
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/add-model.jpg)
Select the data source from Odata service, we set it as the default model because we have only this one model for this demo app.
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/select-datasource.jpg)
# Create the front page
We've finished setting up our data model, it's time to create our first page. Go to the 'view' folder we can see our init view here, right click on the view, choose 'open with', we can see two ways of opening it, hit "layout editor".
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/opne-initview.jpg)
Drag the list from the left panel to the view area, the list saves 3 lines of items by default, we want to make it dynamic, so delete the last two lines( right click on each line and choose delete)
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/drag-list.jpg)
One thing worth mentioning is the 'Outline' tab at the left panel depicts the hierarchy of this view. 
# Bind the data model to the view
Look at the right side of this view, we can see two sections: "properties" and "events". Under "properties" we can see the data set is not defined, select the data model from dropbox or click on the chain icon so we can bind the data model to the view then choose POHeaderSet and click ok
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/view-binddata.png)
Now POHeaderSet is bound to this view, all its elements can be used in this view. Let's click on the List, then click on the chain icons of title and description, we can now bind the attributes of POHeaderSet to these fields.
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/bind-elements.jpg)
For some components, they have icons as their attributes. Just like the list here, we can click on the dialog box icon at Icon to pick our favorite icon. But we are just displaying PO header info here, we actually don't need the icon, so delete the icon text in the input field.<br/>
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/edit-icon.jpg)<br/>
Now try to run the app we can see the output like below:
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/firstpage.jpg)
It shows only one record, but remember we could see ten records in SAP system right? That's just one disadvantage of this platform, sometimes the code doesn't change per layout change, so we may need to check our code. Let right click on webapp->view->View1.view1.xml, open with->code editor. Let's add code 
```
items="{/POHeaderSet}"
``` 
at the following position to configure items iteration
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/view-codelayout.jpg)
Let's run again and we can see the output as below:
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/adjustedpage.jpg)

Now we've finished creating our first sample page, in the next chapter I'll show you how to realize router and routing.