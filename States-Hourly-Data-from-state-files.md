All the states names and their IDS are present in ```REPORTING_UAT.DIM_SRLDC_STATE``` table
```sql
SELECT x.* FROM REPORTING_UAT.DIM_SRLDC_STATE x
WHERE x.REGION_ID IN (4)
```

state file hourly data is present in ```REPORTING_UAT.STG_STATE_DATA_HOURLY``` table
```sql
SELECT x.* FROM REPORTING_UAT.STG_STATE_DATA_HOURLY x
ORDER BY x.DATE_KEY DESC,x.HOUR_ID
```