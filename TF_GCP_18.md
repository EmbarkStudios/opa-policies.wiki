# TF_GCP_18

## Asset
`google_organization_iam_binding`, `google_folder_iam_binding`, `google_project_iam_binding`

## Description
Ensures that no impersonation roles (`roles/iam.serviceAccountTokenCreator` and `roles/iam.serviceAccountUser`) are used on orgs, projects or folders. These roles should be assigned to specific service accounts instead.