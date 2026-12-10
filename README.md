# Awesome-Serverless-Observability

# Top Serverless Observability Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Distributed Tracing, Cold Start Analysis & Event-Driven Debugging*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Serverless Observability**. These tools help teams understand what happens inside ephemeral, auto-scaled functions—tracing requests across async event flows, correlating logs with payloads, detecting cold starts, and diagnosing failures that are difficult to reproduce locally.

**Examples** include Dynatrace, Datadog Serverless, Lumigo, Thundra, Dashbird, New Relic, Sentry, AWS X-Ray, Honeycomb, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a solid but vendor-neutral open-source foundation rather than turnkey serverless-specific platforms. **OpenTelemetry** provides the instrumentation standard for capturing traces from Lambda and other FaaS runtimes, and **Jaeger** (now built on the OpenTelemetry Collector framework) serves as the tracing backend with service dependency graphs and performance monitoring . **Grafana Tempo** and **SigNoz** offer alternative backends. The gap versus SaaS is serverless-specific intelligence: no open-source project ships with Lumigo's cold-start dashboards, Dashbird's agentless CloudWatch ingestion, or Thundra's line-level debugging out of the box. Open-source observability for serverless is assembled, not installed.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Lumigo](https://lumigo.io/serverless/)**  
  AI-powered serverless observability with auto-instrumentation for Lambda (Node.js, Python, Java, Go, .NET), end-to-end tracing across SQS/SNS/Step Functions, payload visibility, cold start and memory metrics, and Lumigo Copilot for plain-language root cause suggestions . Default data retention is 14 days .

