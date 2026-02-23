---
type: Notes
title: GCP Terraform
tags: []
---

1. Objective
The goal is to transition from manual infrastructure management to Infrastructure as Code (IaC). You will practice importing existing "unmanaged" resources into Terraform, modularizing your code for reusability, securing your state file in a remote backend (Cloud Storage), and utilizing community modules from the Terraform Registry to build networking components.

2. Architecture
The architecture consists of a hub-and-spoke module pattern where the root configuration orchestrates specialized modules for Compute and Storage.

Root Module: Manages the provider, remote backend, and the VPC network.

Instances Module: Manages Compute Engine VMs (imported and new).

Storage Module: Manages the GCS bucket used for the Terraform backend.

Networking: A VPC with two distinct subnets across different zones, protected by a firewall rule.

1. Implementation Steps
Phase 1: Environment Setup
Create Directory Structure: In Cloud Shell, run mkdir -p modules/instances modules/storage.

```bash
touch main.tf variables.tf
mkdir -p modules/instances modules/storage
touch modules/instances/instances.tf modules/instances/outputs.tf modules/instances/variables.tf
touch modules/storage/storage.tf modules/storage/outputs.tf modules/storage/variables.tf
```

Define Variables: In variables.tf (root), modules/instances/variables.tf, and modules/storage/variables.tf, add:

region (default: us-west4)

zone (default: us-west4-c)

project_id (your Project ID)

```hcl
variable "region" {
  default = "us-west4"
}

variable "zone" {
  default = "us-west4-c"
}

variable "project_id" {
  default = "qwiklabs-gcp-01-299bda6fbecc"
}
```



Configure Provider: In the root main.tf, add the google provider block referencing your variables.

```hcl
terraform {
  required_providers {
    google = {
      source  = "hashicorp/google"
      version = "~> 4.0"
    }
  }
}

provider "google" {
  project = var.project_id
  region  = var.region
  zone    = var.zone
}
```

 Run terraform init.

Phase 2: Importing Existing VMs

<div align="center">

![image](../Images/Media/image.png)

</div>


Reference Module: Add module "instances" { source = "./modules/instances" } to your root main.tf.

Code the Resources: In modules/instances/instances.tf, define two google_compute_instance resources (tf-instance-1 and tf-instance-2).

Tip: Use the details (Machine Type, Image) found in the Console.

Include allow_stopping_for_update = true and the empty startup script provided.'

```hcl
## instance.tf

resource "google_compute_instance" "tf-instance-1" {
  name         = "tf-instance-1"
  machine_type = "e2-micro" # Check console to confirm
  zone         = var.zone

  boot_disk {
    initialize_params {
      image = "debian-11-bullseye-v20251209" 
    }
  }

  network_interface {
    network = "default"
  }

  metadata_startup_script = <<-EOT
        #!/bin/bash
    EOT

  allow_stopping_for_update = true
}

resource "google_compute_instance" "tf-instance-2" {
  name         = "tf-instance-2"
  machine_type = "e2-micro" # Check console to confirm
  zone         = var.zone

  boot_disk {
    initialize_params {
      image = "debian-11-bullseye-v20251209"
    }
  }

  network_interface {
    network = "default"
  }

  metadata_startup_script = <<-EOT
        #!/bin/bash
    EOT

  allow_stopping_for_update = true
}
```

Import: Run the import commands:

```bash
terraform import module.instances.google_compute_instance.tf-instance-1 5470324853851118534
terraform import module.instances.google_compute_instance.tf-instance-2 7512354951516478406
```

Sync: Run terraform plan and terraform apply.

Phase 3: Remote Backend & Scaling
Create Bucket: In modules/storage/storage.tf, define the google_storage_bucket with name tf-bucket-275331.

```hcl
resource "google_storage_bucket" "storage" {
  name          = "tf-bucket-275331"
  location      = "US"
  force_destroy = true
  uniform_bucket_level_access = true
}
```

Deploy Bucket: Call the storage module in root main.tf, then terraform apply.

```hcl
## main.tf

terraform {
  required_providers {
    google = {
      source  = "hashicorp/google"
      version = "~> 4.0"
    }
  }
}

provider "google" {
  project = var.project_id
  region  = var.region
  zone    = var.zone
}

module "instances" {
  source     = "./modules/instances"
  project_id = var.project_id
  region     = var.region
  zone       = var.zone
}

module "storage" {
  source = "./modules/storage"
}
```

Again , run terraform init and terraform apply

Migrate State: Add the terraform { backend "gcs" {...} } block to your root main.tf. Run terraform init and type yes to migrate the local state to the cloud.

```hcl
## main.tf

terraform {
  backend "gcs" {
    bucket  = "tf-bucket-275331"
    prefix  = "terraform/state"
  }
  required_providers {
    google = {
      source  = "hashicorp/google"
      version = "~> 4.0"
    }
  }
}

provider "google" {
  project = var.project_id
  region  = var.region
  zone    = var.zone
}

module "instances" {
  source     = "./modules/instances"
  project_id = var.project_id
  region     = var.region
  zone       = var.zone
}

module "storage" {
  source = "./modules/storage"
}
```

