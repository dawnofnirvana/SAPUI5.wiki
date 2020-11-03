
In the previous chapter, we created the simplest Odata service with only one redefined method to get POHeader set, now we'll work on the same service but with more complex features.<br/>

As we all know, the user demands in the real life are always more than "top 10 POheader", like if a user wants to get only one POheader with PO number they get, it brings much more difficulties. One thing I want to address is the DPC( data provider class) will call _GET_ENTITY method if we want just one entry data instead of calling _GET_ENTITYSET. <br/>
So let's implement the ‘POHEADERSET_GET_ENTITY’ method in t-code SEGW. Right click on the GetEntity (Read) Operation, choose Go to ABAP Workbench.<br/>
Right click on Methods->Inherited Methods->POHEADERSET_GET_ENTITY, choose redefine.<br/>
Let's copy the code below and past it in the method:<br/>
```
DATA : ls_key_tab LIKE LINE OF it_key_tab,
lv_ebeln TYPE ekko-ebeln.
 
* IT_KEY_TAB has key name and value
READ TABLE it_key_tab INTO ls_key_tab
WITH KEY name = 'Ebeln'. " Case sensitive
IF sy-subrc EQ 0.
lv_ebeln = ls_key_tab-value.
ENDIF.
 
* Select one PO entry
SELECT SINGLE * FROM ekko INTO CORRESPONDING FIELDS OF er_entity
WHERE ebeln = lv_ebeln.
 ```
<br/>


