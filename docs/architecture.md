# Architecture — a4r0n-host

## Runtime Topology

```mermaid
graph TB
    subgraph Edge
        LB[Load Balancer]
        Auth[AuthN/Z]
    end

    subgraph Compute
        Scheduler[Scheduler]
        Pod1[Isolated Pod / VM 1]
        Pod2[Isolated Pod / VM 2]
    end

    subgraph Data
        Secrets[Secrets Manager]
        Logs[Centralized Logs]
        Metrics[Metrics]
    end

    LB --> Auth
    Auth --> Scheduler
    Scheduler --> Pod1
    Scheduler --> Pod2
    Pod1 --> Secrets
    Pod1 --> Logs
    Pod1 --> Metrics
```

## Key Layers

1. **Ingress**: TLS, authentication, rate limiting, WAF-style rules
2. **Scheduler**: Places workloads onto isolated runtimes
3. **Runtime**: Hardened container or microVM with restricted capabilities
4. **Observability**: Unified telemetry for security and operations
5. **Control Plane**: Deployment, scaling, and policy management
