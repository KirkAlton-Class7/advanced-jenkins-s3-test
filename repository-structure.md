# Advanced Jenkins S3 lab

Personal work on the kirk-alton branch of advanced-jenkins-s3-test.

| File | Purpose |
| --- | --- |
| [Jenkinsfile](Jenkinsfile) | The active pipeline checks out source, runs a Snyk IaC scan, initializes Terraform and creates a plan. Its final input controls optional destruction. |
| [03-s3.tf](03-s3.tf) | This file declares the frontend S3 bucket. |
| [plugins.yaml](plugins.yaml) | Plugin declarations for the Jenkins installation. |
| [naming-helpers.tf](naming-helpers.tf) | Terraform resources generate suffixes for resource names. |

See the [branch RIKB](rikb/README.md) for the source inventory and [branch evidence](rikb/evidence/personal-branch.yaml) for the source revisions.
