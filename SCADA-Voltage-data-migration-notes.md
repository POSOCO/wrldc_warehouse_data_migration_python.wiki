UAT table for voltage data - STG_SCADA_VOLTAGE

ELEMENT_KEY column has the id of the associated substation (DIM_ASSC_SUBSTATION) which the voltage is being recorded

major substation of the associated substation can be found via MAJOR_SUBSTATION_ID foreign key to the table DIM_MAJOR_SUBSTATION

The id of the associate substation in UI_UAT db can be found in SOURCE_ID column of DIM_ASSC_SUBSTATION table

### STG_SCADA_VOLTAGE table columns
| column            | type               | nullable |
|-------------------|--------------------|----------|
| ID                | NUMBER             | No       |
| ELEMENT_KEY       | NUMBER             | Yes      |
| CELL_REFERENCE    | VARCHAR2(20 BYTE)  | Yes      |
| DATE_KEY          | VARCHAR2(20 BYTE)  | Yes      |
| TIME_KEY          | VARCHAR2(20 BYTE)  | Yes      |
| VOLTAGE_VALUE     | NUMBER(38,8)       | Yes      |
| CONFIG_DETAILS_ID | NUMBER(38,0)       | Yes      |
| ISDELETED         | NUMBER             | Yes      |
| SHEETNAME         | VARCHAR2(100 BYTE) | Yes      |
| ORIGINAL_VALUE    | NUMBER             | Yes      |

