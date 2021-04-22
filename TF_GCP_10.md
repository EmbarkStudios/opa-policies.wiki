# TF_GCP_10

## Asset
`google_bigquery_table_iam_binding`

## Description
Ensures that BigQuery Tables are not able to be accessed publicly or anonymously by checking if any of the IAM members corresponds to `allUsers` or `allAuthenticatedUsers`.