In the previous chapters, we've learned how to create Odata service and how to consume it at the front end, now we'll be talking about router and routing-- navigating from one view to another.

Now let's create the second view, right click on webapp->new->SAP UI5 view, here I named it PODetail, just leave it there for now.
(pic)
Do the same step to create a root view, here I'll just call it root.
Let's move to manifest.json, open it with descriptor editor, and open Routing tab, we need to config as below:
(pic)
The View Path should be {App name}+'.view', and the control Id is the App id of our root view.
(pic)
Then go back to the Routing tab, scroll down to the bottom at the "Manage targets" section, click on the add button, give it a name and then you can edit attributes of this target at the right area. Remember we have the root view at level 1 right? But we are not putting anything in the root view, because the root view is just a container of the other views. <br/>
This means we can just put the po header view at level 1 so that the header view will be on top of root view.
(pic)
Repeat the step to create the second target for po detail view but set it level as 2.<br/>
Move to the "Routes" section, click on the higher add button we can add one more route, and then give it a name and click on the button at tail to assign a target to this route. Repeat to add two routes.
(pic)
Then open the code editor, make the root view as our root.view
(pic)
At Routing section, add one code as below:<br/>
```
"routerClass": "sap.m.routing.Router"
```
(pic)
Scroll down, here the platform is always wrong with our route and target, so we must pay attention and adjust them manually as below:
(pic)
Then go to Component.js to initialize our router by adding the following code:
```
this.getRouter().initialize();
```
(pic)