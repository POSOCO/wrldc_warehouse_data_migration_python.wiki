table for voltage data - STG_SCADA_VOLTAGE

ELEMENT_KEY column has the id of the associated substation (DIM_ASSC_SUBSTATION) which the voltage is being recorded

major substation of the associated substation can be found via MAJOR_SUBSTATION_ID foreign key to the table DIM_MAJOR_SUBSTATION

voltage level of the associated substation can be found in column VOLTAGE_LEVEL foreign key to -- table