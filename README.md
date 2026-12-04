# ResumeIQ -- Cloud-Native AI Resume Screening System

ResumeIQ is an AI-powered resume screening application extended with a
cloud-native DevOps and DevSecOps infrastructure. The application
assists in evaluating candidate resumes against job descriptions using
NLP-based text processing and similarity techniques.

The primary focus of this project is automating the software delivery
lifecycle, from source code management and containerization to secure
deployment, orchestration, and monitoring on AWS.

Project Report: [Report](project_report/ResumeIQ_Cloud_Native_DevOps_Report.pdf)

## Architecture

![ResumeIQ Cloud-Native Architecture](images/architecture.png)

## Technology Stack

  | Category               |    Technologies |
  |---------------------- | --------- |
  Application            |    Python, Streamlit, NLP
  Source Control        |     Git, GitHub
  CI/CD               |       Jenkins
  Containerization    |       Docker
  Container Registry    |     Docker Hub
  Cloud Infrastructure   |    AWS EC2, AWS CloudFormation
  Orchestration       |       Kubernetes (K3s)
  Security Scanning    |      Trivy
  Monitoring         |        Prometheus, Grafana
  Serverless Notifications |  AWS Lambda, CloudWatch

## Project Workflow

The project implements an automated pipeline connecting development,
security validation, deployment, and monitoring.

1.  **Source Control:** Application code and configuration are
    maintained in GitHub.
2.  **Pipeline Trigger:** GitHub webhooks trigger the Jenkins pipeline
    whenever changes are pushed.
3.  **Build:** Jenkins checks out the source code and builds the Docker
    image.
4.  **Security Scanning:** Trivy scans the container image for known
    vulnerabilities before release.
5.  **Image Publication:** Validated images are tagged and pushed to
    Docker Hub.
6.  **Deployment:** Jenkins updates the Kubernetes Deployment on the AWS
    EC2-hosted K3s cluster.
7.  **Monitoring:** Prometheus collects available metrics, which are
    visualized through Grafana dashboards.
8.  **Deployment Notification:** AWS Lambda receives deployment
    information from Jenkins and records execution details in CloudWatch
    Logs.

## Key Features

-   Automated CI/CD pipeline using Jenkins and GitHub webhooks.
-   Docker-based application packaging for consistent deployments.
-   Kubernetes orchestration using K3s on AWS EC2.
-   Infrastructure provisioning through AWS CloudFormation.
-   Container vulnerability scanning integrated with Trivy.
-   Application and infrastructure monitoring using Prometheus and
    Grafana.
-   Serverless deployment notifications using AWS Lambda.
-   Centralized execution logging through Amazon CloudWatch.

## Repository Structure

``` text
.
├── app.py
├── Dockerfile
├── Jenkinsfile
├── requirements.txt
├── k8s/
│   ├── deployment.yaml
│   └── service.yaml
├── cloudformation/
│   └── template.yaml
├── terraform/
│    ├── main.tf
│    └── variables.tf
└── images/
    └── architecture.png
```


## Limitations

-   The current deployment uses a single EC2 instance and does not
    provide node-level high availability.
-   Multiple Kubernetes replicas on the same node cannot protect against
    underlying host failure.
-   Monitoring effectiveness depends on configured exporters, scrape
    targets, and metrics availability.
-   Trivy identifies known vulnerabilities but cannot guarantee complete
    application security.

## Future Improvements

-   Introduce a multi-node Kubernetes cluster for improved availability.
-   Implement automated rollback mechanisms for failed deployments.
-   Expand monitoring with alerting and application-specific metrics.
-   Strengthen infrastructure and container security practices.

## Conclusion

ResumeIQ demonstrates how an AI-enabled application can be integrated
into a cloud-native DevOps and DevSecOps workflow. By combining
automated CI/CD, containerization, Kubernetes orchestration,
infrastructure automation, vulnerability scanning, and observability,
the project establishes a repeatable and traceable deployment process on
AWS.

The project highlights the importance of treating deployment, security,
and monitoring as integral parts of application development rather than
separate operational activities.
