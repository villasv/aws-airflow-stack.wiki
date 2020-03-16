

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

### CloudFormation [Integration]

Some template parameters are directly related to the Airflow configuration. Stack updates that change these parameters will trigger changes to each Airflow service Auto Scaling Group's Launch Configuration metadata and newer instances will be instantiated with the updated parameters. Still, old instances must have these changes propagated internally to already running services.

This is achieved leveraging the CloudFormation Helper Scripts suite. Every instance has a `cfn-hup` service that watches for metadata changes in the CloudFormation template and takes care of triggering the setup process for already running EC2 instances. This will override old configurations and thanks to the `airflow-confapply` service, restart the airflow process to pick up the new parameters with minimal impact.

[integration]: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cfn-helper-scripts-reference.html

### Autoscaling

### Shared File System

### Integrated CodeDeploy

### Integrated Systems Manager

### Security

### High Availability
> ... is a characteristic of a system, which aims to ensure an agreed level of operational performance, usually uptime, for a higher than normal period.

### Fault Tolerance
> ... the property that enables a system to continue operating properly in the event of the failure of (or one or more faults within) some of its components.