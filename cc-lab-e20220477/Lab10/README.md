# Cloud Lab 10 Submission — Infrastructure as Code

- **Student name:** Sreng Sopheakanha
- **Student ID:** e20220477
- **Learner Lab user name:** SRENG_SOPHEAKANHA
- **Where I ran Terraform** (Windows/WSL/macOS/Linux, Terraform version):
- **Date completed:** 22/12/2026

---

## Part 10.1 — AWS CloudFormation

### Stack created

![Stack resources](images/01-cf-resources.png)

![Stack outputs](images/02-cf-outputs.png)

![First instance in the browser](images/03-cf-browser.png)

### Stack updated

![Resources after the update](images/04-cf-updated-resources.png)

![Outputs after the update](images/05-cf-updated-outputs.png)

![Second instance in the browser](images/06-cf-second-browser.png)

Templates: [original](cloudformation/CloudFormation_Lab_Template.yaml) · [updated](cloudformation/CloudFormation_Lab_Updated_Template.yaml)

---

## Part 10.2 — Terraform

### S3 bucket, object and policy

![terraform apply: bucket](images/07-tf-s3-apply.png)

![terraform apply: index.html](images/08-tf-object-apply.png)

![index.html in the bucket](images/09-tf-s3-ls.png)

![Bucket policy](images/10-tf-bucket-policy.png)

### Lambda function and function URL

![terraform apply: Lambda](images/11-tf-lambda-apply.png)

![function_url output](images/12-tf-function-url.png)

![Function URL in the browser](images/13-tf-function-url-browser.png)

### EC2 instance

![Security group port 3000](images/14-tf-security-group.png)

![public_ip output](images/15-tf-public-ip.png)

![React app](images/16-tf-react-app.png)

My Terraform code: [main.tf](terraform/main.tf) · [lambda.py](terraform/lambda.py) · [index.html](terraform/index.html)

---

## Questions

1. In the CloudFormation **Changeset preview** of the update, which resources were added, and was the first instance changed or replaced? How can you tell?

The change set showed 3 resource changes: `SecondInstance` and `SecondSecurityGroup` were **Added**, and the original `Instance` was listed as **Modify** with Replacement marked as "Conditional" rather than "True". Since the action was `Modify` (not `Remove`/`Add`) and Replacement wasn't a hard "True", the first instance was updated in place rather than replaced — CloudFormation only replaces a resource when a changed property can't be updated without recreating it.

2. To remove everything in Part 10.1 you deleted one stack. What is the advantage compared with deleting each resource in the console?

Deleting the stack removes every resource it created — both EC2 instances and both security groups — in the correct dependency order with a single action, instead of me having to find and delete each resource manually one by one. It's faster, less error-prone (no risk of forgetting a resource or deleting in the wrong order and hitting a dependency error), and guarantees nothing is left behind running up charges.

3. Why did you run `terraform init` again before creating the Lambda function?

The Lambda section introduced a new provider plugin, `archive` (used by the `data "archive_file"` block to zip `lambda.py`), which Terraform hadn't downloaded yet. `terraform init` must be run again whenever the configuration references a provider that isn't already installed in the local `.terraform` folder.

4. What is stored in `terraform.tfstate`, and why must it **not** be committed to Git?

`terraform.tfstate` stores Terraform's record of every resource it manages — resource IDs, ARNs, and all their current attribute values, including the exact state of the bucket, Lambda function, instance, and security group created in this lab. It shouldn't be committed because it can contain sensitive data (IDs, ARNs, and sometimes secrets or connection details) and because it's specific to one deployment — committing it risks exposing that data publicly and causes conflicts if teammates run Terraform against the same state from different machines.

5. The `aws_s3_bucket_acl` block has a `depends_on`. What would go wrong without it?

Without `depends_on`, Terraform could try to create the ACL at the same time as (or before) the ownership controls and public access block resources, since there's no attribute-level reference forcing an order between them. If the ACL is applied before ownership is set to `BucketOwnerPreferred` or before public access is unblocked, the request fails — new buckets default to `BucketOwnerEnforced` (ACLs disabled) and Block Public Access enabled, so setting a `public-read` ACL too early throws an error like `InvalidBucketAclWithObjectOwnership` or `AccessDenied`.

6. Compare CloudFormation and Terraform: name one thing they have in common and one difference you noticed in this lab.

**In common:** both are declarative, template-based IaC tools — you describe the desired end state of your infrastructure in a file (YAML for CloudFormation, HCL for Terraform), and the tool figures out what API calls are needed to reach that state, including previewing changes before applying them (CloudFormation's Change Set vs. Terraform's `plan`/`apply` preview).

**Difference:** CloudFormation is AWS-only and fully managed by AWS (state is tracked server-side, no local state file to manage), while Terraform is cloud-agnostic and keeps its own state file (`terraform.tfstate`) locally, which I had to manage myself — and in this lab, Terraform's AWS provider also behaved differently across versions (its `aws_s3_bucket` resource made an extra API call that CloudFormation never needed, which caused the SCP permission error I had to work around).


## Clean up

- [X] Stack `cf-lab-stack` deleted.
- [X] `terraform destroy` finished with *Destroy complete*.
