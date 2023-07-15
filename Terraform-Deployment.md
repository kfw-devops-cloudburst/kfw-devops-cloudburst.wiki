Terraform is an open-source infrastructure as code (IaC) software tool that enables developers to define and provision data center infrastructure using a declarative configuration language. It helps manage a wide range of service providers as well as custom in-house solutions, enabling consistent, reproducible machine environments for development, staging, and production.

# Setup
0. The Azure setup needs to be completed beforehand.
1. Download [Terraform](https://developer.hashicorp.com/terraform/downloads)
2. (at least for Windows: Move `.exe` into a folder and add it to `PATH`)

# Deploy
Initialize Terraform in the /application directory. This sets up the backend and downloads provider plugins.
`terraform init`

Optional: Generate an execution plan for Terraform. This helps in understanding what actions will be taken to achieve the desired state defined in the configuration.
`terraform plan`

Apply the changes required to reach the desired state. This command will output the planned actions and prompt for confirmation before making any changes.
`terraform apply`
