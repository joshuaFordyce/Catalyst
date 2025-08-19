🚀 TrinoCatalyst: Infrastructure as Code for Trino Catalogs
TrinoCatalyst is a Terraform module for declarative management of Trino catalogs. It allows you to define, provision, and update your Trino data sources as code, enabling a modern GitOps workflow for your data lakehouse.

By treating your Trino catalogs as infrastructure, you can version control changes, automate deployments, and ensure consistency across your environments, from development to production.

✨ Key Features
Declarative Catalog Management: Define your catalogs (e.g., Hive, Iceberg, Delta Lake) using a simple Terraform HCL (HashiCorp Configuration Language) configuration file.

Version Control: Track every change to your catalogs in Git, providing a complete audit trail.

Automated Deployments: Use terraform apply to safely and consistently deploy or update catalogs across Trino clusters.

Centralized Configuration: Keep all catalog connection details, properties, and secrets in a single, managed repository.

Extensible: Easily add support for new Trino connectors by extending the module's resource block.

🛠️ Getting Started
Prerequisites
Terraform CLI: Ensure you have Terraform v1.0 or later installed.

Trino Cluster: Access to a running Trino cluster (e.g., Starburst Enterprise, TrinoDB).

A Terraform Provider for Trino: TrinoCatalyst assumes you have a configured Terraform provider for Trino. The module will be built on this.

Quick Start
Create a new Terraform directory and a main.tf file.

Add the TrinoCatalyst module and a provider block for your Trino cluster.

Terraform

# main.tf

terraform {
  required_providers {
    # Replace 'trino' with the name of your specific Trino Terraform provider
    trino = {
      source  = "your-trino-provider/trino"
      version = "~> 1.0"
    }
  }
}

# Configure the provider with your Trino cluster details
provider "trino" {
  host     = "your_trino_host:8443"
  username = "your_username"
  password = "your_password" # Consider using secrets for production
}

# Use the TrinoCatalyst module to manage a Hive catalog
resource "trino_catalog" "my_hive_catalog" {
  name = "hive"
  properties = {
    "connector.name" = "hive"
    "hive.metastore.uri" = "thrift://your-hive-metastore:9083"
    "hive.s3.aws-access-key" = "your_access_key"
    "hive.s3.aws-secret-key" = "your_secret_key"
  }
}

# Use the TrinoCatalyst module to manage an Iceberg catalog
resource "trino_catalog" "my_iceberg_catalog" {
  name = "iceberg_catalog"
  properties = {
    "connector.name" = "iceberg"
    "iceberg.catalog.type" = "rest"
    "iceberg.rest-catalog.uri" = "http://your-rest-catalog-uri"
  }
}
Run the Terraform commands to initialize, plan, and apply the configuration.

Bash

terraform init       # Initialize the Terraform project
terraform plan       # Preview the changes to be applied
terraform apply      # Apply the changes and create the catalogs
📚 Module Reference
The trino_catalog resource block is the core of TrinoCatalyst. It accepts the following arguments:

name (String, Required): The name of the catalog in Trino.

properties (Map of Strings, Required): A map of all properties required by the Trino connector. Refer to the Trino connector documentation for a full list of valid properties.

🤝 Contributing
We welcome contributions! If you have a new Trino connector you'd like to support or a feature you'd like to add, please feel free to open a pull request.