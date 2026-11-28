# Is your Spring Boot application ready for Kubernetes?

A successful local run proves the application can start. It does not prove that it can survive resource pressure, rolling updates, or a database outage. Before deploying a Java service, treat these six concerns as explicit architectural decisions.

## 1. Resource budgeting

A container memory limit covers the entire process: heap, metaspace, direct buffers, code cache, thread stacks and native allocations. An illustrative starting point for a Java 21 service with a 768 MiB container limit is a maximum heap percentage of 60%, leaving about 307 MiB for other allocations. That is not a universal sizing recommendation. Measure peak RSS, allocation rate, GC pauses and native memory under realistic traffic. CPU limits can throttle request processing even when the heap looks healthy.

## 2. Separate startup, readiness and liveness

Startup probes protect slow initialization. Readiness determines whether a pod should receive traffic; liveness detects a condition that a restart can actually repair. Avoid checking a shared database in liveness: an outage could restart every replica and amplify the incident. Readiness dependencies need deliberate evaluation too; making all replicas unready during a shared outage may be worse than returning a controlled error.

## 3. Coordinate graceful shutdown

With Spring Boot Actuator on the main HTTP port and the Kubernetes termination grace period configured, the following is an illustrative baseline for a Deployment container:

```yaml
terminationGracePeriodSeconds: 45
containers:
  - name: api
    image: example/api:1.0
    ports:
      - containerPort: 8080
    env:
      - name: JAVA_TOOL_OPTIONS
        value: "-XX:MaxRAMPercentage=60"
    resources:
      requests:
        cpu: "250m"
        memory: "512Mi"
      limits:
        cpu: "1"
        memory: "768Mi"
    startupProbe:
      httpGet:
        path: /actuator/health/liveness
        port: 8080
      periodSeconds: 5
      failureThreshold: 30
    readinessProbe:
      httpGet:
        path: /actuator/health/readiness
        port: 8080
      periodSeconds: 5
    livenessProbe:
      httpGet:
        path: /actuator/health/liveness
        port: 8080
      periodSeconds: 10
```

Place this fragment under spec.template.spec of a Deployment. Use a real image and tune thresholds and resource settings to observed behavior. For Spring Boot 3.x, explicitly configure:

```yaml
server:
  shutdown: graceful
spring:
  lifecycle:
    timeout-per-shutdown-phase: 25s
management:
  endpoint:
    health:
      probes:
        enabled: true
```

The lifecycle timeout applies per shutdown phase; measure total termination time rather than assuming it is capped at 25 seconds. Endpoint propagation is asynchronous. Test rolling deployment with in-flight requests; if needed budget time for a preStop hook within the termination grace period. Long-running jobs may need durable checkpoints and idempotency.

## 4. Budget database connections across replicas

Eight replicas with a HikariCP maximum pool size of 20 may consume up to 160 connections, before rollout surge and other clients. Calculate a global connection budget including autoscaling, old and new replicas during deployment, and administrative headroom. A small pool can increase waiting time; an oversized pool can overload the database. Observe acquisition latency, pending connections, transaction duration and database saturation.

## 5. Externalize configuration

Promote the same immutable image across environments. Use ConfigMaps for non-sensitive settings and Secrets or a managed secret store for credentials. Kubernetes Secrets are not encrypted simply because they are base64 encoded. Restrict access, configure encryption at rest where appropriate, and plan rotation. Environment variables are not automatically refreshed when their source changes; use an explicit reload or rollout strategy.

## 6. Measure the user request

Combine request latency distributions, error rates, saturation, JVM metrics, connection pool metrics, structured logs and distributed traces. Correlate deploy versions and trace IDs. Avoid unbounded metric cardinality and never log credentials or personal information. Define alert thresholds from service objectives rather than pod health alone.

## Production checklist

- [ ] Load test with actual CPU and memory constraints.
- [ ] Verify startup, readiness and liveness independently.
- [ ] Exercise rolling updates with live traffic.
- [ ] Set a database connection budget including rollout surge.
- [ ] Verify configuration injection, rotation and access control.
- [ ] Correlate errors and latency across service boundaries.

Kubernetes is an orchestration platform, not a substitute for application architecture.

## Official references

- [Kubernetes resource management](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Kubernetes probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)
- [Kubernetes pod lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
- [Spring Boot Actuator endpoints](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html)
- [Spring Boot graceful shutdown](https://docs.spring.io/spring-boot/reference/web/graceful-shutdown.html)
- [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
- [OpenTelemetry](https://opentelemetry.io/docs/)
