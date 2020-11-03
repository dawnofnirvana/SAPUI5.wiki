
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

![](https://github.com/dawnofnirvana/SAPUI5/blob/main/poheaderset_get_entity-redefination.jpg)
Go back to gateway client using t-code /n/iwfnd/gw_client, now we can execute the following URI 
```
/sap/opu/odata/sap/ZTEST_DEMO_SRV/POHeaderSet('4500000000')?$format=json
```
We can see the result below, the 'id' it the browser link for this entry. Think about the code we pasted above, the IT_KEY_TAB would hold 'Ebeln' and '450000000' as 'name' and 'value' respectively. And remember we defined 'Ebeln' as the key of our structure in the previous chapter, so here 'Ebeln' is the only property we can take from or input into the URI. And if any further need to create a structure with a composite primary key, we can refer to [this](https://sapyard.com/odata-and-sap-netweaver-gateway-part-iii-query-options-in-odata-service-uri/) link to get more details

![](https://github.com/dawnofnirvana/SAPUI5/blob/main/poheaderset-query.jpg)

Besides, we can read the certain property of the entity type by adding '/field name' like below
![](https://github.com/dawnofnirvana/SAPUI5/blob/main/poheaderset-readburks.jpg)

For more details on the complex query like getting several properties, please go to [this link](https://sapyard.com/odata-and-sap-netweaver-gateway-part-iii-query-options-in-odata-service-uri/)

# Filters in Odata service
Besides the query by key, we can define our own customized filter, to do that, we basically add '?&$filter= conditions' at the tail of URI request, that will pass the condition to the backend service which means just adding filters into URI is not enough, we have to implement the processing part at the ABAP workbench. Go to t-code SEGW and right click runtime artifact-> ....._DPC_EXT or service implementon-> POHeaderSet->GetEntitySet(Query) and open the workbench, then right click Method->Inherited Methods->POHEADERSET_GET_ENTITYSET, choose 'redefine'.<br/>
Here I'll just copy the code from another my project:
```
DATA :ls_filter         TYPE /iwbep/s_mgw_select_option,
      ls_option TYPE /iwbep/s_cod_select_option,
       lv_bukrs TYPE ekko-bukrs,
       lv_aedat TYPE ekko-aedat,
lv_ebeln TYPE ekko-ebeln.

READ TABLE it_filter_select_options INTO ls_filter WITH KEY property = 'Aedat'.
 IF sy-subrc EQ 0.
   READ TABLE ls_filter-select_options INTO ls_option INDEX 1.
   IF sy-subrc EQ 0.
     lv_aedat = ls_option-low.
   ENDIF.
 ENDIF.

READ TABLE it_filter_select_options INTO ls_filter WITH KEY property = 'Ebeln'.
 IF sy-subrc EQ 0.
   READ TABLE ls_filter-select_options INTO ls_option INDEX 1.
   IF sy-subrc EQ 0.
     lv_ebeln = ls_option-low.
   ENDIF.
 ENDIF.

READ TABLE it_filter_select_options INTO ls_filter WITH KEY property = 'Bukrs'.
 IF sy-subrc EQ 0.
   READ TABLE ls_filter-select_options INTO ls_option INDEX 1.
   IF sy-subrc EQ 0.
     lv_bukrs = ls_option-low.
   ENDIF.
 ENDIF.



IF lv_ebeln IS INITIAL.
  IF lv_bukrs IS INITIAL.
    IF lv_aedat IS INITIAL.
      SELECT * UP TO 10 ROWS FROM ekko INTO CORRESPONDING FIELDS OF TABLE et_entityset.
    ELSE.
       SELECT * FROM ekko INTO CORRESPONDING FIELDS OF TABLE et_entityset
          WHERE aedat >= lv_aedat.
    ENDIF.
  ELSE.
    IF lv_aedat IS INITIAL.
       SELECT * FROM ekko INTO CORRESPONDING FIELDS OF TABLE et_entityset
       WHERE bukrs = lv_bukrs.
    ELSE.
       SELECT * FROM ekko INTO CORRESPONDING FIELDS OF TABLE et_entityset
       WHERE bukrs = lv_bukrs
       AND aedat >= lv_aedat.
    ENDIF.
  ENDIF.
ELSE.
  IF lv_aedat IS INITIAL.
     IF lv_bukrs IS NOT INITIAL.
       SELECT * FROM ekko INTO CORRESPONDING FIELDS OF TABLE et_entityset
         WHERE ebeln = lv_ebeln
         AND bukrs = lv_bukrs.
     ELSE.
         SELECT * FROM ekko INTO CORRESPONDING FIELDS OF TABLE et_entityset
          WHERE ebeln = lv_ebeln.
     ENDIF.
  ELSE.
     IF lv_bukrs IS INITIAL.
            SELECT * FROM ekko INTO CORRESPONDING FIELDS OF TABLE et_entityset
         WHERE ebeln = lv_ebeln
         AND aedat >= lv_aedat.
     ELSE.
             SELECT * FROM ekko INTO CORRESPONDING FIELDS OF TABLE et_entityset
         WHERE ebeln = lv_ebeln
         AND  bukrs = lv_bukrs
         AND aedat >= lv_aedat.
     ENDIF.
  ENDIF.
ENDIF.
```

The above code takes three arguments from URI, they are 'Ebeln','Bukrs','Aedat' respectively, and I assume they are empty by default which means if any field of those three is empty, then we do not check it. Here if any of 'Ebeln' or 'Bukrs' is detected, then we use the equation to get the corresponding PO, if 'Aedat' is provided, then we add the condition to check the PO later than that date. <br/>
So far, we have dug deeper into the query of Odata service, I believe as ABAPers, we have the capacity to write our own filter code now.