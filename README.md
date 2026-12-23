# Bowtie Controllers on AWS

A quickstart Terraform module that builds a highly available set of Bowtie
Controllers on **AWS**, then applies a starting configuration to them.

## Is this the right place?

| You want to | Use |
| --- | --- |
| Manage a Bowtie deployment you already have, on any cloud or on premises | The [Bowtie provider](https://registry.terraform.io/providers/bowtieworks/bowtie/latest/docs) |
| Build new Controllers on AWS | This module |
| Build new Controllers on Azure or Google Cloud, or start from example code on AWS | The [starter kits](https://github.com/bowtieworks/terraform-cloud-starter-kits) |

The provider does not depend on AWS or on this module. It connects to a Bowtie
Controller wherever that Controller runs, and manages policies, resources, user
and device groups, approvals, sites, DNS, and organization settings.

## Before you start

You need:

- An AWS account, with credentials that Terraform can use. Run
  `aws sts get-caller-identity` to check which account you are signed in to.
- A public Route 53 zone for the Controllers' hostnames. If you host DNS
  elsewhere, set `operate_route53 = false` on the `aws_vpc` module and create
  the records yourself.

## Example

See [`examples/quickstart`](./examples/quickstart) for Controllers in two AWS
regions. The examples use `example.com` and `rock.associates` as stand-ins for
your own domain.

## Provider version

This module requires version 0.6.0 of the Bowtie provider. Terraform allows one
version of a provider in each configuration, so features added since then are
not available in the configuration that uses this module. To use them, manage
your policies and settings from a separate Terraform configuration with the
current provider.

## License

Copyright &copy; 2023 Bowtie Works, Inc. Licensed under the Apache License 2.0.
