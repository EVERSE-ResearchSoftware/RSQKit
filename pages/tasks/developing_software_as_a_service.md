---
title: Developing research software into a service
description: How to transition from a standalone research software application to an operational service covering preparation, deployment, security, operation, and long-term sustainability.
contributors: ["Shraddha Bajare"]
page_id: developing_software_as_a_service
related_pages:
  tasks: [ci_cd, testing_software, reproducible_software_environments, software_documentation, packaging_releasing_software, deploying_research_software_on_kubernetes]
quality_indicators: []
keywords: ["cloud service", "cloud", "software as a service", "deployment", "operations"]
roles: [research_software_engineer, product_owner, researcher_who_codes]
stages: [release, maintenance]
---


## Developing research software into a service

### Description

A service makes a research software application available to users over a network, for example through a web interface, an application programming interface (API), or a hosted computational workflow. Users can access the application without installing and maintaining its full software environment themselves.

Providing research software as a service can be particularly beneficial when users need remote access to an application, a shared software environment or data, or access to computing resources (such as high-performance processors, GPUs, or large amounts of memory and storage) that are not readily available on their local machines. 
It can also lower barriers to software adoption by reducing the technical expertise and effort required to install, configure, and run the application.

A service may be hosted on a public cloud, an institutional platform, or infrastructure managed by a research group. 
Evolving a research software application into a service involves more than deploying it to a hosting environment. 
It represents a transition from distributing software for users to install and run themselves to providing an operational service where the software, its execution environment, and the underlying infrastructure are managed on behalf of users.

### Considerations

- A hosted service may not be necessary if users' needs can be met by providing a software package that users can install and run locally, a container that bundles the application with its dependencies, or a reproducible workflow that enables users to execute the computational steps in their own computing environment.
- Providing a service introduces ongoing responsibilities beyond developing the software itself. 
These include monitoring the service's availability and performance, responding to technical and security incidents, applying software and security updates, managing infrastructure and running costs, and providing user support.
- The choice of hosting provider and platform should take into account the types of data the service will handle, particularly sensitive or regulated data. 
Check your project's and institution's data management, security, and privacy requirements, as well as which hosting providers and platforms your institution approves or recommends.
- Research software is often developed through time-limited projects or relies on intermittent funding. 
Consider who will be responsible for operating and maintaining the service beyond the initial project lifetime, how its ongoing costs will be covered, and what will happen to the service, its users, and their data if funding or hosting arrangements come to an end.

### Solutions

- Identify who will use the service, what tasks they need to perform, how they will interact with the application, and what data and outputs the service will handle.
- Establish the service's requirements and constraints, including data sensitivity, anticipated usage, availability, computing and storage needs, available funding, and operational expertise.
- Consult your institution's research IT or equivalent support team to identify suitable hosting options, understand relevant institutional policies, and determine what infrastructure and operational support are available.
- Evaluate whether a hosted service is the most appropriate way to make your software available to users, compared with alternatives such as distributing an installable software package, providing a container, or sharing a reproducible computational workflow. 
- Establish who will be responsible for operating, maintaining, and supporting the service throughout its lifetime. 
Plan how ongoing costs will be covered and how the service will eventually be retired, including what will happen to users and their data, before committing to a long-term deployment.

## How do you prepare software to run as a service?

### Description

An application originally designed for a single user or to run on a local computer may make assumptions about access to local files, the ability to retain state between runs, or the permissions available to users. 
Preparing an application to run as a service requires establishing clear boundaries between users, the application, its data, and the underlying infrastructure, while ensuring that multiple users can access it securely and reliably.

### Considerations

- Different types of services, such as web applications, APIs, and services that execute long-running computational jobs, have different requirements for user interaction, performance, and scalability.
- Some research workloads take longer to complete than a typical web request can accommodate and may need to run asynchronously as background jobs.
- Local filesystems on cloud instances or containers may be temporary and should not be relied upon for persistent data storage.
- Multiple users accessing the service concurrently may compete for shared computing resources, such as memory, processor time, storage, and hardware accelerators (e.g. GPUs).
- Research outputs may need to be accompanied by information about the software version, configuration, parameters, and input data used to produce them to support research reproducibility.

### Solutions

- Separate the user interface or API from the underlying scientific computation where this makes the software easier to develop, test, operate, or scale.
- Validate user inputs and provide clear, meaningful error messages without exposing secrets, sensitive data, or internal infrastructure details.
- For long-running computational tasks, consider a job-based interface that allows users to submit jobs, monitor their progress, and retrieve results once processing is complete.
- Store persistent data in an appropriate managed or institutionally supported storage system rather than relying on the local filesystem of a container or cloud instance.
- Record relevant software versions, configuration, parameters, and data provenance alongside research outputs where this is important for interpreting or reproducing results.
- Define resource limits and, where appropriate, usage quotas to prevent individual users or workloads from exhausting resources needed by others.
- Keep environment-specific configuration separate from the application code. 
Manage sensitive information, such as passwords, API keys, and access tokens, using an approved secret management mechanism rather than embedding it in source code or container images.
- Implement appropriate authentication and authorisation mechanisms to control access to the service and its data. Follow the principle of least privilege by granting the application and its users only the permissions they need.

