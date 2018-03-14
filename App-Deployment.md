before starting deploy to an abap repository:

in component.js file:
>>>>>>>>>>>>>>>>
"config": {
				"i18nBundle": "Workflow.i18n.i18n",
				"serviceUrl":** "/sap/opu/odata/SAP/ZWORKFLOW_SRV/",**
				"icon": "",
				"favIcon": "",
				"phone": "",
				"phone@2": "",
				"tablet": "",
				"tablet@2": ""
>>>>>>>>>>>>>>>>

delete "/ECD"
/ECD/sap/opu/odata/SAP/ZWORKFLOW_SRV/ ---->>>    /sap/opu/odata/SAP/ZWORKFLOW_SRV/


RISOLTO aggiungendo "odata_abap"
WebIDEUsage=odata_gen,ui5_execute_abap,dev_abap,odata_abap
nel file DEV in C:\SAPWebIDE\eclipse\config_master\service.destinations\destinations

in neo-app.json
{
    "path": "/sap/opu/odata",
      "target": {
        "type": "destination",
        "name": "ECD",
         "entryPath": "/sap/opu/odata"
      },
      "description": "PANARIA ECD"
    }


-- in TEST c'è la modifica pronta del multi-select, per attivarla basta togliere il commento nella view (table).
in master c'è la versione della demo in panaria.

