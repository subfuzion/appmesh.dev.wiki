## Draft outline

* **Concepts**
    * Introducing App Mesh
        * What's a Service Mesh?
        * App Mesh Features
    * Traffic Management
        * Service Discovery
            * DNS
            * Cloud Map
        * Traffic Shaping
            * Load Balancing
            * Weighted Targets
            * Health Checks
        * Routing
            * Protocol-based
            * Path-based
    * Observability
        * Logs
        * Metrics
        * Distributed Tracing
    * Architecture
        * Data Plane
        * Control Plane
    * Core Resources
        * Virtual Service
        * Virtual Node
        * Virtual Router
        * Route
    * Roadmap
* **Simple Demo**
    * ColorApp
        * Setting Up
        * Creating a VPC
        * Creating a Cluster
        * Configuring App Mesh
        * Deploying the App
        * Viewing Logs, Metrics, and Traces
* **Blueprints**
    * Overview
    * Traffic Shaping
        * Blue-Green Deployment
        * A/B Testing
        * Canary Deployment
    * Traffic Routing
        * Protocol Support
            * Configure HTTP Services
            * Configure TCP Services
            * Configure gRPC Services
        * Path-based
            * Configure Path-based Routing
    * Observability
        * Distributed Monitoring with AWS CloudWatch Logs & Metrics
        * Distributed Tracing with AWS X-Ray
        * Distributed Monitoring with Prometheus & Grafana
        * Distributed Monitoring with Datadog
    * Compute Services
        * Connect an ECS Application
        * Connect an EKS Application
        * Connect a Fargate Application
        * Connect an EC2 Application

