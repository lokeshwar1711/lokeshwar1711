# Lokeshwar Reddy

**Staff Platform Engineer | AWS & Azure | DevOps & SRE**

I help teams replace manual cloud deployments with releases they can repeat and verify. I've worked in infrastructure and operations since 2016, most recently building Azure platforms with AKS and Container Apps.

**[Discuss a freelance project on LinkedIn](https://www.linkedin.com/in/lokeshwar-reddy-93064ab6/)**. Tell me what you're deploying and where you're getting stuck.

## From `terraform init` to a verified release

1. **Build the environment.** I use Terraform and OpenTofu modules to define networking, identity and container workloads across AWS and Azure.
2. **Automate delivery.** I set up GitHub Actions or Harness pipelines so teams can review infrastructure plans and approve changes before deployment.
3. **Verify and hand over.** I test from the network where the application runs, set up monitoring and document rollback steps.

## Selected work

### [AWS ECS on Fargate](https://github.com/lokeshwar1711/aws-ecs-terraform-production)

[Six Terraform modules](https://github.com/lokeshwar1711/aws-ecs-terraform-production/blob/main/main.tf) show how to run containers in private subnets behind an Application Load Balancer, with autoscaling and CloudWatch monitoring.

### [InfraTest](https://github.com/lokeshwar1711/InfraTest)

A Python CLI that checks HTTP responses, TCP connectivity and AWS permissions after deployment. The [local smoke test](https://github.com/lokeshwar1711/InfraTest/blob/main/examples/local-smoke.yaml) shows why HTTP `200` alone isn't enough: it also checks the content type and JSON body.
