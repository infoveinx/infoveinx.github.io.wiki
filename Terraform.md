# GCP

### Backend State Storage

**Set credentials variable**
```
export GOOGLE_APPLICATION_CREDENTIALS="/home/user/.gcloud/Terraform.json"
```

Optionally it may be set in the actual configuration for the state bucket as seen below.

**backends.tf**
```
terraform {
  backend "gcs" {
    bucket      = "tf-state-prd"
    prefix      = "prd"
    credentials = "/home/user/.gcloud/Terraform.json"
  }
}
```
