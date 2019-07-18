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

## Mapping of owners to elements
```ENTITY_ENTITY_RELN``` is the table used to store the elements owner information

| column_name                | column_type        | nullable |
|----------------------------|--------------------|----------|
| ID                         | NUMBER(38,0)       | No       |
| PARENT_ENTITY              | VARCHAR2(50 BYTE)  | Yes      |
| PARENT_ENTITY_ATTRIBUTE    | VARCHAR2(50 BYTE)  | Yes      |
| PARENT_ENTITY_ATTRIBUTE_ID | NUMBER(38,0)       | Yes      |
| CHILD_ENTITY               | VARCHAR2(50 BYTE)  | Yes      |
| CHILD_ENTITY_ATTRIBUTE     | VARCHAR2(50 BYTE)  | Yes      |
| CHILD_ENTITY_ATTRIBUTE_ID  | NUMBER(38,0)       | Yes      |
| CREATED_BY                 | VARCHAR2(100 BYTE) | Yes      |
| CREATED_DATE               | TIMESTAMP(6)       | Yes      |
| MODIFED_BY                 | VARCHAR2(100 BYTE) | Yes      |
| MODIFED_DATE               | TIMESTAMP(6)       | Yes      |
| PARENT_ENTITY_ID           | NUMBER             | Yes      |