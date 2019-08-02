## FILTER_BANK
```sql
select ID, REGION_ID, STATE_ID, SUBSTATION_ID, VOLTAGE_ID, MVAR, IS_SWITCHABLE, FILTERBANK_NUMBER, FILTERBANK_NAME from REPORTING_WEB_UI_UAT.FILTER_BANK
```

| name              | type               | nullable |
|-------------------|--------------------|----------|
| ID                | NUMBER(38,0)       | No       |
| REGION_ID         | NUMBER(38,0)       | No       |
| STATE_ID          | NUMBER(38,0)       | No       |
| SUBSTATION_ID     | NUMBER(38,0)       | No       |
| VOLTAGE_ID        | NUMBER(38,0)       | No       |
| MVAR              | NUMBER             | Yes      |
| IS_SWITCHABLE     | NUMBER(38,0)       | Yes      |
| CREATED_DATE      | TIMESTAMP(6)       | No       |
| MODIFIED_DATE     | TIMESTAMP(6)       | Yes      |
| FILTERBANK_NUMBER | NUMBER(3,0)        | Yes      |
| FILTERBANK_NAME   | VARCHAR2(200 BYTE) | Yes      |

