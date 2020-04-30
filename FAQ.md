## What aspect of DevSecOps is covered in this workshop?

For now it is focusing on DevSecOps on the CFN and Infrastructure front. Going forward, we will add tabs and subchapters. It could start with this, and then add notes on the App Development side as well. Most DevSecOps workshops are quite narrow in focus. Being part of the DevOps Immersion Day, we want to cover more content, and each customer can focus on the bits more of interest to them.

With the approach of shifting left, we are recommending IaC to be a part of Code Repository. Thus code repos will have Application code, IaC, Configs, and is a single source of truth. This would lead / compel us to have mechanisms in Pipeline to ensure the CFN’s used for Deployment, go through the process of linting / security checks. May be in a separate pipeline than the pipeline deploying Appln code, if the pipeline is posting the qualified CFN’s into Service Catalog. If the deployments not happening via pipelines, then may need a separate pipeline to process CFN linting, but need to have mechanisms to ensure the CFN’s utilized across orgs are automatically scanned for vulnerabilities.
 
That being said, we need to cover the topic broadly & highlight the different use-cases. Thus the workshop procedure may pursue 1 approach, but theoretically, would be good to mention the other approaches so that a reader gets a broad knowledge. We don’t need to boil the ocean, but list the important considerations.


## Why is Wordpress used?

We chose Wordpress just for the simplicity and general relevance. Deploying a simple 3 tier web app is something most of our customers do, and more often then not it starts with a monolith. So many of them know Wordpress, that going through that makes it quite easy to map the concepts to their own 3 tier web apps and environments. It is also a fairly small stack that makes it possible to understand everything that is going on as we gamify parts of it.


## How is validating a template DevSecOps?

We want the pipeline to fail as fast as possible if it is to fail, so it lets us do a quick check before starting with everything else.


## On the GitHub repo ReadMe there is a mention of Code Guru. Are we going to use this? 

The goal of this workshop is to be modular. If we would like to focus on the app dev side of things, then Code Guru would be used. If we look at deploying containers, then ECR Image Scanning will be used. 


## What does the enforcing compliance chapter actually cover?
For Compliance detection, we want to select 4 – 8 AWS Config “[Managed Rules](https://docs.aws.amazon.com/config/latest/developerguide/managed-rules-by-aws-config.html)”. Using Managed Rules (instead of going the process of showing them how to create custom rules) allows to highlight just how many managed rules already exist and quickly incorporating them.
 
For Compliance notifications, we want to leverage SNS -> SQS or Email, so that participants can experience the plumbing in action.
 
For Compliance remediation, we can configure Config-Remediation for all (or a subset) of the Config Rules that we include.

```
ec2-instance-no-public-ip
ec2-instances-in-vpc
rds-instance-public-access-check
rds-snapshots-public-prohibited
codebuild-project-envvar-awscred-check
codebuild-project-source-repo-url-check
alb-http-to-https-redirection-check
vpc-default-security-group-closed
vpc-sg-open-only-to-authorized-ports
iam-policy-no-statements-with-admin-access
ebs-snapshot-public-restorable-check
s3-account-level-public-access-blocks
s3-bucket-blacklisted-actions-prohibited
s3-bucket-logging-enabled
s3-bucket-public-read-prohibited
s3-bucket-public-write-prohibited
s3-bucket-server-side-encryption-enabled
```

## How long does the workshop take; What permissions do I need to run everything; What if I’m at an AWS event, can I run this and how; What if I need to create an account?

This module is part of an Immersion Day. Instructions will be provided on the Immersion Day Website.