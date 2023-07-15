# Setup
1. Terraform [herunterladen](https://developer.hashicorp.com/terraform/downloads)
2. (zumindest bei Windows: `.exe` in irgendeinen Ordner packen und zu `PATH` hinzufügen)

# Deploy
Initialize Terraform in the /application directory. This sets up the backend and downloads provider plugins.
`terraform init`

Optional: Generate an execution plan for Terraform. This helps in understanding what actions will be taken to achieve the desired state defined in the configuration.
`terraform plan`

Apply the changes required to reach the desired state. This command will output the planned actions and prompt for confirmation before making any changes.
`terraform apply`
