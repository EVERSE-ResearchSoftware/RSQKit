---
title: Developing a research software application into a cloud service
description: How do you evolve a research software application into a service that people can use over a network?
contributors: ["Shraddha Bajare"]
page_id: developing_software_as_a_service
related_pages:
  your_tasks: [ci_cd, testing_software, reproducible_software_environments, software_documentation, packaging_releasing_software, deploying_research_software_on_kubernetes]
quality_indicators: []
keywords: ["cloud service", "software as a service", "deployment", "operations", "research software"]
training: []
---

## How do you develop a research software application into a cloud service?

### Description

A cloud service makes an application available to users over a network, for example through a web interface, an application programming interface (API), or a hosted computational workflow.
Users can access the application without installing and maintaining it's full software environment themselves.

The service may run on a public cloud, an institutional platform, or infrastructure managed by your research group.
Moving an application to a cloud environment does not automatically make it a service.
You also need to plan how it will be secured, operated, supported, and sustained.

### Considerations

- Users may need a shared application, remote access, or computing resources that are difficult to install or provide locally.
- Users may need to upload sensitive or regulated data, so you need to understand the applicable data-management, privacy, and institutional requirements before choosing where and how to host the service.
- A service introduces ongoing responsibilities, including monitoring, responding to incidents, applying updates, managing costs, and helping users.
- Research software may have intermittent funding or a short project lifetime, so consider who will operate the service and what will happen when it's funding or hosting ends.
- A hosted service may not be the best delivery option if users can meet their needs with a package, container, or reproducible workflow.

### Solutions

- Start by describing the users, the tasks they need to complete, and the inputs and outputs the service will handle.
- Identify constraints such as data sensitivity, expected usage, availability needs, computing requirements, funding, and the skills available to operate the service.
- Compare a hosted application with alternatives such as publishing a package, providing a container, or sharing a reproducible environment.
  The [Packaging and releasing software page](./packaging_releasing_software) and [Reproducible software environments page](./reproducible_software_environments) describe some of these alternatives.
- Agree on who owns the service, who supports users, and how the service will be funded and retired before committing to a long-term deployment.

## How do you prepare your application to run as a service?

### Description

An application designed for a single user or a local computer may assume that it can access local files, retain state between runs, or use the same permissions for every user.
A service needs clear boundaries between users, the application, it's data, and the infrastructure it runs on.

### Considerations

- A web application, an API, and a service that runs long computational jobs have different interaction, performance, and scaling requirements.
- Some research workloads take longer than a typical web request and may need to run asynchronously as jobs.
- Local filesystems on cloud instances or containers may be temporary and should not be treated as durable storage.
- Concurrent users can compete for memory, processor time, storage, accelerators, or other shared resources.
- Research outputs may need to retain information about the software version, parameters, and input data used to produce them.

### Solutions

- Separate the user interface or API from the scientific computation where this makes the software easier to test, operate, or scale.
- Validate inputs and return clear errors without exposing secrets, private data, or internal infrastructure details.
- For long-running work, consider a job-based interface that reports progress and makes results available when processing finishes.
- Store persistent data in an appropriate managed or institutionally supported storage system rather than relying on a container's writable filesystem.
- Record relevant software versions, configuration, and provenance with outputs when this is important for interpreting or reproducing research results.
- Define resource limits and, where appropriate, quotas so that one user's workload cannot exhaust resources needed by others.
- Keep environment-specific configuration outside the application code, and provide secrets through an approved secret-management mechanism rather than embedding them in source code or container images.
- Use authentication and authorisation when needed, and give the application and it's users only the access they require.

## How do you deploy the service reliably?

### Description

Deployment is the process of making a tested version of the application available in the environment where users will access it.
Repeatable deployment reduces manual errors and makes it easier to understand which version is running.

### Considerations

- The deployment approach should fit the application's resource needs, the hosting organisation's policies, and the team's operational skills.
- Containers can help package an application and it's dependencies, but they do not replace decisions about storage, security, networking, or operations.
- {% tool "kubernetes" %} can help manage containerised applications, but it may adds operational complexity and which is not required for every service.
  If you have access to a suitable cluster, see the [Kubernetes deployment task](./deploying_research_software_on_kubernetes).
- Application updates can affect stored data, user workflows, or compatibility with existing clients.
- A successful build or deployment does not by itself show that the service works correctly for users.

### Solutions

- Choose the simplest hosting model that meets the service's requirements, such as an institutional platform, a managed application service, a virtual machine, or a container platform.
- If you are considering Kubernetes, check that the cluster and the expertise to operate it are available before designing around it.
- Keep deployment configuration under version control where appropriate, and use infrastructure-as-code practices when they make environments easier to reproduce and review.
- Build and test deployment artifacts through a continuous integration and delivery process.
  See the [CI/CD page](./ci_cd) for guidance on automating builds, tests, and delivery.
- Tag released artifacts with traceable versions, and avoid relying on mutable tags such as `latest` for production deployments.
- Test changes in a representative staging environment before releasing them to users.
- Plan how to roll back an application release and how to handle database or data-format changes that cannot be rolled back automatically.
- Test the deployed service with realistic workflows, including failure cases, access controls, and the data users are expected to process.
  The [Testing software page](./testing_software) provides further guidance on testing.

## How do you operate and sustain the service?

### Description

Once users depend on a hosted application, you need to keep track of it's health and have a plan for incidents, maintenance, and changes.
The level of service you promise should match the resources and support your team can sustain.

### Considerations

- A service needs a named operational owner and a clear way for users to report problems.
- Logs, metrics, and alerts are useful only when someone can review them and respond to relevant problems.
- Monitoring and diagnostic data can contain personal, sensitive, or research data and should be collected and retained appropriately.
- Backups are only useful if you know what needs to be restored and have tested the restoration process.
- Usage, storage, and compute costs can change as the number of users or size of workloads grows.
- Users need notice when you change interfaces, suspend the service, or retire it.

### Solutions

- Define basic health checks and monitor whether users can complete the service's important workflows, not only whether a process is running.
- Collect the minimum logs and operational metrics needed to diagnose problems, protect access to them, and set a retention period.
- Document who responds to alerts, how users report issues, and how the team communicates outages or planned maintenance.
- Set up backups for important persistent data and periodically test that it can be restored.
- Review resource use and costs, and set limits or alerts where available.
- Document how you update dependencies, apply security fixes, and release application changes.
  The [Software documentation page](./software_documentation) describes documentation practices that can help users and operators.
- Review whether the service is still useful, funded, and supportable.
  If it is ending, communicate the timeline and provide a plan for users to export their data or move to another solution.

## References

- [The Twelve-Factor App](https://12factor.net/) describes practices for building and running services, including configuration, backing services, and logs.
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) provides security requirements for web applications and services.
- [Google SRE Book: Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/) discusses monitoring signals and how to use them to understand service behaviour.
- [Kubernetes documentation: Liveness, readiness, and startup probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/) explains health checks for applications running on Kubernetes.