- **[Dashbird](https://dashbird.io/)**  
  Agentless serverless monitoring that ingests CloudWatch Logs, Metrics, and X-Ray traces via a read-only CloudFormation template—no code-level instrumentation or Lambda layers required. Automatically sets alarms for all resources and updates policies with industry best practices . Charges per invocation with no seat fees .

- **[Thundra](https://aws.amazon.com/de/blogs/apn/category/learning-levels/advanced-300/page/27/)**  
  Cloud-native observability and security platform for AWS Lambda and Fargate; combines distributed and local tracing with debugging down to the line of code, showing local variable changes during execution . Positioned for enterprises with security and compliance requirements alongside performance debugging.

- **[Datadog Serverless](https://www.datadoghq.com/)**  
  Serverless monitoring within Datadog's observability platform; correlates Lambda metrics, traces, and logs with the broader infrastructure and application telemetry. Real-time cold start tracking and invocation-level visibility.

- **[Dynatrace](https://www.dynatrace.com/)**  
  AI-driven observability with automatic serverless discovery via OneAgent; maps function dependencies and correlates serverless performance with the full stack. Strong for organizations already on Dynatrace.

- **[New Relic](https://newrelic.com/)**  
  Serverless monitoring with Lambda telemetry, distributed tracing, and error analytics integrated into New Relic's broader observability platform.

- **[Sentry](https://sentry.io/)**  
  Error monitoring with serverless SDKs for Lambda and other FaaS runtimes; strong for exception tracking and release health rather than full distributed tracing or cold start analysis.

- **[AWS X-Ray](https://docs.aws.amazon.com/xray/)**  
  AWS-native distributed tracing service that collects data from Lambda (integrated by default), API Gateway, and downstream AWS resources; generates service maps showing bottlenecks and latency spikes . Limited to AWS ecosystem and less feature-rich than third-party APM tools.

- **[Honeycomb](https://www.honeycomb.io/)**  
  Observability platform with distributed tracing and high-cardinality event analysis; useful for understanding serverless behavior patterns but not serverless-specific in its UX or metrics.

## Open-Source GitHub Projects

- **[OpenTelemetry](https://github.com/open-telemetry/opentelemetry-collector)**  
  The vendor-neutral instrumentation standard for traces, metrics, and logs. Provides SDKs and auto-instrumentation for Lambda (Node.js, Python, Java, Go, .NET) and a Collector for processing and exporting telemetry to any backend. **The foundation for self-hosted serverless observability**—not a complete platform itself, but the instrumentation layer that makes backends like Jaeger and Tempo usable with serverless functions .

- **[Jaeger](https://github.com/jaegertracing/jaeger)**  
  CNCF-graduated distributed tracing platform (Apache-2.0), now built on the OpenTelemetry Collector framework (v2). Provides trace storage, service dependency graphs, adaptive sampling, and Service Performance Monitoring . **Not serverless-specific**—requires OpenTelemetry instrumentation in Lambda functions and a backend deployment, but offers a mature open-source tracing backend with no per-invocation pricing.

- **[Grafana Tempo](https://github.com/grafana/tempo)**  
  Open-source distributed tracing backend (AGPL-3.0) that ingests OpenTelemetry traces and stores them in object storage (S3, GCS). Pairs with Grafana for visualization. Cost-efficient for high-volume trace storage; requires assembly of the collection pipeline and dashboarding.

- **[SigNoz](https://github.com/SigNoz/signoz)**  
  Open-source observability platform (Apache-2.0, open core) combining traces, metrics, and logs in a single backend powered by ClickHouse. Supports OpenTelemetry natively. Provides a unified UI as a self-hosted alternative to Datadog/New Relic, though serverless-specific features (cold start dashboards, Lambda payload inspection) require custom instrumentation and dashboards.

### Additional Strong Open-Source Options

- **OpenTelemetry Lambda Layer** — AWS-maintained Lambda layers for auto-instrumenting functions with OpenTelemetry, removing the need to bundle SDK code. The practical starting point for serverless tracing with an open-source backend.
- **AWS Distro for OpenTelemetry (ADOT)** — AWS-supported distribution of OpenTelemetry Collector and SDKs, pre-configured for Lambda and other AWS services; simplifies sending traces to X-Ray or third-party backends .
- **Prometheus + Grafana** — For Lambda metrics (invocations, errors, duration, cold starts via CloudWatch), Prometheus (with the CloudWatch exporter) and Grafana dashboards provide a self-hosted metrics monitoring foundation. Not a tracing solution, but complementary.

**Frameworks for building custom systems**: The realistic open-source path for serverless observability combines **OpenTelemetry Lambda instrumentation** (auto-instrumentation layer) with **Jaeger** or **Grafana Tempo** as the tracing backend, plus **Prometheus + Grafana** for metrics. This stack provides distributed traces, service dependency graphs, and custom dashboards—but requires you to build serverless-specific views (cold start analysis, async event correlation, payload inspection) yourself. **SigNoz** offers a more integrated experience if you prefer a single backend with traces, metrics, and logs. None of these match Lumigo's cold-start-specific UI, Dashbird's agentless setup, or Thundra's line-level debugging.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Open-source serverless observability is assembled, not turnkey**: OpenTelemetry provides instrumentation, Jaeger/Tempo provide tracing backends, and Prometheus/Grafana provide metrics—but no open-source project ships with serverless-specific dashboards for cold starts, async event flows, or payload inspection equivalent to Lumigo, Dashbird, or Thundra. Expect custom instrumentation and dashboarding work.
- **Agentless vs. agent-based matters**: Dashbird uses read-only CloudWatch access with no code changes , while Lumigo and OpenTelemetry require instrumentation (auto or manual). Evaluate operational overhead against visibility depth.
- **SaaS platforms vary in focus**: Thundra emphasizes line-level debugging and security , Lumigo emphasizes AI-assisted root cause and async tracing , Dashbird emphasizes cost-efficient agentless monitoring , and X-Ray is AWS-native with limited cross-cloud utility.
- **Pricing models differ**: Dashbird charges per invocation with no seat fees ; Lumigo and others typically charge per trace/invocation. At scale, the cost delta between SaaS and self-hosted OpenTelemetry + Jaeger can be significant, but the operational cost of self-hosting is non-trivial.

---

**Made for serverless developers, platform engineers, and SREs evaluating observability options for Lambda and event-driven architectures.**  
Let's make serverless observability more open, vendor-neutral, and honestly scoped.