## How do you deploy software as a service?

### Description

Deployment is the process of making a tested version of the application available in a hosting environment where users can access it. 
A reliable and repeatable deployment process reduces manual errors, ensures consistency between environments, and makes it easier to identify which version of the software is running, introduce updates, and recover from unsuccessful deployments.

### Considerations

- The deployment approach should be appropriate for the application's computing and storage requirements, the hosting organisation's policies, and the technical and operational expertise available within the team.
- Containers can simplify packaging and deploying an application and its dependencies, but they do not remove the need to make decisions about data storage, security, networking, and ongoing operations.
- {% tool "kubernetes" %} can help orchestrate and manage containerised applications, but it introduces additional operational complexity and may not be necessary for every service. 
If you have access to a suitable cluster, see the [Kubernetes deployment page](./deploying_research_software_on_kubernetes).
- Application updates may affect existing data, user workflows, or compatibility with other software and clients that interact with the service.
- A successful build or deployment does not necessarily mean that the service functions correctly or meets users' needs in the deployed environment.

### Solutions

- Choose the simplest hosting and deployment model that meets the service's requirements, such as an institutional hosting platform, a managed application service, a virtual machine, or a container platform.
- If you are considering Kubernetes, establish whether a suitable cluster, technical expertise, and operational support are available before designing your deployment around it.
- Keep deployment configuration under version control where appropriate, and adopt [infrastructure-as-code](https://en.wikipedia.org/wiki/Infrastructure_as_code) practices to make deployment environments easier to reproduce, review, and maintain.
- Automate the building and testing of deployment artefacts through a continuous integration and delivery (CI/CD) process. 
See the [CI/CD page](./ci_cd) for guidance on automating builds, tests, and delivery.
- Assign traceable versions to deployment artefacts and avoid relying on mutable tags such as `latest` for production deployments.
- Test application and infrastructure changes in a representative staging environment that closely resembles the production environment before making them available to users.
- Establish a rollback strategy to restore a previous working version of the application if a deployment fails. 
Consider how to handle changes to databases or data formats that may not be easily reversible.
- Test the deployed service using realistic user workflows and representative data, including expected usage, failure scenarios, and access controls. 
The [testing software page](./testing_software) provides some guidance on testing.

## How do you operate and sustain the service?

### Description

Once users depend on a hosted application, operating the service involves monitoring its health and performance, responding to incidents, carrying out routine maintenance, and managing changes over time.
The level of service provided should reflect users' needs and expectations, as well as the resources, funding, and operational support your team can sustain.

### Considerations

- A service needs a named operational owner, clearly defined support responsibilities, and a clear way for users to report problems.
- Logs, metrics, and alerts are useful only if someone is available to review them, identify problems, and take appropriate action.
- Monitoring and diagnostic data may contain personal, sensitive, or research data and should be collected, stored, accessed, and retained in accordance with relevant data management and privacy requirements.
- Backups are only useful if they cover the data and components needed to recover the service and the restoration process has been tested.
- Infrastructure, storage, and computing costs may increase as the number of users, volume of data, or size and complexity of workloads grows.
- Users need sufficient notice of changes that may affect their work, including changes to application interfaces, planned downtime, or the suspension or retirement of the service.

### Solutions

- Define basic health checks and monitor the service's availability and performance, including whether users can successfully complete key workflows, rather than simply checking whether the application is running.
- Collect the logs and operational metrics necessary to identify and diagnose problems, restrict access to them appropriately, and define suitable retention periods.
- Document who is responsible for responding to alerts and incidents, how users can report issues, and how the team communicates service disruptions, outages, or planned maintenance.
- Establish regular backups of important persistent data and periodically test the restoration process to ensure that the data and service can be recovered.
- Regularly review resource usage and running costs, and configure usage limits, budgets, or alerts where available.
- Document the processes for updating dependencies, applying security fixes, and releasing application changes.
The [software documentation page](./software_documentation) describes documentation practices that can help users and operators.
- Periodically review whether the service continues to meet users' needs and whether sufficient funding, resources, and expertise are available to sustain it.
If the service is being retired, communicate the timeline to users and provide a plan for them to export their data or migrate to an alternative solution.

## Further Reading

- [The Twelve-Factor App](https://12factor.net/) describes practices for building and running services, including configuration, backing services, and logs.
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) provides security requirements for web applications and services.
- [Google SRE Book: Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/) discusses monitoring signals and how to use them to understand service behaviour.
- [Kubernetes documentation: Liveness, readiness, and startup probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/) explains health checks for applications running on Kubernetes.

{% assign child_pages = page.child_pages | join: ', ' %}
{% if child_pages != null and child_pages != '' %}
## Tool- or Domain-Specific Tasks

This is a suggested list tool-specific sub-tasks to have a look at.

{% include section-navigation-tiles.html type="tasks" custom=child_pages sort=false col=2 %}
{% endif %}
