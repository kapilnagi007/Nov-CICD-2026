# Nov-CICD-2026
This Repo I will include the Docker, K8s, Terraform and CICD pipeline

# Without Docker CI Pipeline

build-test:
    name: Build and Test
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v6

      - name: Setup NodeJS
        uses: actions/setup-node@v6
        with:
          node-version: 20

      - name: Install Dependencies
        working-directory: inferno-app
        run: npm install

      - name: Run Test
        working-directory: inferno-app
        run: npm test -- --watchAll=false


# Make sure that Terraform and AWS Cli installed on your machine
For Terraform
https://developer.hashicorp.com/terraform/install#windows

For AWS CLI
https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html

# How to be configure the AWS Cli on your machine
**Verify CLI installation.**

aws --version

**Run the setup wizard.**

aws configure

**Input your details.**

AWS Access Key ID [None]: AKIAIOSFODNN7EXAMPLE

AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY

Default region name [None]: ap-south-1

Default output format [None]: json

**Test the connection**

aws sts get-caller-identity

# Terraform Commands
**Terraform init**
to install the libraries and plugins.

**Terraform fmt**
format the terraform files

**Terraform validate**
validating the terraform syntax

**Terraform plan**
blueprint of the resources to be created

**Terraform apply**
to be finalised and created the resources in the AWS Provider

**Terraform destroy**
to remove/delete the resources from the AWS Provider


