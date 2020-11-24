
#### My Local Installation Steps + Setup
- Install [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html)
- Install [Homebrew](https://docs.brew.sh/Installation)
- Install latest version of Terraform. [tfenv](https://github.com/tfutils/tfenv) is also helpful if you need multiple TF versions.
- Configure [Github SSH Key](https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/connecting-to-github-with-ssh)
- Create repo directory structure
- Install and configure SourceTree to manage GIT via UI
- Install PyCharm & configure Terraform plugin

#### AWS Setup
- Log into AWS Console and create an [Access Key](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html#Using_CreateAccessKey)
-  Install and configure latest version of [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-quickstart.html)
   -  Note: profile saved to `~/.aws/credentials/` is automatically saved as `[default]` -- this can be change

#### Github SSH Access
- Configure [Github SSH Key](https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/connecting-to-github-with-ssh)

#### Terraform Setup
- Install Terraform [v.12 or above](https://docs.brew.sh/Installation)
- Clone repo, and update `provider.tf` to match what is listed in `~/.aws/credentials/`
```
provider "aws" {
  region = var.region
  profile = "coalfire"
}
```

#### Terraform Deploy
> Deployment is configured for the `us-west-2` region, under the `coalfire` AWS CLI profile. Terraform code is mirrored to what was listed in the PoC requirements, no other changes other then `profile` are needed.

Run the following from `/` on the `main` branch
- `terraform init`
- `terraform plan` [optional]
- `terraform apply`


#### Helpful Links
- https://stackoverflow.com/questions/51196693/terraform-how-to-create-multiple-aws-subnets-from-one-resource-block
- https://medium.com/appgambit/terraform-aws-vpc-with-private-public-subnets-with-nat-4094ad2ab331
- https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/key_pair
- http://2ninjas1blog.com/terraform-assigning-an-aws-key-pair-to-your-ec2-instance-resource/
- https://devops4solutions.medium.com/provisioning-ec2-key-pairs-with-terraform-2ecd587c91d
- https://medium.com/@devopslearning/aws-iam-ec2-instance-role-using-terraform-fa2b21488536
- https://hands-on.cloud/terraform-recipe-managing-aws-vpc-creating-public-subnet/

