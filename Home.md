

## Features

### Automated EC2 Lifecycle
Every EC2 instance has the following lifecycle:

1. Pending
    1. Install Airflow + Celery, load secrets from SSM
    2. Depending on the instance, setup the correct service:
        - If `turbine-scheduler`, enable `airflow-scheduler`
        - If `turbine-webserver`, enable `airflow-webserver`
        - If `turbine-workerset`, enable `airflow-workerset`
    3. Enable `airflow-confwatch`, a sidecar that restarts currently running airflow services if:
        - If shomething changes in the airflow environment variables.

### Autoscaling

### Shared File System

### Integrated CodeDeploy

### Integrated CloudFormation

### Integrated Systems Manager

### Security

### High Availability
> ... is a characteristic of a system, which aims to ensure an agreed level of operational performance, usually uptime, for a higher than normal period.

### Fault Tolerance
> ... the property that enables a system to continue operating properly in the event of the failure of (or one or more faults within) some of its components.