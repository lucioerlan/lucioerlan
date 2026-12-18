![Erlan Lúcio · Software Engineering Specialist · AI platforms and distributed systems](./assets/engineering.png)

I’m Erlan Lúcio, a software engineering specialist at Grupo Boticário. I started my career in information security in 2015. Since then, I’ve worked on logistics software, chatbot development tools and internal platforms for engineering teams.

## AI platforms and software engineering

**Python · TypeScript · Node.js · Kubernetes · AWS · Google Cloud · Azure**

- Development of an LLM gateway with LiteLLM and Apigee, integrating models available through Vertex AI and Azure AI Foundry.
- Implementation of multi-agent workflows, from the visual editor to the services responsible for orchestration and execution state.
- Integration of AI assistants with internal tools through MCP and development of RAG workflows for document retrieval.
- Collaboration with development and security teams on application access, vulnerability management and code reviews.

## Personal projects

These six repositories document my own implementations. Each includes a Helm chart, architecture decisions and a guide for operating the service on Kubernetes.

### [Inference Gateway](https://github.com/lucioerlan/inference-gateway) · Streaming

**What if a model disconnects after sending the first token?** A Node.js gateway coordinates admission and spend across replicas using Valkey. It keeps a partial reply intact and reserves the cost when final usage is missing.

[Design](https://github.com/lucioerlan/inference-gateway/blob/main/docs/design.md) · [Helm](https://github.com/lucioerlan/inference-gateway/tree/main/chart) · [Operations](https://github.com/lucioerlan/inference-gateway/blob/main/docs/operations.md)

### [Model Policy Plane](https://github.com/lucioerlan/model-policy-plane) · AI security

**Can the model call a tool on behalf of this workload?** A Go authorizer checks the workload identity, tenant, destination and data classification. Signed policy bundles support shadow comparisons and gradual enforcement.

[Design](https://github.com/lucioerlan/model-policy-plane/blob/main/docs/design.md) · [Helm](https://github.com/lucioerlan/model-policy-plane/tree/main/chart) · [Operations](https://github.com/lucioerlan/model-policy-plane/blob/main/docs/operations.md)

### [Tenant Retrieval](https://github.com/lucioerlan/tenant-retrieval) · Data governance

**What happens when two teams reuse a document ID?** PostgreSQL row policies isolate records. The API combines lexical and vector rankings, returns revisioned citations and abstains when evidence is weak.

[Design](https://github.com/lucioerlan/tenant-retrieval/blob/main/docs/design.md) · [Helm](https://github.com/lucioerlan/tenant-retrieval/tree/main/chart) · [Operations](https://github.com/lucioerlan/tenant-retrieval/blob/main/docs/operations.md)

### [Inference Telemetry](https://github.com/lucioerlan/inference-telemetry) · Observability

**How many HTTP 200 responses actually finish?** A Go canary times first content and checks the final stream marker. Prometheus measures error budget consumption. OpenTelemetry traces connect failures to specific phases.

[Design](https://github.com/lucioerlan/inference-telemetry/blob/main/docs/design.md) · [Helm](https://github.com/lucioerlan/inference-telemetry/tree/main/chart) · [Operations](https://github.com/lucioerlan/inference-telemetry/blob/main/docs/operations.md)

### [Inference Ledger](https://github.com/lucioerlan/inference-ledger) · FinOps

**Why did a provider invoice change after the day closed?** A PostgreSQL journal accounts for delayed events, rate changes and corrections. Token spend and infrastructure costs from reviewed OpenCost exports stay separate.

[Design](https://github.com/lucioerlan/inference-ledger/blob/main/docs/design.md) · [Helm](https://github.com/lucioerlan/inference-ledger/tree/main/chart) · [Operations](https://github.com/lucioerlan/inference-ledger/blob/main/docs/operations.md)

### [Model Release Gate](https://github.com/lucioerlan/model-release-gate) · Model delivery

**Can a better average hide a regression for one group?** Paired evaluations compare quality, privacy, cost and latency. An Argo workflow uses those results to gate a KServe canary, check live metrics and roll back a change.

[Design](https://github.com/lucioerlan/model-release-gate/blob/main/docs/design.md) · [Helm](https://github.com/lucioerlan/model-release-gate/tree/main/chart) · [Operations](https://github.com/lucioerlan/model-release-gate/blob/main/docs/operations.md)

## Engineering and mentoring

I mentored web development students in the 2023 and 2024 cohorts of Grupo Boticário’s Desenvolve program. We worked on applications with React.js and Node.js, automated testing and observability in distributed systems.

## Certifications earned

<p float="left">
  <img src="https://github.com/lucioerlan/lucioerlan/assets/67064886/5bcf3a0a-8b12-49d5-83ef-0fd8cef14d37" width="70" alt="AWS Certified Developer" />
  <img src="https://github.com/lucioerlan/lucioerlan/assets/67064886/a85ade3e-3f2e-4d29-b33d-18eec9131aea" width="70" alt="Azure Developer Associate" />
  <img src="https://github.com/lucioerlan/lucioerlan/assets/67064886/24f1e888-592f-4e0e-8350-1d9468c38850" width="70" alt="Google Cloud Engineer" />
  <img src="https://github.com/user-attachments/assets/31a35f49-4cbf-4e42-b037-79c0ab8100a9" width="75" alt="GitHub Actions Certified" />
</p>

[Belo Horizonte, Brazil · Connect on LinkedIn](https://www.linkedin.com/in/erlanlucio/) · [DEV Community](https://dev.to/erlan)
