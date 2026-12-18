# Erlan Lúcio

**Staff Software Engineer · AI Platforms**

I build tools that help developers use language models in production. I work on model gateways, multi-agent workflows and the APIs that connect assistants to other tools.

I started in information security in 2015. Since then, I’ve built logistics software, chatbot tools and internal developer platforms. I care about what happens when a request fails halfway through a distributed system. Can the client tell what finished? Can the team account for the work already done?

## What I’m building

<!-- Night-Coding GIF -->
<img src="https://raw.githubusercontent.com/AVS1508/AVS1508/master/assets/Night-Coding.gif"
     align="right"
     width="400"
     alt="Night Coding" />

### [Inference Gateway](https://github.com/lucioerlan/inference-gateway)

A model can return HTTP 200, send half an answer and close the connection. How should a gateway handle that without charging twice or replaying a partial reply?

I built a streaming gateway that coordinates concurrency and spending across replicas with Valkey. It separates provider failures from client cancellations, keeps a reservation when usage is missing and exposes Prometheus metrics. A Helm chart defines autoscaling and network policies.

[Request lifecycle and cost model](https://github.com/lucioerlan/inference-gateway/blob/main/docs/design.md) · [Deployment and incident response](https://github.com/lucioerlan/inference-gateway/blob/main/docs/operations.md)

### More projects and notes

- [WhatsApp Chatbot](https://github.com/lucioerlan/Whatsapp-Chatbot) — A Node.js chatbot service with a REST API, PostgreSQL and Docker Compose.
- [Architecture diagrams](https://gist.github.com/lucioerlan/b3c3e03bf3f2586120ef3fa9232f2ecd) — C4, sequence, component and activity diagrams in PlantUML.
- [API caching and cloud costs](https://gist.github.com/lucioerlan/cc927c3109d5b2492f868a131af2eb93) — Examples of caching in Node.js and tradeoffs between database services.

## Engineering and mentoring

I work mostly with Python, TypeScript, Node.js, Kubernetes, AWS and Google Cloud. I’ve also mentored more than 50 web development students across two cohorts.

## Certifications earned

<p float="left">
  <img src="https://github.com/lucioerlan/lucioerlan/assets/67064886/5bcf3a0a-8b12-49d5-83ef-0fd8cef14d37" width="70" alt="AWS Certified Developer" />
  <img src="https://github.com/lucioerlan/lucioerlan/assets/67064886/a85ade3e-3f2e-4d29-b33d-18eec9131aea" width="70" alt="Azure Developer Associate" />
  <img src="https://github.com/lucioerlan/lucioerlan/assets/67064886/24f1e888-592f-4e0e-8350-1d9468c38850" width="70" alt="Google Cloud Engineer" />
  <img src="https://github.com/user-attachments/assets/31a35f49-4cbf-4e42-b037-79c0ab8100a9" width="75" alt="GitHub Actions Certified" />
</p>

[Belo Horizonte, Brazil · Connect on LinkedIn](https://www.linkedin.com/in/erlanlucio/) · [DEV Community](https://dev.to/erlan)
