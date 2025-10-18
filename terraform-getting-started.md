# Getting Started with Terraform

This guide shows you how to install Terraform and use it to create and manage a simple Docker container.  

You will learn how to install Terraform, write a basic configuration, apply it to provision infrastructure, and destroy it when finished.

## Prerequisites

- [Terraform](https://www.terraform.io/downloads.html) **version 1.9.5** or later  
- [Docker](https://docs.docker.com/get-docker/) installed and running locally  
- Internet access  
- Familiarity with basic command-line operations  

## Install Terraform

Download the Terraform binary for your operating system from [Terraform.io](https://www.terraform.io/downloads.html) and follow the installation instructions.

Verify the installation:

```shell
$ terraform -version
Terraform v1.9.5
```

## Create a Working Directory

To keep your files organized, create a directory for your Terraform configuration.

```shell
$ mkdir terraform-demo
$ cd terraform-demo
```

## Write the Configuration

Create a new file named main.tf.

```shell
$ touch main.tf
```

Paste the following code into the file.

```hcl
terraform {
  required_providers {
    docker = {
      source = "kreuzwerker/docker"
    }
  }
}

provider "docker" {
  host = "unix:///var/run/docker.sock"
}

resource "docker_image" "nginx" {
  name = "nginx:latest"
}

resource "docker_container" "nginx" {
  image = docker_image.nginx.image_id
  name  = "training"
  ports {
    internal = 80
    external = 80
  }
}
```

## Initialize Terraform

Initialize the working directory. Terraform downloads the Docker provider plugin.

```shell
$ terraform init
```

**Example output:**
```bash
Initializing the backend...
Initializing provider plugins...
- Finding latest version of kreuzwerker/docker...
- Installing kreuzwerker/docker v3.6.2...
- Installed kreuzwerker/docker v3.6.2
Terraform has been successfully initialized!
```

## Apply the Configuration

Apply the configuration to create the Docker image and container.

```shell
$ terraform apply
```

When prompted to confirm, type yes.

**Example output:**

```vbnet
Plan: 2 to add, 0 to change, 0 to destroy.
...
docker_image.nginx: Creation complete after 12s 
docker_container.nginx: Creation complete after 1s
Apply complete! Resources: 2 added, 0 changed, 0 destroyed.
```

## Destroy the Infrastructure

Destroy the container and image to clean up your environment.
```shell
$ terraform destroy
```

When prompted, type yes.

**Example output:**

```vbnet
Plan: 0 to add, 0 to change, 2 to destroy.
...
docker_container.nginx: Destruction complete after 0s
docker_image.nginx: Destruction complete after 0s
Destroy complete! Resources: 2 destroyed.
```

## Next Steps

In this guide, you installed Terraform, wrote a simple configuration, and provisioned and destroyed a Docker container.

Next, explore more complex examples in the [Terraform Docker Provider documentation](https://registry.terraform.io/providers/kreuzwerker/docker/latest/docs). You can also learn how to manage multiple containers or networks to expand your configurations.
