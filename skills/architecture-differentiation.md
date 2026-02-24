# Skill: Architecture Differentiation for Elastic Metrics

**Skill area:** Technical positioning  
**Prerequisites:** `discovery-discipline.md`  
**Time to complete this skill:** 40 minutes

---

## Objective

To articulate the architectural reasons why Elastic Metrics produces different outcomes than competitor approaches — without relying on marketing claims or unverifiable benchmarks.

Architecture is the only durable basis for differentiation. Pricing changes. Features ship. But the fundamental design of a system determines what problems it can and cannot solve structurally, and that is where Elastic's position is strongest.

---

## What Good Looks Like

A technically credible architecture conversation:

- Starts with the customer's architecture, not Elastic's
- Identifies the specific structural constraint in the customer's current setup
- Explains the Elastic architectural approach to that constraint in terms the customer's team can evaluate
- Does not claim superiority on metrics that cannot be independently verified by the customer
- Lands on a testable hypothesis: "If we run a POC against your actual data with your actual cardinality profile, here is what we expect you to see, and here is how we'll measure it"

---

## Core Architectural Differentiators

### 1. Unified Data Platform vs. Purpose-Built Metrics Store

**What competitors do:**  
Datadog, Mimir, Thanos, and Cortex are purpose-built for metrics. Logs, traces, and metrics live in separate systems, separate storage backends, and often separate query languages. Incident investigation requires tool-hopping.

**What Elastic does:**  
Elastic stores metrics, logs, traces, and profiling data in a single platform. The query layer (ES|QL, Kibana Lens) operates across data types. This is an architectural decision with operational consequences.

**Where this matters:**  
- Incident investigation that requires correlating a latency spike (metric) with a specific error log and a slow trace — Elastic handles this in one query surface
- Teams that want to avoid maintaining separate Grafana, Loki, Tempo, and Mimir/Thanos stacks
- Organizations consolidating observability spend to reduce per-tool licensing and integration maintenance

**How to explain it:**  
"Most metrics backends are optimized for one data type. Elastic is optimized for correlation across data types. Whether that's the right trade-off depends on your use case — but if your engineers are switching between four tools during an incident, the integration cost is real even if it doesn't show up as a line item."

---

### 2. TSDB Storage Engine

**What competitors do:**  
Traditional Elasticsearch stored metrics as flat documents. Prometheus-native systems use a custom time-series format optimized for write throughput at the cost of query flexibility. Datadog uses a proprietary store.

**What Elastic does:**  
Elastic's TSDB (Time Series Data Stream) storage mode uses a purpose-built compression and indexing strategy for time-series data. Metrics stored in TSDB mode use significantly less storage than generic document indexing. Downsampling is a first-class operation: high-resolution data can be automatically rolled up to lower resolutions over configurable time windows.

**Where this matters:**  
- Customers with large retention windows who cannot afford to store full-resolution data for months
- Customers with high-cardinality environments where storage cost is a function of series count times retention
- Customers who want automated data lifecycle management without building a separate pipeline

**How to explain it:**  
"TSDB mode changes how Elastic indexes and compresses time-series data. Combined with downsampling, it means you can retain a longer signal at lower resolution without paying for full-resolution storage across the full window. The trade-off is that you're making a decision up front about what resolution is sufficient for your long-tail queries — which is a trade-off every system makes, but Elastic makes it configurable."

---

### 3. Prometheus Compatibility Without Prometheus Dependency

**What competitors do:**  
Mimir, Thanos, and Cortex are remote write backends that require Prometheus as a collection layer. You are managing Prometheus clusters (scrape configuration, HA pairs, federation) in addition to the long-term storage backend.

**What Elastic does:**  
Elastic supports Prometheus remote write natively. It also supports OpenTelemetry metrics natively. You can migrate collection to OTel (or keep Prometheus) and use Elastic as the storage and query backend — without running a separate Prometheus for long-term storage.

Additionally: Elastic exposes a PromQL-compatible query endpoint, so existing Grafana dashboards can query Elastic without rewriting.

**Where this matters:**  
- Customers running Thanos or Cortex who want to eliminate the operational overhead of managing a distributed Prometheus-based backend
- Customers evaluating OTel adoption who want a single backend across signals
- Customers with existing Grafana investments who want Elastic storage without abandoning their dashboards

**How to explain it:**  
"You don't have to choose between Elastic and Prometheus. You can keep your Prometheus collection layer, remote write to Elastic, and query through either PromQL or Elastic's native query language. The operational question is whether you want to keep managing Thanos or Cortex on top of that, or consolidate the long-term storage into a managed backend."

---

### 4. Scalability Model

**What competitors do:**  
- Datadog: scales with pricing; high cardinality is not an operational problem for the user but is a cost problem
- Mimir / Thanos / Cortex: scale horizontally, but require significant operational knowledge to tune; compactor, storer, querier, and ingester components all need individual sizing

**What Elastic does:**  
Elastic clusters scale hot-warm-cold tiering with ILM (Index Lifecycle Management). Hot nodes handle ingestion and recent queries. Warm and cold tiers handle long-term storage at lower cost. Frozen tier allows cost-optimized archival with on-demand restore. This maps to observability access patterns: recent data is queried constantly; old data is queried rarely.

