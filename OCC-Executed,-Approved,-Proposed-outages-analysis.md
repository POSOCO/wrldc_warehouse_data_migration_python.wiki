* Executed Outages = Actual outages that have approved OCC request Id
* Approved Outages = Outage Requests that are approved
* Proposed outages = All Outages requests

### Outage execution metrics can be
* Executed/Approved
* Executed/Proposed

### Actual Outages
* Refer [https://github.com/POSOCO/wrldc_warehouse_data_migration_python/wiki/Actual-Outages](https://github.com/POSOCO/wrldc_warehouse_data_migration_python/wiki/Actual-Outages)
* Whether an outage request is executed can be found out by searching the ```SHUTDOWNREQUEST_ID``` column of the ```REAL_TIME_OUTAGE``` table.

### Outage Requests
* Table = ```SHUTDOWN_REQUEST```
* OCC details can be navigated via ```OCC_ID``` key mapped to ```OCC_MASTER``` table
* Whether outage is approved, can be found from ```SHUTDOWN_STATUS``` table using ```STATUS_ID``` column. Hence approved outages can be found by searching for status id with status as *Approved*


| name                        | type               | nullable |
|-----------------------------|--------------------|----------|
| ID                          | NUMBER             | No       |
| REGION_ID                   | NUMBER             | No       |
| OCC_ID                      | NUMBER             | Yes      |
| REQUEST_TYPE_ID             | NUMBER             | No       |
| ENTITY_ID                   | NUMBER             | No       |
| ELEMENT_ID                  | NUMBER             | No       |
| ELEMENT_NAME                | VARCHAR2(200 BYTE) | Yes      |
| REQUESTED_DATE              | TIMESTAMP(6)       | No       |
| SHUTDOWN_START_DATE         | TIMESTAMP(6)       | No       |
| SHUTDOWN_END_DATE           | TIMESTAMP(6)       | Yes      |
| SHUT_DOWN_TYPE_ID           | NUMBER             | No       |
| REASON_ID                   | NUMBER             | No       |
| IS_CONTINUOUS               | NUMBER(38,0)       | Yes      |
| REQUESTER_REMARKS           | VARCHAR2(500 BYTE) | Yes      |
| STATUS_ID                   | NUMBER             | Yes      |
| APPROVED_START_DATE         | TIMESTAMP(6)       | Yes      |
| APPROVED_END_DATE           | TIMESTAMP(6)       | Yes      |
| RPC_REMARKS                 | VARCHAR2(500 BYTE) | Yes      |
| IS_AVAILED                  | NUMBER             | Yes      |
| AVAILED_DATE                | TIMESTAMP(6)       | Yes      |
| FILEPATH                    | VARCHAR2(500 BYTE) | Yes      |
| AVAILING_REMARKS            | VARCHAR2(500 BYTE) | Yes      |
| RLDC_REMARKS                | VARCHAR2(500 BYTE) | Yes      |
| IS_AVAILED_BY_RLDC          | NUMBER             | Yes      |
| RLDC_AVAILED_DATE           | TIMESTAMP(6)       | Yes      |
| RLDC_FILEPATH               | VARCHAR2(500 BYTE) | Yes      |
| RLDC_AVAILING_REMARKS       | VARCHAR2(500 BYTE) | Yes      |
| CREATED_DATE                | TIMESTAMP(6)       | Yes      |
| MODIFIED_DATE               | TIMESTAMP(6)       | Yes      |
| CREATED_BY                  | NUMBER             | No       |
| MODIFIED_BY                 | NUMBER(38,0)       | Yes      |
| SHUTDOWN_TAG_ID             | NUMBER(38,0)       | Yes      |
| IS_ADMIN_APPROVED           | NUMBER(38,0)       | Yes      |
| INTENDED_BY                 | NUMBER(38,0)       | Yes      |
| CONSTITUENTID               | NUMBER(38,0)       | Yes      |
| RPC_PROCESSING_DATE_TIME    | TIMESTAMP(6)       | Yes      |
| EMERGENCY_REQUEST_FILE      | VARCHAR2(200 BYTE) | Yes      |
| IS_DEFERRED_BY_CONTROL_ROOM | NUMBER             | Yes      |
| CONTROL_ROOM_COMMENT        | VARCHAR2(500 BYTE) | Yes      |
| IS_FORWARDED_TO_NLDC        | NUMBER             | Yes      |
| NLDC_REMARKS                | VARCHAR2(500 BYTE) | Yes      |
| NLDC_STATUS_ID              | NUMBER             | Yes      |
| OTHER_REMARKS               | VARCHAR2(500 BYTE) | Yes      |

## SQL queries
### Number of Executed outages for an OCC meeting
```sql
select count(*) from REAL_TIME_OUTAGE where SHUTDOWNREQUEST_ID in (select id from SHUTDOWN_REQUEST where OCC_ID = 8);
```
### Number of approved outages in an OCC meeting
```sql
select count(*) from SHUTDOWN_REQUEST where OCC_ID = 8 and status_id=3;
```
### Number of proposed outages in an OCC meeting
```sql
select count(*) from SHUTDOWN_REQUEST where OCC_ID = 8;
```