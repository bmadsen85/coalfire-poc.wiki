
#### My Local MacOS Installation Steps + Setup
- Install [Homebrew](https://docs.brew.sh/Installation)
- Install [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html)
- Install latest version of Terraform. [tfenv](https://github.com/tfutils/tfenv) is also helpful if you need multiple TF versions.
- Configure [Github SSH Key](https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/connecting-to-github-with-ssh)
- Create repo directory structure
- Install and configure [SourceTree](https://www.sourcetreeapp.com/) to manage GIT via UI
- Install [PyCharm](https://www.jetbrains.com/pycharm/) & configure [Terraform](https://plugins.jetbrains.com/plugin/7808-hashicorp-terraform--hcl-language-support) plugin

---------

#### AWS Setup
- Log into AWS Console and create an [Access Key](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html#Using_CreateAccessKey)
-  Install and configure latest version of [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-quickstart.html)
   -  Note: profile saved to `~/.aws/credentials/` is automatically labeled `[default]` -- this can be change

---------

#### Github SSH Access
- Configure your [Github SSH Key](https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/connecting-to-github-with-ssh)

---------

#### Terraform Setup
- Install Terraform [v.12 or above](https://www.terraform.io/downloads.html)
- Clone repo: `git@github.com:bmadsen85/coalfire-poc.git` & update `provider.tf` to match what is listed in your `~/.aws/credentials/` file
```
provider "aws" {
  region = var.region
  profile = "coalfire"
}
```
- If a Key Pair is **not** already present, you will need to create one and update the following:
```
resource "aws_key_pair" "coalfire-poc-ec2" {
  key_name   = "coalfire-poc-ec2"
  public_key = "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDPSrgPRWfzFfNRHaOd1KYWjJEmvCPR7JD7j0Sp8OhI+QMMupkUOwJRa6/92eCSCyZ8r2wfI7xHCmJ47Mq70SUYNwjKq3kUcNLtP8sDjm1v3U6k10mFiO6vmeLtm7wzm5Xdvo62iRq4Xw6XfXLkSzN0OYdZEO2dTfBr4McYaKd6XOTr80Cx73WjtURJ64kZdlZ74QYXR4G+t0WQ3jz/vU1LK2EQkP3bwsUMHiT1DrYRf3AN5dYRYyNGf0WUWnrlGxjXj5544D11q45RnN/7FYtwbL/aceeL7HRDdTRXdwmH8cG0fHi2TNCI73fWzE3EhQBCZDnsK9mRnwZKC3gZjIhB coalfire-poc-ec2"
}
```
- If a Key Pair is already present in the AWS account, and you have the PEM saved locally, simply remove the above resource and correct the `key_name` entries below to match the previously created key name.
```
resource "aws_instance" "redhat-public" {
  ami = "ami-01e78c5619c5e68b4" /*--Red Hat Enterprise Linux version 8--*/
  instance_type = "t2.micro"
  subnet_id = aws_subnet.public_subnet.0.id
  key_name = "coalfire-poc-ec2"
```
```
resource "aws_instance" "redhat-private" {
  ami = "ami-01e78c5619c5e68b4" /*--Red Hat Enterprise Linux version 8--*/
  instance_type = "t2.micro"
  subnet_id = aws_subnet.private_subnet.0.id
  key_name = "coalfire-poc-ec2"
```

- Above `aws_key_pair` config is located at `./modules/base/main.tf`. Information and troubleshooting tips can be found in the [HelpFul Links](https://github.com/bmadsen85/coalfire-poc/wiki/Coalfire-:-Proof-of-Concept-Information#helpful-links) Section.

---------

#### Terraform Deploy
> Deployment is configured for the `us-west-2` region, using the `coalfire` AWS CLI profile. Terraform code is mirrored to what was listed in the PoC requirements. No other changes other then `profile` and possible `aws_key_pair` are required.

Run the following from `/` on the `main` branch
- `terraform init`
- `terraform plan` [optional]
- `terraform apply`

#### Output

```
module.base.aws_vpc.vpc: Creation complete after 6s [id=vpc-07645fb7417ea95da]
module.base.aws_subnet.public_subnet[1]: Creating...
module.base.aws_subnet.public_subnet[0]: Creating...
module.base.aws_subnet.private_subnet[0]: Creating...
module.base.aws_internet_gateway.ig: Creating...
module.base.aws_route_table.private: Creating...
module.base.aws_subnet.private_subnet[1]: Creating...
module.base.aws_security_group.default: Creating...
module.base.aws_route_table.public: Creating...
module.base.aws_route_table.public: Creation complete after 1s [id=rtb-0bc661e283b9ae3df]
module.base.aws_route_table.private: Creation complete after 1s [id=rtb-03e604c4ae2b73bcc]
module.base.aws_subnet.private_subnet[1]: Creation complete after 1s [id=subnet-0541cde5ef77b3b61]
module.base.aws_subnet.private_subnet[0]: Creation complete after 1s [id=subnet-0afdd813f1c98bf43]
module.base.aws_route_table_association.private[1]: Creating...
module.base.aws_route_table_association.private[0]: Creating...
module.base.aws_instance.redhat-private: Creating...
module.base.aws_subnet.public_subnet[0]: Creation complete after 1s [id=subnet-017d42e7721913c8d]
module.base.aws_instance.redhat-public: Creating...
module.base.aws_subnet.public_subnet[1]: Creation complete after 2s [id=subnet-0a0ed991640dc05cb]
module.base.aws_route_table_association.public[0]: Creating...
module.base.aws_route_table_association.public[1]: Creating...
module.base.aws_route_table_association.private[1]: Creation complete after 1s [id=rtbassoc-042082f256a424083]
module.base.aws_route_table_association.private[0]: Creation complete after 1s [id=rtbassoc-0dc60c7fe6c9b4d1c]
module.base.aws_internet_gateway.ig: Creation complete after 2s [id=igw-088ef5266aa2c23e6]
module.base.aws_route.public_internet_gateway: Creating...
module.base.aws_route_table_association.public[1]: Creation complete after 0s [id=rtbassoc-0c036cee86f726fc4]
module.base.aws_route_table_association.public[0]: Creation complete after 0s [id=rtbassoc-0c86b189a4b068486]
module.base.aws_security_group.default: Creation complete after 5s [id=sg-0f5722608edb44826]
module.base.aws_route.public_internet_gateway: Creation complete after 3s [id=r-rtb-0bc661e283b9ae3df1080289494]
module.base.aws_instance.redhat-private: Still creating... [10s elapsed]
module.base.aws_instance.redhat-public: Still creating... [10s elapsed]
module.base.aws_instance.redhat-private: Still creating... [20s elapsed]
module.base.aws_instance.redhat-public: Still creating... [20s elapsed]
module.base.aws_instance.redhat-private: Still creating... [30s elapsed]
module.base.aws_instance.redhat-public: Still creating... [30s elapsed]
module.base.aws_instance.redhat-private: Still creating... [40s elapsed]
module.base.aws_instance.redhat-public: Still creating... [40s elapsed]
module.base.aws_instance.redhat-private: Still creating... [50s elapsed]
module.base.aws_instance.redhat-public: Still creating... [50s elapsed]
module.base.aws_instance.redhat-public: Creation complete after 55s [id=i-03eb73f4f56877d8b]
module.base.aws_instance.redhat-private: Creation complete after 55s [id=i-0638309020024263c]

Apply complete! Resources: 16 added, 0 changed, 0 destroyed.

```
---------

#### Terminal Screenshot
![](https://github.com/bmadsen85/coalfire-poc/blob/main/screenshot/terminal-screenshot.png)

---------

#### Helpful Links
- https://stackoverflow.com/questions/51196693/terraform-how-to-create-multiple-aws-subnets-from-one-resource-block
- https://medium.com/appgambit/terraform-aws-vpc-with-private-public-subnets-with-nat-4094ad2ab331
- https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/key_pair
- http://2ninjas1blog.com/terraform-assigning-an-aws-key-pair-to-your-ec2-instance-resource/
- https://devops4solutions.medium.com/provisioning-ec2-key-pairs-with-terraform-2ecd587c91d
- https://medium.com/@devopslearning/aws-iam-ec2-instance-role-using-terraform-fa2b21488536
- https://hands-on.cloud/terraform-recipe-managing-aws-vpc-creating-public-subnet/
- https://registry.terraform.io/modules/terraform-aws-modules/alb/aws/latest
- https://medium.com/cognitoiq/terraform-and-aws-application-load-balancers-62a6f8592bcf

