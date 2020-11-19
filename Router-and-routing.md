In the previous chapters, we've learned how to create Odata service and how to consume it at the front end, now we'll be talking about router and routing-- navigating from one view to another.

Now let's create the second view, right click on webapp->new->SAP UI5 view, here I named it PODetail, just leave it there for now.
Do the same step to create a root view, here I'll just call it root.
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/root-viewID.jpg)
Let's move to manifest.json, open it with descriptor editor, and open Routing tab, we need to config as below:
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/routing-config.jpg)
The View Path should be {App name}+'.view', and the control Id is the App id of our root view.
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/config-routingtab.jpg)
Then go back to the Routing tab, scroll down to the bottom at the "Manage targets" section, click on the add button, give it a name and then you can edit attributes of this target at the right area. Remember we have the root view at level 1 right? But we are not putting anything in the root view, because the root view is just a container of the other views. <br/>
This means we can just put the po header view at level 1 so that the header view will be on top of root view.
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/add-targets.jpg)<br/>
Repeat the step to create the second target for po detail view but set it level as 2.<br/>
Move to the "Routes" section, click on the higher add button we can add one more route, and then give it a name and click on the button at tail to assign a target to this route. Repeat to add two routes.<br/>
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/config-routes.jpg)<br/>
Then open the code editor, make the root view as our root.view<br/>
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/manifest-rootview.jpg)<br/>
At Routing section, add one code as below:<br/>
```
"routerClass": "sap.m.routing.Router"
```
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/add-routerclass.jpg)<br/>
Scroll down, here the platform is always wrong with our route and target, so we must pay attention and adjust them manually as below:<br/>
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/check-route%26target.jpg)<br/>
Then go to Component.js to initialize our router by adding the following code:<br/>
```
this.getRouter().initialize();
```
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/init-router.jpg)<br/>
Go to PO detail page, open it with layout editor, drag and drop a VBox container( this enable vertical layout) and then some text fields in the VBox container( note: dragging is not user friendly, you may need to try sometimes to drop the text in the Vbox area)<br/>
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/vboxandtexts.png)<br/>

Then edit the text as below, any text in the curly brackets will be populated at runtime.<br/>
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/populate-text.png)<br/>
Now we need to configure the pattern at route, go back to manifest.json, and add following pattern:<br/>
```
POHeaderSet{SelectedItem}
```
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/route-addpatermn.png)<br/>
Remember we have <br/>
```
/sap/opu/odata/sap/ZTEST_DEMO_SRV/POHeaderSet(‘4500000000’)
```
at the backend right?Here the pattern will just match such URI request at the backend where SelectedItem will just be the key of POheader.<br/>
Go back to view1 with layout editor, add  function to press event<br/>
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/addfunction-poheader.png)<br/>
Add the following code to this function: <br/>
```
// Get Property of the Clicked Item. i.e. PO number of the item which was clicked
var selectPO = oEvent.getSource().getBindingContext().getProperty("Ebeln");
 
// Now Get the Router Info
var oRouter = sap.ui.core.UIComponent.getRouterFor(this);
 
// Tell the Router to Navigate To route detail which is linked to PODetail view
oRouter.navTo("detail", { SelectedItem: selectPO});
```
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/function-code.png)<br/>
But this is not enough now, we just passed the selected Ebeln in our URI request, we need to do the receiving part, so go to our po detail controller, since we defined two lines to display some PO detail, so we need to populate it by our controller.<br/>
Upon arriving at the page, we need to add the following code:<br/>
```
// Get the Router Info
var oRouter = sap.ui.core.UIComponent.getRouterFor(this);
 
// Validate/Match the Router Details sent from source using oRouter.navTo("detail", {SelectedItem: selectPO});
oRouter.getRoute("detail").attachMatched(this._onRouteFound, this);
```
and the following code for binding the po we passed onto this page:<br/>
```
// Custom Method to bind the elements using the Event Arguments
_onRouteFound: function(oEvt) {
 
var oArgument = oEvt.getParameter("arguments");
 
var oView = this.getView();
 
oView.bindElement({
path: "/POHeaderSet('" + oArgument.SelectedItem + "')"
});
}
```
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/podetail-code.png)
<br/>
All set! Now let's save all changes we've made so far, and run the program, we can successfully see the po list as below:<br/>
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/poheader-presentation.png)<br/>
and click one of the items, we'll be lead to  the po detail page like below:<br/>
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/podeatil-presentation.png)<br/>
For more complex Odata queries or features like fragment, dialog on the front-end, you can refer to my test PO project once I finish the deployment. And this is for so far, we still get a lot to learn, hope we can share our knowledge and learning outcomes so we can make progress together!