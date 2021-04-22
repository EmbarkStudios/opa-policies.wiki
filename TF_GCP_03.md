# TF_GCP_03

## Asset
`google_storage_bucket_iam_binding`

## Description
Ensures that GCS buckets are not able to be accessed publicly or anonymously by checking if any of the IAM members corresponds to `allUsers` or `allAuthenticatedUsers`.