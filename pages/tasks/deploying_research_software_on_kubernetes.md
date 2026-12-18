---
title: Deploying research software on Kubernetes
description: How do you deploy and operate a containerised research software application on a Kubernetes cluster?
contributors: ["Shraddha Bajare"]
page_id: deploying_research_software_on_kubernetes
related_pages:
  tasks: [developing_software_as_a_service, ci_cd, testing_software, reproducible_software_environments]
quality_indicators: []
keywords: ["kubernetes", "container orchestration", "deployment", "cloud", "cloud service"]
roles: [research_software_engineer, product_owner, researcher_who_codes]
stages: [release, maintenance]
---


## How do you deploy research software on Kubernetes?

### Description

{% tool "kubernetes" %} is a platform for deploying and managing containerised applications across a cluster of computers.
It can run web applications, APIs, and computational jobs, but it does not remove the need to design, secure, and operate the software itself.

This page provides a starting point for deploying an application on an existing Kubernetes cluster.
It does not cover how to build or administer a Kubernetes cluster, which is typically the responsibility of a cloud provider or institutional platform team.

In Kubernetes, you define how you want your application to run, for example by specifying the container image, the number of application instances, and their resource requirements. 
Kubernetes automatically works to achieve and maintain this desired state, including replacing failed instances and applying configuration changes. 
This approach, known as **declarative configuration**, simplifies the deployment, updating the configuration, and ongoing management of applications.

### Considerations

- Kubernetes may be particularly useful when your organisation already provides a supported cluster, or when the application requires orchestration, scaling, or coordination of several cooperating services.
- A managed application platform or virtual machine may be simpler to operate for a small service with modest requirements.
- A Kubernetes cluster has its own access policies, storage options, network configuration, and supported workload types.
- Research applications may process sensitive data or require specialised hardware, such as GPUs, so confirm that the cluster is approved and configured to support these workloads.
- Kubernetes concepts and interfaces are shared across providers, but cluster configuration and supporting services, such as storage and ingress, can differ.
- Running an application on a cluster introduces ongoing operational responsibilities, including updates, monitoring, security, backups, and user support.

### Solutions