### DIM_ASSC_SUBSTATION
| column                         | type               | nullable |
|--------------------------------|--------------------|----------|
| ASSC_SUB_STATION_KEY           | NUMBER             | Yes      |
| SUBSTATION_NAME                | VARCHAR2(50 BYTE)  | Yes      |
| TYPE_AC_DC                     | VARCHAR2(10 BYTE)  | Yes      |
| TYPE_CONVENTIONAL_SAS          | VARCHAR2(50 BYTE)  | Yes      |
| LATITUDE                       | VARCHAR2(10 BYTE)  | Yes      |
| LONGITUDE                      | VARCHAR2(10 BYTE)  | Yes      |
| REMOTE_CONTROLLED_FLAG         | VARCHAR2(10 BYTE)  | Yes      |
| REMOTE_CONTROLLED_SUB_ID       | NUMBER(38,0)       | Yes      |
| BUS_BAR_SCHEME                 | VARCHAR2(50 BYTE)  | Yes      |
| VOLTAGE_LEVEL                  | NUMBER(20,2)       | Yes      |
| DATE_OF_COMMISSIONING          | TIMESTAMP(6)       | Yes      |
| DATE_OF_DECOMMISSIONING        | TIMESTAMP(6)       | Yes      |
| DATE_OF_COD                    | TIMESTAMP(6)       | Yes      |
| DATA_AVAILABILITY_AT_RLDC      | VARCHAR2(10 BYTE)  | Yes      |
| SCADA_DATA_REPORTING           | VARCHAR2(10 BYTE)  | Yes      |
| SLD_AVAILABILITY_FLAG          | VARCHAR2(10 BYTE)  | Yes      |
| SLD_AVAILIBILITY_IN_DEPTS      | VARCHAR2(500 BYTE) | Yes      |
| SYNC_FACILITY_AVAILABLE_FLAG   | VARCHAR2(10 BYTE)  | Yes      |
| SYNC_FACILITY_MAKE             | VARCHAR2(100 BYTE) | Yes      |
| SYNC_FACILITY_MODEL            | VARCHAR2(100 BYTE) | Yes      |
| BS_FACILITY_AVAILABILITY_FLAG  | VARCHAR2(10 BYTE)  | Yes      |
| BS_FACILITY_TYPE_OF_SOURCE     | VARCHAR2(500 BYTE) | Yes      |
| BS_FACILITY_DETAILS            | VARCHAR2(500 BYTE) | Yes      |
| EVENT_LOGGER_AVAILABILITY_FLAG | VARCHAR2(10 BYTE)  | Yes      |
| EVENT_LOGGER_MAKE              | VARCHAR2(100 BYTE) | Yes      |
| EVENT_LOGGER_MODEL             | VARCHAR2(100 BYTE) | Yes      |
| DIST_REC_AVAILABILITY_FLAG     | VARCHAR2(10 BYTE)  | Yes      |
| DIST_REC_MAKE                  | VARCHAR2(100 BYTE) | Yes      |
| DIST_REC_MODEL                 | VARCHAR2(100 BYTE) | Yes      |
| TS_EQUIPMENT_AVAILIBILITY_FLAG | VARCHAR2(10 BYTE)  | Yes      |
| TS_EQUIPMENT_MAKE              | VARCHAR2(100 BYTE) | Yes      |
| TS_EQUIPMENT_MODEL             | VARCHAR2(100 BYTE) | Yes      |
| PMU_AVAILABILITY_FLAG          | VARCHAR2(10 BYTE)  | Yes      |
| NEAREST_PMU                    | VARCHAR2(100 BYTE) | Yes      |
| CONTROL_ROOM_CONTACT_NUMBER    | VARCHAR2(20 BYTE)  | Yes      |
| CONTROL_ROOM_EMAIL_ID          | VARCHAR2(100 BYTE) | Yes      |
| HVDC_AC_BYPASS_HEALTHINESS     | VARCHAR2(10 BYTE)  | Yes      |
| HVDC_AC_BYPASS_AVAILABILITY    | VARCHAR2(10 BYTE)  | Yes      |
| BUS_COUPLER_AVAILIBILITY       | VARCHAR2(10 BYTE)  | Yes      |
| BUS_COUPLER_HEALTHINESS        | VARCHAR2(100 BYTE) | Yes      |
| CAPACITOR_BANK_AVAILABILITY    | VARCHAR2(10 BYTE)  | Yes      |
| CAPACITOR_BANK_NUMBER          | NUMBER(38,0)       | Yes      |
| CAPACITOR_BANK_RATING          | NUMBER(20,2)       | Yes      |
| CAPACITOR_BANK_CONFIGURATION   | VARCHAR2(100 BYTE) | Yes      |
| CAPACITOR_SWITCHING_FLAG       | VARCHAR2(10 BYTE)  | Yes      |
| CAPACITOR_SWITCHING_SETTING    | VARCHAR2(100 BYTE) | Yes      |
| FREQUENCY_CONTROL_FLAG         | VARCHAR2(10 BYTE)  | Yes      |
| POD_CONTROLLER_FLAG            | VARCHAR2(10 BYTE)  | Yes      |
| FREQUENCY_BAND_CONTROL_FLAG    | VARCHAR2(10 BYTE)  | Yes      |
| BUS_BAR_PROTECTION_AVAILABILE  | VARCHAR2(10 BYTE)  | Yes      |
| BUS_BAR_PROTECTION_MAKE        | VARCHAR2(100 BYTE) | Yes      |
| BUS_BAR_PROTECTION_MODEL       | VARCHAR2(100 BYTE) | Yes      |
| NO_OF_TR_LINES_EMANATING       | NUMBER(38,0)       | Yes      |
| NO_OF_BUS_REACTORS             | NUMBER(38,0)       | Yes      |
| NO_OF_TERTIARY_REACTORS        | NUMBER(38,0)       | Yes      |
| NO_OF_LINE_REACTORS            | NUMBER(38,0)       | Yes      |
| NO_OF_TRANSFORMERS             | NUMBER(38,0)       | Yes      |
| NO_OF_BUS                      | NUMBER(22,0)       | Yes      |
| VERSION                        | NUMBER             | Yes      |
| DATE_FROM                      | TIMESTAMP(6)       | Yes      |
| DATE_TO                        | TIMESTAMP(6)       | Yes      |
| SOURCE_ID                      | NUMBER             | Yes      |
| MAJOR_SUBSTATION_ID            | NUMBER             | Yes      |
| LOCATION_ID                    | NUMBER             | Yes      |
| ISDELETED                      | NUMBER             | Yes      |
| PSPFLAG                        | NUMBER             | Yes      |
| NLDCFLAG                       | NUMBER             | Yes      |
| NLDC_ORD                       | NUMBER             | Yes      |

## DIM_MAJOR_SUBSTATION
| column                | type               | nullable |
|-----------------------|--------------------|----------|
| MAJOR_SUB_STATION_KEY | NUMBER             | Yes      |
| NAME                  | VARCHAR2(100 BYTE) | Yes      |
| VERSION               | NUMBER             | Yes      |
| DATE_FROM             | TIMESTAMP(6)       | Yes      |
| DATE_TO               | TIMESTAMP(6)       | Yes      |
| SOURCE_ID             | NUMBER             | Yes      |
| SRLDC_STATE_KEY       | NUMBER             | Yes      |
| ISDELETED             | NUMBER             | Yes      |