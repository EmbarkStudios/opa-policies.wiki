# TF_GCP_41

## Asset

`google_container_cluster`, `google_container_node_pool`

## Description

Disallow running GKE nodes using a default service account. It is recommended to use a
dedicated service account with minimal privileges:
https://cloud.google.com/kubernetes-engine/docs/how-to/hardening-your-cluster#use_least_privilege_sa