- Choose the simplest hosting option that meets the application's requirements, rather than adopting Kubernetes simply because it is available.
- Consult the cluster or platform administrators to establish which namespace, container registry, storage class, [Kubernetes Ingress mechanism](https://kubernetes.io/docs/concepts/services-networking/ingress/), and authentication methods you should use.
- Establish how users will access the application, what data it will store, and who will be responsible for deployment, maintenance, and support.
- Read the [developing software into a service page](./developing_software_as_a_service) for guidance on service-level decisions that apply regardless of the hosting platform.

## What should you prepare before deployment?

### Description

A [Kubernetes Workload](https://kubernetes.io/docs/concepts/workloads/) runs one or more containers created from container images and uses the cluster resources allocated to it.
The application should be packaged and configured so that it can run reliably and predictably without relying on files or settings specific to a developer's computer.

### Considerations

- The cluster must be able to retrieve the container image from its registry, using appropriate credentials if the image is private.
- Container filesystems may be replaced when a workload is restarted, so important data must be stored separately.
- Applications should send operational logs to standard output and standard error so that the cluster's logging system can collect them.
- Container images and configuration should not contain credentials or other secrets.
- The application should handle termination signals so that it can shut down cleanly during updates or when the cluster needs to reschedule it.
- The application needs realistic CPU and memory requests so that the cluster can schedule it appropriately, as well as suitable resource limits to prevent individual workloads from exhausting shared resources.
- CPU limits can throttle an application's performance, while exceeding a memory limit can cause a container to be terminated.
  Monitor representative workloads and consult your cluster documentation when choosing appropriate resource limits.

### Solutions

- Build and test a container image using the practices described in the [reproducible software environments page](./reproducible_software_environments).
- Publish a versioned container image to a registry that the cluster can access.
Use an immutable release tag or an image digest for deployment rather than relying on a mutable tag such as `latest`.
- Keep environment-specific configuration separate from the container image.
  Use a [Kubernetes ConfigMap](https://kubernetes.io/docs/concepts/configuration/configmap/) for non-sensitive configuration and the cluster's approved secret management mechanism for credentials and other sensitive information.
- Store persistent data in a persistent volume or external storage service supported by the cluster.
  Confirm how the data is backed up and how it can be restored.
- Implement health check endpoints if the application is a web service, and ensure that it can shut down cleanly.
- Run the container as a non-root user where possible, and grant it only the permissions the application needs.

## How do you describe and expose an application?

### Description

Kubernetes uses declarative configuration to describe the desired state of a [Workload](https://kubernetes.io/docs/concepts/workloads/).
For example, a [Kubernetes Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) manages a set of application replicas, while a [Kubernetes Service](https://kubernetes.io/docs/concepts/services-networking/service/) provides a stable network endpoint through which those replicas can be accessed within the cluster.

The following example demonstrates how to configure a small Web application.
The image name, port, health check paths, and resource values are illustrative and should be adapted and tested for your application and cluster.
Running two replicas is appropriate only if the application can safely operate across multiple instances, handle concurrent requests, and does not rely on essential shared state being stored exclusively in local memory or files.

### Considerations

- Use a Deployment for an application that needs to keep running, a Job for computational work that runs to completion, or a [Kubernetes CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/) for work that runs on a schedule.
- A Service provides stable network access within the cluster, but external access typically requires an additional mechanism, such as an ingress or gateway supported by the cluster.
- An Ingress resource requires an Ingress controller to handle external traffic. 
Some clusters instead provide a gateway or another platform-specific mechanism.
Kubernetes recommends Gateway API for new development, but its availability depends on your cluster.
- A readiness probe determines whether a container is ready to receive traffic, while a liveness probe can trigger a container restart if the application becomes unresponsive.
- Poorly designed probes can cause unnecessary restarts or direct requests to application instances that are not ready to receive them.
- Persistent data storage, authentication, and Transport Layer Security (TLS) require additional configuration beyond the basic Deployment and Service shown here.

### Solutions

- For a Web application, start with a Deployment and an internal Service, then work with the cluster administrator to configure external access if users need it.
- Determine appropriate resource requests and limits using measurements from representative workloads rather than copying the example values unchanged.
- Configure readiness and liveness endpoints that accurately reflect the application's operational state.
- For a Web application listening on port 8080, a minimal configuration could look like this:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: research-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: research-app
  template:
    metadata:
      labels:
        app: research-app
    spec:
      containers:
        - name: research-app
          image: registry.example.org/group/research-app:1.0.0
          ports:
            - name: http
              containerPort: 8080
          resources:
            requests:
              cpu: "250m"
              memory: "512Mi"
            limits:
              cpu: "1"
              memory: "1Gi"
          readinessProbe:
            httpGet:
              path: /health/ready
              port: http
          livenessProbe:
            httpGet:
              path: /health/live
              port: http
---
apiVersion: v1
kind: Service
metadata:
  name: research-app
spec:
  type: ClusterIP
  selector:
    app: research-app
  ports:
    - name: http
      port: 80
      targetPort: http
```

- Store the configuration in a file, for example `research-app.yaml`, and deploy it to the namespace provided for your project:

```bash
kubectl apply -f research-app.yaml
kubectl rollout status deployment/research-app
kubectl get deployments,pods,services
```

- Review application logs and cluster events to identify problems when a Workload fails to start or become ready.
Use the {% tool "kubectl" %} tool [documentation](https://kubernetes.io/docs/reference/kubectl/) for guidance on the commands supported by your Kubernetes version.
- Configure an Ingress or Gateway with TLS and any required authentication and access controls before exposing the service outside the cluster.

## How do you keep a Kubernetes deployment secure and maintainable?

### Description

Kubernetes provides mechanisms for managing access, configuration, Workload health, and application updates.
These mechanisms need to be selected and configured according to the application's requirements, the sensitivity of the data it handles, and the security and operational policies of the cluster.

### Considerations

- Kubernetes provides a mechanism called [Secrets](https://kubernetes.io/docs/concepts/configuration/secret/) for storing sensitive information, such as passwords, API keys, and access tokens. 
However, this information is only Base64-encoded and not encrypted by default when stored within Kubernetes. 
Check with your cluster administrators that encryption is enabled and that access to Secrets is restricted to authorised users and applications.
- Exposing an application through a public network endpoint increases its attack surface and the potential for unauthorised access.
- Updates can introduce changes to both the application and its data, so rolling back to a previous container image may not reverse changes such as database migrations.
- Logs and metrics may contain personal information, sensitive information, or research data and should be handled appropriately.
- Workloads requiring GPUs, large amounts of memory, or long execution times may require cluster-specific scheduling configurations or resource quotas.
- A cluster outage, exhausted resource quota, or unavailable external storage can affect the availability of the service even when the application itself is functioning correctly.

### Solutions

- Give the Workload a dedicated service account and grant it only the permissions it needs, following the principle of least privilege.
- Use the cluster's approved secret management mechanism, and never commit secret values to version control or include them in container images.
- Restrict network access where possible, and use the cluster's supported Ingress or Gateway configuration to manage external traffic securely.
- Use CI/CD to build, test, and scan container images, publish versioned artefacts, and deploy the same artefact across test and production environments.
  The [CI/CD page](./ci_cd) describes related delivery practices.
- Review rollout status, application logs, resource usage, and cluster events after each deployment to identify potential issues.
- Establish a plan for backing up and restoring persistent data, and test the restoration process before relying on it.
- Document who owns and maintains the deployment, how users can report problems, how to roll back an application update, and how the service will eventually be retired.

## Further Reading

- [Kubernetes concepts](https://kubernetes.io/docs/concepts/) introduces Kubernetes workloads and resources.
- [Kubernetes controllers](https://kubernetes.io/docs/concepts/architecture/controller/) explains how controllers reconcile the current cluster state with the state declared in resource specifications.
- [Namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/) explains how namespaces scope resources within a cluster.
- [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) explains how to manage replicated application workloads.
- [Services and networking](https://kubernetes.io/docs/concepts/services-networking/) describes service discovery and network access.
- [Gateway API](https://gateway-api.sigs.k8s.io/) is the Kubernetes project's recommended direction for new ingress and service networking features.
- [Liveness, readiness, and startup probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/) explains health checks.
- [Resource management for Pods and containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) explains resource requests and limits.
- [Kubernetes security checklist](https://kubernetes.io/docs/concepts/security/security-checklist/) provides further security guidance.
- [A Quick Introduction to Kubernetes](https://developer.skao.int/en/latest/tools/containers/kubernetes-introduction.html) from the [SKAO Developer Portal](https://developer.skao.int/en/latest/) gives a research-infrastructure perspective on workloads, scheduling, networking, and storage.

{% assign child_pages = page.child_pages | join: ', ' %}
{% if child_pages != null and child_pages != '' %}
## Tool- or Domain-Specific Tasks

This is a suggested list tool-specific sub-tasks to have a look at.

{% include section-navigation-tiles.html type="tasks" custom=child_pages sort=false col=2 %}
{% endif %}