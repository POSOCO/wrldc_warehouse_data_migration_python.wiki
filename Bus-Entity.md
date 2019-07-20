## BUS
```FK_SUBSTATION_ID``` refers to ASSOCIATE_SUBSTATION ID attribute

| column           | type               | nullable |
|------------------|--------------------|----------|
| ID               | NUMBER(38,0)       | No       |
| BUS_NUMBER       | NUMBER(38,0)       | Yes      |
| MAKE             | VARCHAR2(50 BYTE)  | Yes      |
| TYPE             | VARCHAR2(50 BYTE)  | Yes      |
| VOLTAGE          | NUMBER(20,2)       | Yes      |
| FK_SUBSTATION_ID | NUMBER(38,0)       | Yes      |
| CREATED_BY       | VARCHAR2(100 BYTE) | Yes      |
| CREATED_DATE     | TIMESTAMP(6)       | Yes      |
| MODIFED_BY       | VARCHAR2(100 BYTE) | Yes      |
| MODIFED_DATE     | TIMESTAMP(6)       | Yes      |
| FAULT_MVA        | NUMBER             | Yes      |
| BUS_NAME         | VARCHAR2(100 BYTE) | Yes      |