---
title: Deploying research software on Kubernetes
description: How do you deploy and operate a containerised research software application on a Kubernetes cluster?
contributors: ["Shraddha Bajare"]
page_id: deploying_research_software_on_kubernetes
related_pages:
  your_tasks: [developing_software_as_a_service, ci_cd, testing_software, reproducible_software_environments]
quality_indicators: []
keywords: ["kubernetes", "container orchestration", "deployment", "cloud", "research software"]
training: []
---

## How do you deploy research software on Kubernetes?

### Description

Kubernetes is a platform for deploying and managing containerised applications across a cluster of computers.
It can run web applications, APIs, and computational jobs, but it does not remove the need to design, secure, and operate the software itself.

This page gives you a starting point for deploying an application to an existing Kubernetes cluster.
It does not explain how to build or administer a Kubernetes cluster, which is usually the responsibility of a cloud provider or institutional platform team.
You describe the state you want, and Kubernetes controllers work to reconcile the running workloads with that declared state.
This means you can update the configuration without manually specifying every change needed from the previous state.

### Considerations

- Kubernetes may be useful when your organisation already provides a supported cluster, or when the application needs orchestration, scaling, or several cooperating services.
- A managed application platform or virtual machine may be simpler to operate for a small service with modest requirements.
- A Kubernetes cluster has it's own access policies, storage options, network configuration, and supported workload types.
- Research applications may process sensitive data or need specialised hardware, such as GPUs, so confirm that the cluster is approved and configured for those workloads.
- Kubernetes concepts and interfaces are shared across providers, but cluster setup and external services such as storage and ingress can differ.
- Running an application on a cluster creates operational work for updates, monitoring, security, backups, and support.

### Solutions

- Start with the simplest hosting option that meets the application's needs, and avoid adopting Kubernetes only because it is available.
- Ask the cluster or platform administrators which namespace, container registry, storage class, ingress mechanism, and authentication methods you should use.
- Agree how users will access the application, which data it will store, and who will be responsible for deployment and support.
- Read the [Developing a research software application into a cloud service page](./developing_software_as_a_service) for service-level decisions that apply regardless of the hosting platform.

## What should you prepare before deployment?

### Description

A Kubernetes workload runs a container image and uses cluster resources made available to it.
The application should be packaged and configured so that it can run predictably without relying on files or settings from a developer's computer.

### Considerations

- The cluster must be able to retrieve the image from it's registry, including any credentials required for a private image.
- Container filesystems may be replaced when a workload is restarted, so important data must be stored separately.
- Applications should send operational logs to standard output and standard error so that the cluster's logging system can collect them.
- Container images and configuration must not contain credentials or other secrets.
- The application should handle termination signals so that it can stop cleanly during updates or when the cluster needs to reschedule it.
- The application needs realistic CPU and memory requests so the cluster can schedule it, and limits to prevent one workload from exhausting shared resources.
- CPU limits can throttle an application, while exceeding a memory limit can cause a container to be terminated.
  Monitor representative workloads and consult your cluster documentation when choosing limits.

### Solutions

- Build and test a container image using the practices in the [Reproducible software environments page](./reproducible_software_environments).
- Publish a versioned image to a registry that the cluster can access.
  Use an immutable release tag or image digest for a deployment rather than relying on a tag such as `latest`.
- Keep environment-specific configuration separate from the image.
  Use a ConfigMap for non-sensitive configuration and the cluster's approved secret-management approach for credentials.
- Store persistent data in a volume or external storage service supported by the cluster.
  Confirm how that data is backed up and restored.
- Implement health endpoints if the application is a web service, and handle termination cleanly.
- Run the container as a non-root user where possible, and use only the permissions the application needs.

## How do you describe and expose an application?

### Description

Kubernetes uses declarative configuration to describe the desired state of a workload.
For example, a Deployment manages a set of application replicas, while a Service provides a stable network address for those replicas inside the cluster.

The following example describes a small web application.
The image name, port, health-check paths, and resource values are examples that you must adapt and test for your application and cluster.
Two replicas are appropriate only if the application can safely serve concurrent requests and does not keep required state only in local memory or files.

### Considerations

- Use a Deployment for an application that should keep running, and use a Job or CronJob for finite or scheduled computational work.
- A Service provides stable in-cluster access, but external access usually requires an ingress or gateway configured by the cluster administrator.
- An Ingress resource needs an Ingress controller to handle external traffic; some clusters instead provide a gateway or another platform-specific mechanism.
  Kubernetes recommends Gateway API for new development, but availability depends on your cluster.
- A readiness probe controls when a workload can receive traffic, while a liveness probe can restart a workload that is stuck.
- Poorly designed probes can cause unnecessary restarts or send requests to an application that is not ready.
- Persistent data, authentication, and TLS require configuration beyond the basic Deployment and Service shown here.

### Solutions

- Start with a Deployment and an internal Service, then work with the cluster administrator to configure external access if users need it.
- Adjust the resource requests and limits using measurements from representative workloads rather than copying the example values unchanged.
- Configure readiness and liveness endpoints that reflect the application's actual state.
- For a web application listening on port 8080, a minimal configuration can look like this:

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

- Store the configuration in a reviewed file, for example `research-app.yaml`, and deploy it to the namespace provided for your project:

```bash
kubectl apply -f research-app.yaml
kubectl rollout status deployment/research-app
kubectl get deployments,pods,services
```

- Check application logs and cluster events when a workload does not become ready.
  Use the [kubectl documentation](https://kubernetes.io/docs/reference/kubectl/) for commands supported by your Kubernetes version.
- Configure an ingress or gateway with TLS and any required authentication before exposing the service outside the cluster.

## How do you keep a Kubernetes deployment secure and maintainable?

### Description

Kubernetes provides mechanisms for managing access, configuration, workload health, and updates.
You still need to choose and configure these mechanisms according to the sensitivity of your data and the policies of the cluster.

### Considerations

- Kubernetes Secrets are not automatically a complete secrets-management solution.
  By default, their values are base64 encoded, so check whether encryption at rest and suitable access controls are enabled for your cluster.
- A public network endpoint increases the ways an application can be accessed and attacked.
- Updates can change both the application and it's data, so a rollback of the container image may not reverse a database migration.
- Logs and metrics may contain user information or research data.
- GPU, high-memory, and long-running workloads may require cluster-specific scheduling or quotas.
- A cluster outage, exhausted quota, or unavailable external storage can affect the service even when the application image is healthy.

### Solutions

- Give the workload a dedicated service account and only the permissions it needs.
- Use the cluster's approved secrets mechanism, and never commit secret values to source control or include them in an image.
- Restrict network access where possible, and use the cluster's supported ingress or gateway configuration for external traffic.
- Use CI/CD to test and scan images, publish versioned artefacts, and deploy the same artefact through test and production environments.
  The [CI/CD page](./ci_cd) describes related delivery practices.
- Review rollout status, application logs, resource use, and cluster events after a deployment.
- Plan how to back up and restore persistent data, and test the process before relying on it.
- Document who owns the deployment, how to report problems, how to roll back an application update, and when the service will be retired.

## References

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