Run terraform init. and u can see the state created in the bucket we specify earlier.

<div align="center">

![image](../Images/Media/image%20(1).png)

</div>



Update Instances: In the instances module, change machine types to e2-standard-2 and add the third instance tf-instance-133607. apply the changes.

```hcl
## instance.tf

resource "google_compute_instance" "tf-instance-1" {
  name         = "tf-instance-1"
  machine_type = "e2-standard-2" # Check console to confirm
  zone         = var.zone

  boot_disk {
    initialize_params {
      image = "debian-11-bullseye-v20251209" 
    }
  }

  network_interface {
    network = "default"
  }

  metadata_startup_script = <<-EOT
        #!/bin/bash
    EOT

  allow_stopping_for_update = true
}

resource "google_compute_instance" "tf-instance-2" {
  name         = "tf-instance-2"
  machine_type = "e2-standard-2" # Check console to confirm
  zone         = var.zone

  boot_disk {
    initialize_params {
      image = "debian-11-bullseye-v20251209"
    }
  }

  network_interface {
    network = "default"
  }

  metadata_startup_script = <<-EOT
        #!/bin/bash
    EOT

  allow_stopping_for_update = true
}

resource "google_compute_instance" "tf-instance-133607" {
  name         = "tf-instance-133607" # New instance
  machine_type = "e2-standard-2"
  zone         = var.zone

  boot_disk {
    initialize_params {
      image = "debian-cloud/debian-11"
    }
  }

  network_interface {
    network = "default"
  }

  metadata_startup_script = <<-EOT
        #!/bin/bash
    EOT

  allow_stopping_for_update = true
}
```

Destroy the third instance

- **Edit** `modules/instances/instances.tf`: Delete the entire resource block for `tf-instance-133607`.

- **Apply the changes**: terraform apply



Phase 4: Registry Networking & Security
VPC Module: In root main.tf, add the terraform-google-modules/network/google module (version 10.0.0).

Define subnet-01 (10.10.10.0/24) and subnet-02 (10.10.20.0/24).

Re-connect VMs: Go back to modules/instances/instances.tf. Update the network_interface of your VMs to point to the new VPC and respective subnets.

```hcl
## main.tf

terraform {
  backend "gcs" {
    bucket  = "tf-bucket-275331"
    prefix  = "terraform/state"
  }
  required_providers {
    google = {
      source  = "hashicorp/google"
      version = "~> 4.0"
    }
  }
}

provider "google" {
  project = var.project_id
  region  = var.region
  zone    = var.zone
}

module "instances" {
  source     = "./modules/instances"
  project_id = var.project_id
  region     = var.region
  zone       = var.zone
}

module "storage" {
  source = "./modules/storage"
}

module "test-vpc-module" {
  source       = "terraform-google-modules/network/google"
  version      = "10.0.0"
  project_id   = var.project_id
  network_name = "tf-vpc-234944"
  routing_mode = "GLOBAL"

  subnets = [
    {
      subnet_name   = "subnet-01"
      subnet_ip     = "10.10.10.0/24"
      subnet_region = var.region
    },
    {
      subnet_name   = "subnet-02"
      subnet_ip     = "10.10.20.0/24"
      subnet_region = var.region
    }
  ]
}
```

```json
## instance.tf
resource "google_compute_instance" "tf-instance-1" {
  name         = "tf-instance-1"
  machine_type = "e2-standard-2" # Check console to confirm
  zone         = var.zone

  boot_disk {
    initialize_params {
      image = "debian-11-bullseye-v20251209" 
    }
  }

  network_interface {
    network    = "tf-vpc-234944"
    subnetwork = "subnet-01"
  }

  metadata_startup_script = <<-EOT
        #!/bin/bash
    EOT

  allow_stopping_for_update = true
}

resource "google_compute_instance" "tf-instance-2" {
  name         = "tf-instance-2"
  machine_type = "e2-standard-2" # Check console to confirm
  zone         = var.zone

  boot_disk {
    initialize_params {
      image = "debian-11-bullseye-v20251209"
    }
  }

  network_interface {
    network    = "tf-vpc-234944"
    subnetwork = "subnet-02"
  }

  metadata_startup_script = <<-EOT
        #!/bin/bash
    EOT

  allow_stopping_for_update = true
}

```

Firewall: In root main.tf, add a google_compute_firewall resource:

Network: tf-vpc-234944

Allow: Protocol tcp, Port 80

Source Ranges: ["0.0.0.0/0"]

```hcl
## main.tf

...... add below

resource "google_compute_firewall" "tf-firewall" {
  name    = "tf-firewall"
  network = "projects/${var.project_id}/global/networks/tf-vpc-234944"

  allow {
    protocol = "tcp"
    ports    = ["80"]
  }

  source_ranges = ["0.0.0.0/0"]
}
```

Finalize: Run terraform apply to push the final configuration.

