## TCSC_TYPE
```sql
select ID, TYPE from REPORTING_WEB_UI_UAT.TCSC_TYPE
```
| name | type               | nullable |
|------|--------------------|----------|
| ID   | NUMBER             | No       |
| TYPE | VARCHAR2(100 BYTE) | Yes      |

## TCSC
```sql
select ID, TCSC_NAME, TCSC_TYPE_ID, TCSC_NUMBER, FK_SUBSTATION, LINE_TYPE_ID, FK_LINE, LOCATION_ID, PERC_VARIABLE_COMPENSATION, PERC_FIXED_COMPENSATION, LINE_REACTANCE_OHMS, DATETIME_OF_COMMISSIONING, DATETIME_OF_COD, DATETIME_OF_DECOMMISSIONING from REPORTING_WEB_UI_UAT.TCSC
```
| name                          | type               | nullable |
|-------------------------------|--------------------|----------|
| ID                            | NUMBER(38,0)       | Yes      |
| FK_LINE                       | NUMBER(38,0)       | Yes      |
| FK_SUBSTATION                 | NUMBER(38,0)       | Yes      |
| PERC_VARIABLE_COMPENSATION    | NUMBER(38,0)       | Yes      |
| PERC_FIXED_COMPENSATION       | NUMBER(38,0)       | Yes      |
| LINE_REACTANCE_OHMS           | NUMBER(38,0)       | Yes      |
| MAIN_CAPACITOR_MICRO_F        | NUMBER(38,0)       | Yes      |
| TCR_INDUCTANCE_MH             | NUMBER(38,0)       | Yes      |
| LD_IN_BYPASS_BREAKER_MH       | NUMBER(38,0)       | Yes      |
| CAPACITOR_REACTANCE_OHMS      | NUMBER(38,0)       | Yes      |
| RATED_MVAR_PHASE              | NUMBER(38,0)       | Yes      |
| RATED_CURRENT_AMPS            | NUMBER(38,0)       | Yes      |
| MAKE                          | VARCHAR2(50 BYTE)  | Yes      |
| CAP_OVERLOAD_PROT_MAKE        | VARCHAR2(50 BYTE)  | Yes      |
| CAP_OVERLOAD_PROT_SETTINGS    | VARCHAR2(50 BYTE)  | Yes      |
| VAR_OVER_TEMP_PROT_MAKE       | VARCHAR2(50 BYTE)  | Yes      |
| VAR_OVER_TEMP_PROT_SETTINGS   | VARCHAR2(50 BYTE)  | Yes      |
| CAP_UNBALANCE_PROT_MAKE       | VARCHAR2(50 BYTE)  | Yes      |
| CAP_UNBALANCE_PROT_SETTINGS   | VARCHAR2(50 BYTE)  | Yes      |
| OVER_VOLT_PROTECTION_MAKE     | VARCHAR2(50 BYTE)  | Yes      |
| OVER_VOLT_PROTECTION_SETTINGS | VARCHAR2(50 BYTE)  | Yes      |
| CREATED_BY                    | VARCHAR2(100 BYTE) | Yes      |
| CREATED_DATE                  | TIMESTAMP(6)       | Yes      |
| MODIFED_BY                    | VARCHAR2(100 BYTE) | Yes      |
| MODIFED_DATE                  | TIMESTAMP(6)       | Yes      |
| TCSC_NAME                     | VARCHAR2(100 BYTE) | Yes      |
| LINE_TYPE_ID                  | NUMBER(38,0)       | Yes      |
| LOCATION_ID                   | NUMBER             | Yes      |
| DATETIME_OF_COMMISSIONING     | TIMESTAMP(6)       | Yes      |
| DATETIME_OF_COD               | TIMESTAMP(6)       | Yes      |
| DATETIME_OF_DECOMMISSIONING   | TIMESTAMP(6)       | Yes      |
| TCSC_TYPE_ID                  | NUMBER             | Yes      |
| TCSC_NUMBER                   | NUMBER             | Yes      |
## Owners
```sql
SELECT ID, PARENT_ENTITY_ATTRIBUTE_ID, CHILD_ENTITY_ATTRIBUTE_ID from REPORTING_WEB_UI_UAT.ENTITY_ENTITY_RELN WHERE PARENT_ENTITY='TCSC' and PARENT_ENTITY_ATTRIBUTE='Owner' and CHILD_ENTITY='OWNER' and CHILD_ENTITY_ATTRIBUTE='OwnerId'
```