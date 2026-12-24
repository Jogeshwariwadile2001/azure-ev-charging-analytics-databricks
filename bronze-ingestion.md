# Bronze Ingestion

## Completed
- Uploaded realistic sample CSV files to ADLS Gen2 `source` container: stations, chargers, customers, vehicles, charging_sessions and payments.
- Created ADF linked service `ls_adls_ev` using system-assigned managed identity.
- Assigned Storage Blob Data Contributor role to Data Factory managed identity.
- Created datasets `ds_source_csv` and `ds_bronze_csv`.
- Created pipeline `pl_bronze_source_to_bronze` with Copy activity `copy_source_to_bronze`.
- Validated and ran the pipeline successfully for `stations.csv`.
- Verified output at `bronze/stations/stations.csv`.

## Next
- Parameterise file name and entity folder.
- Copy all 6 entities using metadata-driven configuration.
- Add pipeline audit and watermark tracking.
