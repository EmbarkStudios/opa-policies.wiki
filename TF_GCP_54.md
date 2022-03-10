# TF_GCP_54

## Asset
`google_sql_database_instance`

## Description
Ensures that PostgreSQL instances have the correct flags set.

* `log_checkpoints=on`
* `log_connections=on`
* `log_disconnections=on`
* `log_lock_waits=on`
* `log_temp_files=0`
* `log_min_duration_statement=-1`