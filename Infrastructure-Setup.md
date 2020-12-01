# 0. Local requirements* 
*  Install terraform: `brew install terraform`
*  Install terragrunt: `brew install terragrunt`
*  Install helm: `brew install helm`
*  [Install the GCP CLI](https://cloud.google.com/sdk/docs) 
*  Install Kubernetes CLI: brew install kubectl 

***Note, local installation of utilities assumes Mac OS.**

# 1. Create a GCP project
This is a manual process using the GCP Web UI. Note the project name after you have created it.

# 2. Create a GCP service account for Terraform
As Terraform will be provisioning infrastructure in the cloud for us, we need a service account with appropriate permissions that it can use. The service account can be created via the GCP Web UI or the GCP CLI.

### Service Account via GCP CLI
The following commands were modified from this [Padok blog post](https://www.padok.fr/en/blog/kubernetes-google-cloud-terraform-cluster).

*  Enable required service APIs
```
gcloud services enable compute.googleapis.com
gcloud services enable servicenetworking.googleapis.com
gcloud services enable cloudresourcemanager.googleapis.com
gcloud services enable container.googleapis.com
gcloud services enable sqladmin.googleapis.com
gcloud services enable dataflow.googleapis.com
```
* Create a service account (service account name is `terraform-gke` in this instance)
```
gcloud iam service-accounts create terraform-gke
```
* Grant various roles to the service account
```
gcloud projects add-iam-policy-binding <project_name> --member serviceAccount:terraform-gke@<project_name>.iam.gserviceaccount.com --role roles/container.admin
gcloud projects add-iam-policy-binding <project_name> --member serviceAccount:terraform-gke@<project_name>.iam.gserviceaccount.com --role roles/compute.admin
gcloud projects add-iam-policy-binding <project_name> --member serviceAccount:terraform-gke@<project_name>.iam.gserviceaccount.com --role roles/iam.serviceAccountUser
gcloud projects add-iam-policy-binding <project_name> --member serviceAccount:terraform-gke@<project_name>.iam.gserviceaccount.com --role roles/resourcemanager.projectIamAdmin
gcloud projects add-iam-policy-binding <project_name> --member serviceAccount:terraform-gke@<project_name>.iam.gserviceaccount.com --role roles/iam.serviceAccountCreator
gcloud projects add-iam-policy-binding <project_name> --member serviceAccount:terraform-gke@<project_name>.iam.gserviceaccount.com --role roles/iam.serviceAccountDeleter
gcloud projects add-iam-policy-binding <project_name> --member serviceAccount:terraform-gke@<project_name>.iam.gserviceaccount.com --role roles/cloudsql.admin
```
* Download credentials to use the GCP API
```
gcloud iam service-accounts keys create terraform-gke-keyfile.json --iam-account=terraform-gke@<project_name>.iam.gserviceaccount.com
```
* Save the credentials file in the base project directory under the `.credentials` folder. **Make sure that the `.credentials` folder has been added to `.gitignore`.**

# 3. Set up cloud storage for Terraform state
The commands in this section were also modified from the same [Padok blog post](https://www.padok.fr/en/blog/kubernetes-google-cloud-terraform-cluster). This step can also be done using the GCP Web UI, or via the GCP CLI.

### Setting up Terraform state storage via the GCP CLI
* Create the bucket to use for storage. Note that the bucket name must be unique across all of GCP. 
```
gsutil mb -p <project_name> -c standard -l <location> gs://bucket-name/
```
* Activate object versioning on the bucket
```
gsutil versioning set on gs://terraform-state-tmprovider/
```
* Grant read/write permission on the bucket for the service account
```
gsutil iam ch serviceAccount:<service_account_name>@<project_name>.iam.gserviceaccount.com:legacyBucketWriter gs://bucket-name/
```
* Create a `terraform.ft` file in the `.credentials/` directory
```
terraform {
  backend "gcs" {
    credentials = "./terraform-gke-keyfile.json"
    bucket      = "bucket-name"
    prefix      = "terraform/state"
  }
}
```

# 4. Request appropriate quota increases (if necessary)
To increase quotas, see [Google's instructions](https://cloud.google.com/compute/quotas)
* nvidia-tesla-k80 in your zone/region -- (12)
* GPUs (all regions) -- (12)
* Static IP addresses -- (20)
* In-use IP addresses (global -- (20)
* In-use IP addresses in your region -- (20)
* CPUs (all regions) -- (125)
* CPUs for project region -- (125)
* Persistent Disk Standard (GB) in your region -- 40,000 GB (40 TB)

# 5. Install Terraform plugins
* [Terraform provider SQL plugin](https://github.com/odedniv/terraform-provider-sql)


# 6. Create a service account for Cloud Dataflow
* Create a service account (service account name is `dataflow-user` in this instance)
```
gcloud iam service-accounts create dataflow-user
```
* Grant various roles to the service account
```
gcloud projects add-iam-policy-binding <project_name> --member serviceAccount:dataflow-user@<project_name>.iam.gserviceaccount.com --role roles/datastore.user
gcloud projects add-iam-policy-binding <project_name> --member serviceAccount:dataflow-user@<project_name>.iam.gserviceaccount.com --role roles/dataflow.admin
gcloud projects add-iam-policy-binding <project_name> --member serviceAccount:dataflow-user@<project_name>.iam.gserviceaccount.com --role roles/storage.objectAdmin
gcloud projects add-iam-policy-binding <project_name> --member serviceAccount:dataflow-user@<project_name>.iam.gserviceaccount.com --role roles/storage.objectCreator
gcloud projects add-iam-policy-binding <project_name> --member serviceAccount:dataflow-user@<project_name>.iam.gserviceaccount.com --role roles/iam.serviceAccountUser

```
* Download credentials for the dataflow-user service account
```
gcloud iam service-accounts keys create dataflow-user-keyfile.json --iam-account=dataflow-user@<project_name>.iam.gserviceaccount.com
```


# 7. Create a service account for BigQuery
* Create a service account (service account name is `bigquery` in this instance)
```
gcloud iam service-accounts create bigquery
```
* Grant various roles to the service account
```
gcloud projects add-iam-policy-binding <project_name> --member serviceAccount:bigquery@<project_name>.iam.gserviceaccount.com --role roles/bigquery.user
```
* Download credentials for the datastore-user service account
```
gcloud iam service-accounts keys create bigquery-keyfile.json --iam-account=bigquery@<project_name>.iam.gserviceaccount.com



