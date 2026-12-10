# Awesome Serverless Observability 🚀

![Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
</p>

<p align="right">
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

## 📊 Sector Overview & Market Dynamics

The **serverless observability market** is estimated at **$2.8B–$3.5B ARR (2024)**, growing at ~25% CAGR as enterprises migrate event-driven workloads to Lambda, Cloudflare Workers, and Azure Functions. The sector is **moderately concentrated**: the top 4 vendors (Datadog, Dynatrace, New Relic, Splunk) capture ~55% of spend, but a long tail of specialized players (Lumigo, Dashbird, Thundra, Honeycomb) serves distinct niches—cold-start intelligence, agentless ingestion, line-level debugging, and high-cardinality analytics—preventing a pure winner-take-all dynamic.

---

## 🏢 SaaS / Hosted Platforms

| Product | Pricing (Starting Tier) | Free Tier / Trial | Company Size (Valuation / ARR) | Description |
|---------|------------------------|-------------------|-------------------------------|-------------|
| **[Datadog Serverless](https://www.datadoghq.com/)** | $31/host/mo (infrastructure) + $3.10/million invocations (APM) | 14-day full trial; Free tier: 5 hosts, 1M spans/mo | **$45B market cap** / ~$2.6B ARR (2024) | Full-stack observability correlating Lambda metrics, traces, logs with infrastructure. Real-time cold-start tracking, invocation-level visibility. |
| **[Dynatrace](https://www.dynatrace.com/)** | ~$0.0022/invocation/mo (consumption) or ~$69/host/mo (host-based) | 15-day trial; Free tier: 8GB/day ingest, 1 host | **$14B market cap** / ~$1.4B ARR (2024) | AI-driven auto-discovery via OneAgent; maps function dependencies, correlates serverless with full stack. Strong for existing Dynatrace shops. |
| **[New Relic](https://newrelic.com/)** | $0.25/GB ingest (pay-as-you-go) + $49/user/mo (core users) | **Free forever**: 100 GB/mo ingest, 1 free core user, unlimited basic users | **$5.5B market cap** / ~$1.0B ARR (2024) | Lambda telemetry, distributed tracing, error analytics in unified platform. Generous free tier makes it popular for small teams. |
| **[Splunk Observability Cloud](https://www.splunk.com/en_us/software/observability-cloud.html)** | ~$15/host/mo (infrastructure) + $55/host/mo (APM) | 14-day trial; Free tier: limited to 1 GB/day via Splunk Free | **$28B market cap (part of Cisco)** / ~$4B ARR (Observability) | Enterprise-grade tracing, metrics, logs with SignalFx heritage. High-cardinality analytics, but pricing steep for serverless. |
| **[Honeycomb](https://www.honeycomb.io/)** | $13.50/million events (Classic) / $0.50/GB (Storage) | **Free forever**: 20M events/mo, 15-day retention, 1 dataset | **$1.1B valuation (2023 Series D)** / ~$100M ARR | High-cardinality event analysis for serverless patterns. Not serverless-specific UX, but powerful for debugging complex async flows. |
| **[Lumigo](https://lumigo.io/serverless/)** | $0.16/million invocations (pay-as-you-go) | **Free forever**: 50,000 invocations/mo, 14-day retention, all features | **$200M+ valuation (2022 Series B)** / ~$20M ARR | AI-powered auto-instrumentation, end-to-end tracing across SQS/SNS/Step Functions, payload visibility, cold-start dashboards, Lumigo Copilot. |
| **[Thundra](https://www.thundra.io/)** | Custom enterprise pricing (~$0.20–0.30/invocation estimated) | 14-day trial; No permanent free tier | **Acquired by CrowdStrike (2023)** / ~$15M ARR pre-acquisition | Line-level debugging with local variable inspection, distributed + local tracing, security/compliance focus for enterprise Lambda/Fargate. |
| **[Dashbird](https://dashbird.io/)** | $0.0035/invocation (pay-per-invocation, no seat fees) | **Free forever**: 500,000 invocations/mo, 7-day retention, unlimited users | **Bootstrapped / Private** / ~$5M ARR | Agentless CloudWatch ingestion via read-only CloudFormation. Auto-alarms, best-practice policies, cost-efficient for high-volume workloads. |
| **[Sentry](https://sentry.io/)** | $26/mo (Team) / $80/mo (Business) per seat + volume overages | **Free forever**: 5K errors/mo, 10K performance units, 30-day retention, 1 seat | **$3.5B valuation (2021)** / ~$300M ARR | Error monitoring with serverless SDKs; strong for exception tracking & release health, less for distributed tracing or cold-start analysis. |
| **[AWS X-Ray](https://docs.aws.amazon.com/xray/)** | $5.00/million traces recorded + $0.50/million traces scanned | **Free forever (AWS Free Tier)**: 100K traces/mo recorded, 1M traces scanned/mo | **Part of Amazon ($1.8T market cap)** | AWS-native tracing for Lambda, API Gateway, downstream services. Service maps, bottlenecks. Limited to AWS ecosystem. |

> **Sorting**: By company valuation/ARR (descending). Pricing reflects 2024–2025 public pages; always verify before purchasing.

---

## 🛠️ Open-Source GitHub Projects

| Project | GitHub_Stars | Description |
|---------|-------|-------------|
| **[Grafana](https://github.com/grafana/grafana)** | [![Stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers) **78.6K** | The leading open-source visualization platform. Pairs with Tempo, Loki, Prometheus for full serverless observability stack. |
| **[Prometheus](https://github.com/prometheus/prometheus)** | [![Stars](https://img.shields.io/github/stars/prometheus/prometheus?style=social&color=white)](https://github.com/prometheus/prometheus/stargazers) **68.5K** | CNCF-graduated metrics engine. With CloudWatch exporter, scrapes Lambda invocations, errors, duration, cold starts. |
| **[Serverless Framework](https://github.com/serverless/serverless)** | [![Stars](https://img.shields.io/github/stars/serverless/serverless?style=social&color=white)](https://github.com/serverless/serverless/stargazers) **46.9K** | The most popular framework for deploying serverless apps. Extensive plugin ecosystem for observability integrations. |
| **[SigNoz](https://github.com/SigNoz/signoz)** | [![Stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers) **32.8K** | Open-source APM (traces, metrics, logs) on ClickHouse. Native OpenTelemetry support. Unified UI alternative to Datadog/New Relic. |
| **[SST (Serverless Stack)](https://github.com/serverless-stack/sst)** | [![Stars](https://img.shields.io/github/stars/serverless-stack/sst?style=social&color=white)](https://github.com/serverless-stack/sst/stargazers) **26.5K** | Modern framework for full-stack serverless apps with built-in observability via OpenTelemetry and console. |
| **[Jaeger](https://github.com/jaegertracing/jaeger)** | [![Stars](https://img.shields.io/github/stars/jaegertracing/jaeger?style=social&color=white)](https://github.com/jaegertracing/jaeger/stargazers) **23.5K** | CNCF-graduated distributed tracing platform (v2 on OTel Collector). Service graphs, adaptive sampling, SPM. |
| **[AWS Lambda Powertools (Python)](https://github.com/awslabs/aws-lambda-powertools-python)** | [![Stars](https://img.shields.io/github/stars/awslabs/aws-lambda-powertools-python?style=social&color=white)](https://github.com/awslabs/aws-lambda-powertools-python/stargazers) **3.3K** | Structured logging, tracing, metrics utilities for Python Lambda. Reduces boilerplate for observability best practices. |
| **[OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector)** | [![Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector/stargazers) **7.9K** | Vendor-neutral collector for traces, metrics, logs. Processes and exports telemetry to any backend. Foundation for self-hosted observability. |
| **[OpenTelemetry Collector Contrib](https://github.com/open-telemetry/opentelemetry-collector-contrib)** | [![Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector-contrib?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector-contrib/stargazers) **5.1K** | Extended collector components: receivers, processors, exporters for 100+ integrations (AWS, GCP, Kafka, etc.). |
| **[Grafana Tempo](https://github.com/grafana/tempo)** | [![Stars](https://img.shields.io/github/stars/grafana/tempo?style=social&color=white)](https://github.com/grafana/tempo/stargazers) **5.6K** | Cost-efficient distributed tracing backend storing traces in object storage (S3/GCS). Pairs with Grafana for visualization. |
| **[AWS Distro for OpenTelemetry Collector](https://github.com/aws-observability/aws-otel-collector)** | [![Stars](https://img.shields.io/github/stars/aws-observability/aws-otel-collector?style=social&color=white)](https://github.com/aws-observability/aws-otel-collector/stargazers) **760** | AWS-supported OTel Collector distribution pre-configured for Lambda, ECS, EKS. Simplifies sending traces to X-Ray or third-party backends. |
| **[OpenTelemetry Operator](https://github.com/open-telemetry/opentelemetry-operator)** | [![Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-operator?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-operator/stargazers) **1.8K** | Kubernetes operator for managing OpenTelemetry Collector and auto-instrumentation. Essential for K8s-based serverless (Knative, KEDA). |
| **[AWS Lambda Powertools (TypeScript)](https://github.com/awslabs/aws-lambda-powertools-typescript)** | [![Stars](https://img.shields.io/github/stars/awslabs/aws-lambda-powertools-typescript?style=social&color=white)](https://github.com/awslabs/aws-lambda-powertools-typescript/stargazers) **1.8K** | TypeScript/JavaScript equivalent of Powertools: structured logging, tracing, metrics, idempotency, validation. |
| **[OpenTelemetry Python Contrib](https://github.com/open-telemetry/opentelemetry-python-contrib)** | [![Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-python-contrib?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-python-contrib/stargazers) **1.1K** | Auto-instrumentation packages for Python frameworks (FastAPI, Django, Flask, Lambda) — drop-in observability. |
| **[OpenTelemetry Go Contrib](https://github.com/open-telemetry/opentelemetry-go-contrib)** | [![Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-go-contrib?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-go-contrib/stargazers) **1.7K** | Go auto-instrumentation for net/http, gRPC, AWS Lambda, database drivers, and popular frameworks. |
| **[OpenTelemetry Lambda Layer](https://github.com/open-telemetry/opentelemetry-lambda)** | [![Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-lambda?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-lambda/stargazers) **431** | AWS-maintained Lambda layers for zero-code auto-instrumentation (Node.js, Python, Java, Go, .NET). Practical starting point. |
| **[OpenTelemetry JS Contrib](https://github.com/open-telemetry/opentelemetry-js-contrib)** | [![Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-js-contrib?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-js-contrib/stargazers) **950** | Node.js auto-instrumentation for Express, Fastify, AWS SDK, GraphQL, and Lambda runtime. |
| **[Testkube](https://github.com/kubeshop/testkube)** | [![Stars](https://img.shields.io/github/stars/kubeshop/testkube?style=social&color=white)](https://github.com/kubeshop/testkube/stargazers) **1.7K** | Kubernetes-native testing framework; includes observability for serverless-style workloads on K8s (Knative, KEDA). |

> **Sorting**: By GitHub_Stars (descending). GitHub_Stars fetched Dec 2024. Badges link to each repo's stargazers page.

### 🎯 Recommended Open-Source Stack for Serverless

| Layer | Recommended Components |
|-------|------------------------|
| **Instrumentation** | OpenTelemetry Lambda Layer (zero-code) or Language-specific SDKs (Python, Node, Go, Java, .NET) |
| **Collection** | OpenTelemetry Collector (or AWS Distro) → forwards to backend |
| **Tracing Backend** | **Jaeger** (mature, service graphs) or **Grafana Tempo** (cost-efficient object storage) |
| **Metrics Backend** | **Prometheus** (with CloudWatch Exporter) + **Grafana** dashboards |
| **Logs Backend** | **Grafana Loki** or **Elasticsearch/OpenSearch** |
| **Unified Platform** | **SigNoz** (traces + metrics + logs in one ClickHouse backend) |

> **Reality check**: Open-source serverless observability is **assembled, not installed**. No project ships with Lumigo's cold-start dashboards, Dashbird's agentless CloudWatch ingestion, or Thundra's line-level debugging out of the box. Expect custom instrumentation, dashboarding, and alerting work.

---

## 🤝 How to Contribute

1. **Fork** the repo
2. **Add/edit entries** in `README.md` (follow existing table format)
3. **Include**: name, link, pricing, free tier, company size (SaaS) / GitHub_Stars (OSS), 1–2 sentence description, category
4. **Submit PR** with a short explanation

⭐ **Star the repo** if you find it useful!

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Open-source serverless observability is assembled, not turnkey**: OpenTelemetry provides instrumentation, Jaeger/Tempo provide tracing backends, Prometheus/Grafana provide metrics — but no open-source project ships with serverless-specific dashboards for cold starts, async event flows, or payload inspection equivalent to Lumigo, Dashbird, or Thundra. Expect custom instrumentation and dashboarding work.
- **Agentless vs. agent-based matters**: Dashbird uses read-only CloudWatch access with no code changes, while Lumigo and OpenTelemetry require instrumentation (auto or manual). Evaluate operational overhead against visibility depth.
- **SaaS platforms vary in focus**: Thundra emphasizes line-level debugging and security, Lumigo emphasizes AI-assisted root cause and async tracing, Dashbird emphasizes cost-efficient agentless monitoring, and X-Ray is AWS-native with limited cross-cloud utility.
- **Pricing models differ**: Dashbird charges per invocation with no seat fees; Lumigo and others typically charge per trace/invocation. At scale, the cost delta between SaaS and self-hosted OpenTelemetry + Jaeger can be significant, but the operational cost of self-hosting is non-trivial.

---

## 🌟 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Serverless-Observability&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Serverless-Observability&type=date&legend=top-left)

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Serverless-Observability&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Serverless-Observability&type=date&legend=top-left)

---

## ☕ Support

If you find this curated list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with your team and network
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this list updated and comprehensive. Thank you! 🙏

---

<div align="center">

**Made for serverless developers, platform engineers, and SREs evaluating observability options for Lambda and event-driven architectures.** 🛠️

*Let's make serverless observability more open, vendor-neutral, and honestly scoped.*

</div>