**Where this matters:**  
- Organizations with compliance or regulatory retention requirements that exceed operational query windows
- Customers who want tiered storage to reduce infrastructure cost without losing data
- Customers on cloud object storage who want Elastic to manage lifecycle against S3 or equivalent

**How to explain it:**  
"Elastic's tiering model matches how observability data is actually accessed. Hot tier for recent high-resolution data, warm for medium-term, cold and frozen for long-term archival. You pay less for data that gets queried less. Most competitors either don't have this model or require you to build it yourself."

---

### 5. Alerting and ML-Based Anomaly Detection

**What competitors do:**  
Prometheus Alertmanager handles alerting with static threshold rules. Grafana adds some UI around this but the underlying model is threshold-based. Datadog has ML alerting but it is bundled in higher-tier plans.

**What Elastic does:**  
Elastic Machine Learning (built into the stack) supports anomaly detection on time-series data. This includes automated baseline generation, population-level comparison, and multi-metric correlation. Alerting rules in Kibana support both static threshold and ML-based conditions.

**Where this matters:**  
- Customers experiencing alert fatigue from static thresholds set during initial deployment that are no longer tuned to actual behavior
- Platform teams who want baseline-driven alerting without building a separate ML pipeline
- SRE teams looking to reduce mean time to detect (MTTD) on anomalous patterns that do not cross a static threshold

**How to explain it:**  
"Static thresholds are set by humans at a point in time and drift as systems change. Elastic's anomaly detection learns from the data itself. It does not replace threshold alerting — it complements it for the cases where you know something is wrong but cannot define the threshold in advance."

---

## Competitive Architecture Comparisons

### Elastic vs. Datadog

| Dimension | Datadog | Elastic |
|-----------|---------|---------|
| Data model | Purpose-built metrics store, separate log and trace stores | Unified platform across metrics, logs, traces, profiles |
| Pricing model | Per-host + per-custom-metric; cardinality-sensitive | Infrastructure-based; predictable at scale |
| Cardinality behavior | Billable above base included limits | Managed through TSDB indexing and downsampling |
| Query language | DDMetrics API, LogQL, APM search — fragmented | ES|QL and PromQL across all data types |
| OTel support | Partial; proprietary agent preferred | Full OTel native support |
| Data portability | Limited; proprietary formats | Open; OTLP-native, Prometheus remote write, standard export |

### Elastic vs. Grafana Stack (Mimir / Thanos / Cortex)

| Dimension | Grafana Stack | Elastic |
|-----------|--------------|---------|
| Architecture | Metrics-only backend; separate Loki for logs, Tempo for traces | Single backend for all signals |
| Operational complexity | High; multiple independent components to operate | Managed through Elastic stack or ECE |
| PromQL support | Native | PromQL-compatible endpoint plus ES|QL |
| ML / anomaly detection | Limited native capability | Built-in ML anomaly detection |
| Managed cloud option | Grafana Cloud | Elastic Cloud |
| Storage tiering | Configurable but requires operational knowledge | ILM-managed, native to Elastic |

### Elastic vs. DIY Prometheus

| Dimension | DIY Prometheus | Elastic |
|-----------|---------------|---------|
| Retention | Limited by local disk; federation complex | Configurable, cloud-backed long-term |
| HA model | Requires running redundant Prometheus pairs | Cluster-native HA |
| Cardinality limits | OOM risk at high cardinality | TSDB handles high-cardinality workloads |
| Query across regions | Not native; requires Thanos or Cortex | Native cluster-level federation |
| Long-term storage | Requires external system | ILM-managed tiering |
| Engineering overhead | Significant ongoing maintenance | Reduced when using managed Elastic |

---

## Common Mistakes

**Claiming Elastic is faster without qualification.** Performance is workload-dependent. Do not claim Elastic ingests faster or queries faster than competitor X. Instead, describe the architectural reason Elastic performs differently on a specific workload type, and offer to test it.

**Whiteboarding Elastic's architecture before the customer's.** Always draw their architecture first. Then draw how Elastic changes or simplifies it. Starting with Elastic's architecture makes it abstract and harder to evaluate.

**Ignoring the PromQL compatibility layer.** This is a frequently underused differentiator. Customers already invested in Grafana dashboards and PromQL alert rules can point those at Elastic without rewriting anything. Mention this when the customer raises migration risk.

**Conflating TSDB mode with general Elasticsearch document indexing.** Customers who have seen Elasticsearch used for log analytics may assume metrics are stored the same way. They are not. TSDB mode is a distinct storage type with different compression, indexing, and query semantics.

---

## Practice Exercises

**Exercise 1: Whiteboard the customer first**  
Draw the current state of a simulated customer's metrics stack. Then draw the Elastic future state. Identify the three components that are being eliminated or simplified. Explain each elimination in terms of operational impact.

**Exercise 2: Architecture question prompts**  
Without referring to your notes, write five discovery questions that would surface information necessary to make the Elastic TSDB differentiation relevant to a specific customer. Review against the discovery skill file afterward.

**Exercise 3: Competitive table fill-in**  
Cover the Elastic column in the competitive tables above. Fill in what you believe Elastic's position is on each dimension, from memory. Compare to the actual content. Identify gaps.

**Exercise 4: Counter-positioning**  
A customer says: "We're happy with Mimir — it's open source and our team knows it." Build the counter-position using only architectural reasoning. No pricing. No product features. Pure operational and architectural argument.
