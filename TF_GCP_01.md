# TF_GCP_01

## Asset
`google_storage_bucket`

## Description
Ensures that GCS buckets are using `uniform_bucket_level_access` by checking that the `uniform_bucket_level_access` property is set and is true.

> In order to support a uniform permissioning system, Cloud Storage has uniform bucket-level access. Using this feature disables ACLs for all Cloud Storage resources: access to Cloud Storage resources then is granted exclusively through IAM.

More information: https://cloud.google.com/storage/docs/uniform-bucket-level-access

## Example of correct usage

```
google_storage_bucket: {
  example_bucket: {
    name: 'example_bucket',
    location: 'europe-north1',
    uniform_bucket_level_access: true,
    force_destroy: false,
  },
},
```

## Example of exception

```
google_storage_bucket: {
  example_bucket: {
    '//': 'TF_GCP_01', // This will make an exception to uniform_bucket_level_access being false
    name: 'example_bucket',
    location: 'europe-north1',
    uniform_bucket_level_access: false,
    force_destroy: false,
  },
},
```