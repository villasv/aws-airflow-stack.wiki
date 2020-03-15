

## Features

### Automated EC2 Setup
Every EC2 instance is going 
1. Install Airflow + Celery
2. Hook up systemd services

One among 
- airflow-scheduler
- airflow-webserver
- airflow-workerset

Plus a helper service `airflow-confwatch` that restarts currently running airflow services.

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