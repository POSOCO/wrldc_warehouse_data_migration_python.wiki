## REAL_TIME_OUTAGE
```sql
select ID, ENTITY_ID, ELEMENT_ID, OUTAGE_DATE, OUTAGE_TIME, REVIVED_DATE, REVIVED_TIME, CREATED_DATE, MODIFIED_DATE, OUTAGE_REMARKS, SHUT_DOWN_TYPE, REASON_ID, IS_DELETED, REVIVAL_REMARKS, REGION_ID, ELEMENTNAME, SHUTDOWNREQUEST_ID, SHUTDOWN_TAG_ID from REPORTING_WEB_UI_UAT.real_time_outage
```
```sql
select rto.ID, tag.name as tag, sd_type.name as type, rto.ENTITY_ID, rto.ELEMENT_ID, rto.OUTAGE_DATE, rto.OUTAGE_TIME, rto.REVIVED_DATE, rto.REVIVED_TIME, rto.CREATED_DATE, rto.MODIFIED_DATE, rto.OUTAGE_REMARKS, rto.SHUT_DOWN_TYPE, rto.REASON_ID, rto.IS_DELETED, rto.REVIVAL_REMARKS, rto.REGION_ID, rto.ELEMENTNAME, rto.SHUTDOWNREQUEST_ID, rto.SHUTDOWN_TAG_ID, reas.reason 
from REPORTING_WEB_UI_UAT.real_time_outage rto
left join REPORTING_WEB_UI_UAT.outage_reason reas on reas.id = rto.reason_id 
left join REPORTING_WEB_UI_UAT.shutdown_outage_tag tag on tag.id = rto.shutdown_tag_id 
left join REPORTING_WEB_UI_UAT.shutdown_outage_type sd_type on sd_type.id = rto.shut_down_type
```
| name                          | type               | nullable |
|-------------------------------|--------------------|----------|
| ID                            | NUMBER(38,0)       | No       |
| ENTITY_ID                     | NUMBER(38,0)       | No       |
| ELEMENT_ID                    | NUMBER(38,0)       | No       |
| OUTAGE_DATE                   | DATE               | No       |
| OUTAGE_TIME                   | VARCHAR2(20 BYTE)  | No       |
| EXPECTED_DATE                 | DATE               | Yes      |
| EXPECTED_TIME                 | VARCHAR2(20 BYTE)  | Yes      |
| REVIVED_DATE                  | DATE               | Yes      |
| REVIVED_TIME                  | VARCHAR2(20 BYTE)  | Yes      |
| OPENING_CODE                  | VARCHAR2(500 BYTE) | Yes      |
| CLOSING_CODE                  | VARCHAR2(500 BYTE) | Yes      |
| RELAY_INDICATION_SENDING_ID   | NUMBER(38,0)       | Yes      |
| RELAY_INDICATION_RECIEVING_ID | NUMBER(38,0)       | Yes      |
| LOAD_OR_GENERATORTEXT         | NUMBER(38,0)       | Yes      |
| CREATED_DATE                  | TIMESTAMP(6)       | Yes      |
| MODIFIED_DATE                 | TIMESTAMP(6)       | Yes      |
| OUTAGE_REMARKS                | VARCHAR2(500 BYTE) | Yes      |
| SHUT_DOWN_TYPE                | NUMBER(38,0)       | No       |
| REASON_ID                     | NUMBER(38,0)       | No       |
| IS_DELETED                    | CHAR(1 BYTE)       | Yes      |
| CREATED_BY                    | NUMBER(38,0)       | Yes      |
| MODIFIED_BY                   | NUMBER(38,0)       | Yes      |
| REVIVAL_REMARKS               | VARCHAR2(500 BYTE) | Yes      |
| REGION_ID                     | NUMBER             | No       |
| ELEMENTNAME                   | VARCHAR2(200 BYTE) | Yes      |
| SHUTDOWNREQUEST_ID            | NUMBER             | Yes      |
| LOAD_AFFECTED                 | NUMBER             | Yes      |
| LOAD_AFFECTED_AREA            | VARCHAR2(100 BYTE) | Yes      |
| GENERATION_AFFECTED           | NUMBER             | Yes      |
| IS_LOAD_OR_GEN_AFFECTED       | NUMBER(38,0)       | Yes      |
| GENERATION_AFFECTED_PLANT     | VARCHAR2(200 BYTE) | Yes      |
| SHUTDOWN_TAG_ID               | NUMBER(38,0)       | Yes      |

## ENTITY_MASTER
Maps to ENTITY_ID OF REAL_TIME_OUTAGE
```sql
select ID, ENTITY_NAME, IS_OUTAGE_ENTITY FROM REPORTING_WEB_UI_UAT.ENTITY_MASTER
```
| name             | type              | nullable |
|------------------|-------------------|----------|
| ID               | NUMBER(38,0)      | No       |
| ENTITY_NAME      | VARCHAR2(50 BYTE) | Yes      |
| STATE_ID         | NUMBER(38,0)      | Yes      |
| TYPE             | VARCHAR2(50 BYTE) | Yes      |
| CREATED_BY       | VARCHAR2(50 BYTE) | Yes      |
| CREATED_DATE     | TIMESTAMP(6)      | Yes      |
| MODIFIED_BY      | VARCHAR2(50 BYTE) | Yes      |
| MODIFIED_DATE    | TIMESTAMP(6)      | Yes      |
| REGION_ID        | NUMBER            | Yes      |
| IS_OUTAGE_ENTITY | NUMBER(38,0)      | Yes      |
| DISPLAY_ORDER    | NUMBER(38,0)      | Yes      |
## OUTAGE_REASON
Maps to REASON_ID of REAL_TIME_OUTAGE
```sql
select ID, OUTAGE_TYPE_ID, REASON from REPORTING_WEB_UI_UAT.OUTAGE_REASON
```
| name           | type                | nullable |
|----------------|---------------------|----------|
| ID             | NUMBER              | No       |
| OUTAGE_TYPE_ID | NUMBER(38,0)        | No       |
| REASON         | VARCHAR2(2000 BYTE) | Yes      |
## SHUTDOWN_OUTAGE_TAG
Maps to SHUTDOWN_TAG_ID of REAL_TIME_OUTAGE
```sql
select ID, NAME, SHUTDOWN_OUTAGE_TYPE_ID from REPORTING_WEB_UI_UAT.SHUTDOWN_OUTAGE_TAG
```
| name                    | type               | nullable |
|-------------------------|--------------------|----------|
| ID                      | NUMBER(38,0)       | No       |
| NAME                    | VARCHAR2(100 BYTE) | No       |
| SHUTDOWN_OUTAGE_TYPE_ID | NUMBER             | Yes      |
## SHUTDOWN_OUTAGE_TYPE
Maps to SHUTDOWN_OUTAGE_TYPE_ID of SHUTDOWN_OUTAGE_TAG
```sql
select ID, NAME, CATEGORY, IS_APPROVED, IS_GENERATOR from REPORTING_WEB_UI_UAT.SHUTDOWN_OUTAGE_TYPE
```
| name         | type               | nullable |
|--------------|--------------------|----------|
| ID           | NUMBER(38,0)       | No       |
| NAME         | VARCHAR2(100 BYTE) | No       |
| CATEGORY     | VARCHAR2(20 BYTE)  | No       |
| IS_APPROVED  | NUMBER(1,0)        | Yes      |
| IS_GENERATOR | NUMBER(1,0)        | Yes      |