## SRLDC_STATE_MASTER
| name             | type               | nullable |
|------------------|--------------------|----------|
| ID               | NUMBER(38,0)       | No       |
| CREATION         | VARCHAR2(200 CHAR) | Yes      |
| SHORT_NAME       | VARCHAR2(200 CHAR) | Yes      |
| FULL_NAME        | VARCHAR2(200 CHAR) | Yes      |
| STATE_OTHER_NAME | VARCHAR2(200 CHAR) | Yes      |
| REGION_ID        | NUMBER(38,0)       | Yes      |
| MODIFIED_DATE    | TIMESTAMP(6)       | Yes      |
| CREATED_DATE     | TIMESTAMP(6)       | Yes      |
| CREATED_BY       | VARCHAR2(80 BYTE)  | Yes      |
| MODIFIED_BY      | VARCHAR2(80 BYTE)  | Yes      |
| CONSTITUENT_ID   | NUMBER(38,8)       | Yes      |