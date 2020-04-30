Welcome to the aws-devsecops-workshop wiki!

# Introduction
In this workshop we will build a pipeline for a sample WordPress site in a stack. We will explore how to validate, lint and test templates, and dive deeper in tools that help you enforce compliance and quickly perform security root case analysis, together with your development pipeline, for a full DevSecOps CI/CD.

The overall architecture looks something like this:

![Pipeline Architecture](https://github.com/aws-samples/aws-devsecops-workshop/blob/master/resources/DevSecOps%20Pipeline.png)

The example to run through during the workshop is deploying Wordpress to a single EC2 instance. Yes, it is quite naive, but it lets us cover clearly many different topics. Initially the CloudFormation will have many mistakes, and the goal is to solve them as we go through the workshop. The steps I’ve started writing are as follows:

	1. Run cfn-validate-template and find an environment variable that we declared the key but no value;
	2. Set-up cfn_nag and realise that the security group attached to the instance opens every port to every address;
	3. Introduce Taskcat (deploying to a single region for the sake of time). Taskcat detects that the instance is not being linked to any VPC;
	4. Talk about the importance of AWS Config and continuous evaluation of security controls. Using the simple scenario of making sure we always have advanced monitoring enabled in our instances, we have our resources noncompliant and use Config to remediate this. More on this later;
	5. Add a manual approval stage between a test environment and the production environment. This lets have soak testing and have Config evaluating the resources in the test stage;
	6. Amazon Detector gives us a lot of extra information about security vulnerabilities in the production environment. We will leave it on to further analyse the environment and explain here the importance of continuous monitoring, CloudTrail, GuardDuty, etc.
	7. We have an end-to-end pipeline working and give some next steps - p.e. deploying a highly available Wordpress architecture through this pipeline.

![Pipeline Execution](https://github.com/aws-samples/aws-devsecops-workshop/blob/master/resources/Pipeline%20Execution.png)


# Current Resources
The templates are available and have been open sourced: `https://github.com/aws-samples/aws-devsecops-workshop-code`

The Hugo workshop built so far is available here: `http://aws-devsecops-workshop.s3-website-eu-west-1.amazonaws.com/`
