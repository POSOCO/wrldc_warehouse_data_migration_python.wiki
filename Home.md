Welcome to the wrldc_warehouse_data_migration_python wiki!

All the element types, station types, configuration options etc., are stored in _MASTER tables

## Issues found in master database
* Owner name duplication found in OWNER table with ids 18, 20 of Owner RIPL. Owner 20 can be safely deleted.
* Some states like 'ISGS', 'Other Region' have Region Id 0, but Region with region Id 0 is not present.
* Koradi - 400KV associate_substation with id 84 has major substation Id of 72 which is not present. We cant remove this substation also since 3 Ac Transmission lines refer to this substation.
* Substation Owner WebUatId has associate substation id as 91 but associate substation with id 91 is not present
* 208 ac trans line not present but referred in ckt row with webuat id of 343, 345, 346, 347. All these are of substation Koradi - 400KV referred above