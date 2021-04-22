# TF_GCP_05

## Asset
`google_container_cluster`

## Description
Ensures that a GKE cluster is VPC native using `alias ip` by checking that `ip_allocation_policy` is set. 

* https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/container_cluster#ip_allocation_policy
* https://cloud.google.com/kubernetes-engine/docs/concepts/alias-ips