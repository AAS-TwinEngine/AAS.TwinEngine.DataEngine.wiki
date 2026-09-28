### Who should use DataEngine?

DataEngine can be used by:

-   UI applications such as AAS Viewers that need fully populated shells or submodels

-   API consumers that want to retrieve AAS-compliant structures programmatically

-   Platform integrators building AAS (Asset Administration Shell) solutions based on IDTA standards

Consumers do not need to understand template internals or plugin storage details to use DataEngine.

### Setup overview

DataEngine is typically deployed as a containerized service and accessed via an API gateway.

#### High-level setup steps

1.  Deploy DataEngine

2.  Configure access to registries and template repositories

3.  Configure one or more Plugin services

4.  Expose DataEngine endpoints via an API gateway

#### Running DataEngine locally

The DataEngine repository provides two containerized examples under the `examples` folder:

- [Minimal example](https://github.com/AAS-TwinEngine/AAS.TwinEngine.DataEngine/tree/main/examples/AAS.TwinEngine.Minimal) for the standard DataEngine and DPP Plugin demonstrator

- [Observability example](https://github.com/AAS-TwinEngine/AAS.TwinEngine.DataEngine/tree/main/examples/AAS.TwinEngine.Observability) for the demonstrator with Grafana, Prometheus, OpenTelemetry, Docker metrics, and performance tooling

##### Minimal example

1. Clone the repository:

```
git clone https://github.com/AAS-TwinEngine/AAS.TwinEngine.DataEngine.git
```

2. Navigate to the Minimal example:

```
cd AAS.TwinEngine.DataEngine/examples/AAS.TwinEngine.Minimal
```

3. Start the services using Docker Compose:

```
docker compose up -d
```

The Minimal example includes DataEngine, the DPP Plugin, BaSyx AAS and submodel repository services, PostgreSQL, pgAdmin, and the BaSyx web UI behind an Nginx gateway. Open the UI at `http://localhost:8080/aas-ui/`.

For prerequisites, local image builds, service details, and troubleshooting, see the [Minimal example README](https://github.com/AAS-TwinEngine/AAS.TwinEngine.DataEngine/blob/main/examples/AAS.TwinEngine.Minimal/README.md).

##### Observability example

To run the observability stack, navigate to its folder instead:

```
cd AAS.TwinEngine.DataEngine/examples/AAS.TwinEngine.Observability
docker compose up -d
```

This example adds Grafana, Prometheus, OpenTelemetry, Docker resource metrics, pgAdmin, and the BaSyx web UI. It also contains separate database bulk-loader and K6 performance-test tooling. The stack exposes the DataEngine gateway at `http://localhost:8080/` and Grafana at `http://localhost:3000`.

For prerequisites, endpoints, configuration, and performance-test instructions, see the [Observability example README](https://github.com/AAS-TwinEngine/AAS.TwinEngine.DataEngine/blob/main/examples/AAS.TwinEngine.Observability/README.md).

Do not run the Minimal and Observability examples at the same time without changing their fixed container names and host ports.