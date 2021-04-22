# TF_GCP_02

## Asset
`google_storage_bucket_iam_member`

## Description
Ensures that GCS Buckets are not able to be accessed publicly or anonymously by checking if the IAM member corresponds to `allUsers` or `allAuthenticatedUsers`.