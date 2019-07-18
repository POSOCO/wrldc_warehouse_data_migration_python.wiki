## TRANS_ELEMENT_TYPE_MASTER
```TRANS_ELEMENT_TYPE_ID, TRANS_ELEMENT_TYPE, ELEMENT_CATEGORY, MODIFIED_DATE, CREATED_DATE```

Voltage of transmission element can be found by the TRANS_ELEMENT_TYPE column. Other tables call this table's TRANS_ELEMENT_TYPE_ID foreign key for deriving the voltage level of the element

| column_name           | column_type        | nullable |
|-----------------------|--------------------|----------|
| TRANS_ELEMENT_TYPE_ID | NUMBER(38,0)       | No       |
| TRANS_ELEMENT_TYPE    | VARCHAR2(200 BYTE) | No       |
| ELEMENT_CATEGORY      | VARCHAR2(500 BYTE) | Yes      |
| ENTITY_MASTER_ID      | NUMBER             | Yes      |
| MODIFIED_DATE         | TIMESTAMP(6)       | Yes      |
| MODIFIED_BY           | VARCHAR2(80 BYTE)  | Yes      |
| CREATED_DATE          | TIMESTAMP(6)       | Yes      |
| CREATED_BY            | VARCHAR2(80 BYTE)  | Yes      |