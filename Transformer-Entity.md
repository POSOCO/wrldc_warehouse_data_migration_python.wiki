Transformer Type can be found by attribute at ```TRANS_ELEMENT_TYPE_MASTER```
```sql
SELECT TRANS_ELEMENT_TYPE_ID, TRANS_ELEMENT_TYPE, ELEMENT_CATEGORY FROM TRANS_ELEMENT_TYPE_MASTER where ELEMENT_CATEGORY = 'Transformer'
```

## TRANSFORMER
if stationtype is Substation, substation linked is major_substation and if stationtype is Generating Station the substation is linked to Generating Station. Transformer type can be found at TRANS_ELEMENT_TYPE_MASTER using TYPE_GT_ICT. 
```sql
select ID, TRANSFORMER_NAME, HV_STATION_ID, CIRCUIT_NUMBER, TYPE_GT_ICT, MVA_CAPACITY, DATETIME_OF_COMMISSIONING, DATETIME_OF_DECOMMISSIONING, DATETIME_OF_COD, LOCATION_ID, STATIONTYPE, HV_VOLTAGE_LEVEL, LV_VOLTAGE_LEVEL from TRANSFORMER
```
## Owner
Owner can be found from ENTITY_ENTITY_RELN