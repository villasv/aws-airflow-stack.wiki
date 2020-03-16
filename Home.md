

## Features

### Automated EC2 [Lifecycle]

Every EC2 instance goes through the following stages:

1. Pending (`cfn-init`)
    1. Install Airflow + Celery
    2. Load secrets from the AWS SSM Parameter Store
    3. Depending on the instance, setup the appropriate service:
        - For scheduler instances, enable `airflow-scheduler`
        - For webserver instances, enable `airflow-webserver`
        - For celery worker instances, enable `airflow-workerset`
    4. Enable `airflow-confapply`, a sidecar that restarts airflow services if:
        - Something changes in the airflow environment variables.

[lifecycle]: https://docs.aws.amazon.com/autoscaling/ec2/userguide/AutoScalingGroupLifecycle.html

### CloudFormation [Integration][cfn-helpers]

Some template parameters are directly related to the Airflow configuration. Stack updates that change these parameters will trigger changes to each Airflow service Auto Scaling Group's Launch Configuration metadata and newer instances will be instantiated with the updated parameters. Still, old instances must have these changes propagated internally to already running services.

This is achieved leveraging the CloudFormation Helper Scripts suite. Every instance has a `cfn-hup` service that watches for metadata changes in the CloudFormation template and takes care of triggering the setup process for already running EC2 instances. This will override old configurations and thanks to the `airflow-confapply` service, restart the airflow process to pick up the new parameters with minimal impact.

[cfn-helpers]: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cfn-helper-scripts-reference.html

### Systems Manager [Integration][ssm-agent]

By using the latest Amazon Linux AMI equipped with SSM Agents, you can leverage the full capabilities of AWS Systems Manager to execute remote commands or scripts against a collection of EC2 instances. You can also use the Session Manager for quick inspections and routine operation tasks that may require CLI access to individual instances, removing the necessity of opening your security groups for public SSH connections or configuring bastion hosts for private secure access. Session Manager also works on top of IAM policies and adds auditing capabilities by logging sessions.

[ssm-agent]: https://docs.aws.amazon.com/systems-manager/latest/userguide/ssm-agent.html#sysman-install-ssm-agent

### CodeDeploy [Integration][cd-agent]

Airflow files can be easily distributed using AWS CodeDeploy, centralizing and automating the deployment operation. While being completely integrated and fast to adopt, CodeDeploy still provides all flexibility necessary to handle complex upgrading scenarios like requiring airflow services to restart or installing additional packages. The deployment scripts can rely on `systemd` to gracefully shutting down workers or peform other system operations. Subsequent instances that may be provisioned by auto scaling will naturally receive latest deployments as well.

[cd-agent]: https://docs.aws.amazon.com/codedeploy/latest/userguide/codedeploy-agent.html

### Autoscaling

### Shared File System

### Security

### High Availability
> ... is a characteristic of a system, which aims to ensure an agreed level of operational performance, usually uptime, for a higher than normal period.

### Fault Tolerance
> ... the property that enables a system to continue operating properly in the event of the failure of (or one or more faults within) some of its components.