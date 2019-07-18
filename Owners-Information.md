## OWNER

| column_name      | column_type        | nullable |
|------------------|--------------------|----------|
| ID               | NUMBER(38,0)       | No       |
| OWNER_NAME       | VARCHAR2(50 BYTE)  | Yes      |
| CREATED_BY       | VARCHAR2(100 BYTE) | Yes      |
| CREATED_DATE     | TIMESTAMP(6)       | Yes      |
| MODIFED_BY       | VARCHAR2(100 BYTE) | Yes      |
| MODIFED_DATE     | TIMESTAMP(6)       | Yes      |
| FK_CONSTITUENTID | NUMBER(38,0)       | Yes      |