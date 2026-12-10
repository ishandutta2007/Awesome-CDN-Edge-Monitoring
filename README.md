# Awesome-CDN-Edge-Monitoring
<p align="center">
  <img src="assets/banner.svg" alt="Awesome CDN &amp; Edge Monitoring Banner" width="100%" />
</p>

# Awesome-CDN-Edge-Monitoring

## Top CDN & Edge Monitoring Tools Ecosystem





<p align="center">

  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-✔-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>

  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>

  <img src="https://shields.io" alt="Stars"/>

  <img src="https://shields.io" alt="Forks"/>

  <img src="https://shields.io" alt="Issues"/>

  <img src="https://shields.io" alt="License"/>

  <img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square&logo=github" alt="PRs Welcome"/>

  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>

</p>





---



# 🚀 Awesome CDN & Edge Monitoring



> 🌟 A curated directory of leading SaaS platforms, open-source developer tooling, synthetic probes, and Real User Monitoring (RUM) frameworks for **CDN & Edge Monitoring**, **Cache Hit Ratio (CHR) Telemetry**, and **Global Edge Latency Observability**.



---



## 📌 Overview



As modern applications shift compute, caching, and security enforcement to globally distributed edge Points of Presence (**Cloudflare**, **Fastly**, **Akamai**, **AWS CloudFront**, and **Vercel Edge**), blind spots between origin servers and end users can silently degrade conversion and Core Web Vitals.



This repository tracks the modern CDN and edge observability stack across two distinct layers:

- ☁️ **SaaS / Hosted Platforms**: Enterprise Digital Experience Monitoring (DEM), global BGP/synthetic probe networks, edge log streaming analytics, and Real User Monitoring (RUM) platforms (e.g., Datadog Fastly Integration, Cloudflare Analytics, Akamai mPulse, Fastly Observability, New Relic, Sumo Logic, Splunk, Catchpoint, ThousandEyes).

- 🛠️ **Open-Source GitHub Projects**: Self-hosted observability dashboards (`Grafana`), edge log pipelines (`Vector`, `Fluent Bit`, `ClickHouse`), blackbox/HTTP edge probers (`Blackbox Exporter`, `Gatus`, `Uptime Kuma`, `Globalping`), and open-source web performance / RUM frameworks (`Sitespeed.io`, `Lighthouse`, `OpenTelemetry`).



---



## 📑 Table of Contents



- [💡 Core CDN & Edge Monitoring Concepts](#-core-cdn--edge-monitoring-concepts)

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)

- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)

- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)

  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)

- [📈 Star History](#-star-history)

- [💖 Support](#-support)

- [🤝 How to Contribute](#-how-to-contribute)

- [⚖️ Disclaimer](#️-disclaimer)



---



## 💡 Core CDN & Edge Monitoring Concepts



| Concept / Metric | Full Form / Mechanism | Primary Focus |

|:---|:---|:---|

| **CHR & Origin Offload** | Cache Hit Ratio (`HIT`, `MISS`, `STALE`, `BYPASS`) | ⚡ Measuring the percentage of requests served directly from edge PoPs versus hitting origin infrastructure. |

| **RUM vs. Synthetic Edge Probing** | Real User Monitoring (`W3C Server-Timing`) & Global Synthetic Nodes | 🌍 Combining real visitor Core Web Vitals (`TTFB`, `LCP`, `INP`) with scheduled multi-region DNS/TLS/BGP probes. |

| **Real-Time Edge Log Streaming** | High-Volume HTTP Access Logs & W3C Trace Context Propagation | 📡 Streaming millions of per-second edge request logs and `traceparent` headers into observability backends for instant root-cause triage. |



---



## 📊 Sector Overview & Market Dynamics



> The global Digital Experience Monitoring (DEM) and CDN/Edge Observability market exceeds **$4.8 billion+** in 2026 and is projected to surpass **$11.5 billion by 2033** (**13.5%+ CAGR**), driven by edge serverless compute, multi-CDN routing strategies, and Core Web Vitals SEO enforcement. Network intelligence giants (**Cisco ThousandEyes**, **Catchpoint**), edge providers (**Cloudflare**, **Akamai**, **Fastly**), and full-stack observability suites (**Datadog**, **New Relic**, **Splunk**, **Sumo Logic**) anchor commercial adoption, while open-source stacks (**Grafana**, **ClickHouse**, **Prometheus Blackbox Exporter**, **Vector**, **Sitespeed.io**, **Globalping**) enable high-volume, vendor-neutral edge telemetry.



---



## ☁️ SaaS / Hosted Platforms



Below is a detailed comparison of commercial CDN Analytics, Digital Experience Monitoring (DEM), and Edge Observability platforms. Platforms are **sorted by size (market cap/valuation/parent scale, descending)**:



| Product | Company Size (Valuation / Funding / Scale) | Focus & Core Features | Supported CDNs & Protocols | Pricing & Starting Tiers | Free Tier & Free Trial Limits |

|:---|:---|:---|:---|:---|:---|

| **[ThousandEyes (Cisco)](https://thousandeyes.com)** | **~$220B+ Parent Market Cap** (NASDAQ: CSCO; $1B acquisition) | 🌐 Enterprise network, BGP route, DNS, and multi-CDN path intelligence monitoring from global cloud and ISP vantage points. | Cloudflare, Akamai, Fastly, AWS CloudFront, Azure Front Door, BGP/DNS | **Usage-based (Units)** (Starts around **~$400–$800+/month** based on test frequency & agent locations) | **No permanent free tier**; **15-day full-featured free trial** with global cloud agents |

| **[Datadog (Fastly & CDN Integrations)](https://datadoghq.com)** | **~$40B+ Market Cap** (NASDAQ: DDOG) | 🐕 Full-stack edge observability correlating Fastly/Cloudflare/Akamai real-time logs, cache hit ratios, RUM, and origin APM traces. | Fastly, Cloudflare, Akamai, AWS CloudFront, Azure CDN, Google Cloud CDN | **Usage-based** (Log ingestion from **$0.10/GB** + indexing; Synthetic API tests from **$5/10K runs**) | **Permanent Free Tier** (up to 5 hosts, 1-day metric retention) + **14-day full-feature free trial** |

| **[Cloudflare Analytics & Logpush](https://cloudflare.com)** | **~$35B–$45B+ Public Market Cap** (NYSE: NET) | ☁️ Native edge traffic, Cache Reserve, Core Web Vitals RUM, Workers trace events, and real-time Logpush to external SIEM/APMs. | Native Cloudflare CDN, Workers, R2, DNS, Zero Trust, S3/Datadog/Splunk Logpush | **$20/month** (Pro; **$200/month** Business; Enterprise custom-quoted for Logpush & advanced analytics) | **Permanent Free Tier**: Free Website Analytics & standalone **Cloudflare Web Analytics (RUM)** forever |

| **[Splunk Observability & Edge Log Analytics](https://splunk.com)** | **~$28B Acquisition Scale** (Acquired by Cisco) | 📊 High-scale real-time edge access log ingestion, security/WAF anomaly correlation, and Splunk RUM for global CDN deployments. | Fastly, Akamai DataStream, Cloudflare Logpush, AWS CloudFront, HTTP Event Collector | **Usage-based / Quote-based** (Starts ~$75–$150+/GB/day or host/session-based Observability tiers) | **No permanent free tier**; **14-day free trial** of Splunk Cloud & Observability Cloud |

| **[Akamai mPulse & DataStream](https://akamai.com)** | **~$13B–$15B+ Public Market Cap** (NASDAQ: AKAM) | ⚡ Real User Monitoring (RUM) correlating page load timers, Core Web Vitals, and conversion impact alongside low-latency edge log streaming. | Native Akamai Edge, DataStream 2, multi-CDN RUM beacons, OpenTelemetry | **Quote-based** (Tiered by monthly RUM beacon volume and DataStream log throughput) | **No permanent free tier**; tailored enterprise performance audit & trial upon inquiry |

| **[New Relic (CDN & Edge Observability)](https://newrelic.com)** | **~$6.5B Valuation** (Acquired by Francisco Partners & TPG) | 🔭 Unified edge log analytics, browser RUM, synthetic monitoring, and instant quickstart dashboards for Fastly, Cloudflare, and CloudFront. | Fastly, Cloudflare, AWS CloudFront, Akamai, Vercel, Netlify, OpenTelemetry | **Consumption-based** (**$0.30–$0.50/GB** ingested beyond free tier + **$49–$349+/mo** per user) | **Permanent Free Tier**: **100 GB/month** free data ingest + 1 Full Platform user & synthetic checks forever |

| **[Sumo Logic](https://sumologic.com)** | **$1.7B Acquisition Scale** (Acquired by Francisco Partners) | 🔍 Cloud-native log analytics and SIEM platform offering turnkey apps for Fastly, Akamai, Cloudflare, and CloudFront cache/WAF telemetry. | Fastly, Cloudflare, Akamai, AWS CloudFront, Imperva, S3 log collectors | **Usage-based** (Tiered by daily log ingest volume and analytics scan credits; Essentials & Enterprise) | **Permanent Free Tier**: Free plan up to **1 GB/day** log ingest with 7-day retention + **30-day trial** |

| **[Fastly Observability](https://fastly.com)** | **~$1B+ Public Market Cap** (NYSE: FSLY) | 🚀 Real-time edge visibility delivering per-second cache hit ratio, origin latency, status code metrics, and 30+ real-time log streaming endpoints. | Native Fastly CDN, Compute@Edge, Next-Gen WAF, OTLP, Datadog, Splunk, S3, BigQuery | **Usage-based** (Starts at **$50/month** minimum usage commitment across bandwidth, requests & logging) | **Permanent Free Tier**: Free developer account with **$50/month in free traffic/compute credits** |

---

## 🛠️ Open-Source GitHub Projects

### Top Open-Source Repositories (Ranked by Stars)

| Repository | Stars | Category & Focus | Key CDN & Edge Capabilities |
|:---|:---|:---|:---|
| **[grafana/grafana](https://github.com/grafana/grafana)** | [![GitHub stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers) | 📊 **Observability Dashboards** | Unified visualization for Cloudflare, Fastly, Akamai, Prometheus, and ClickHouse edge metrics. |
| **[louislam/uptime-kuma](https://github.com/louislam/uptime-kuma)** | [![GitHub stars](https://img.shields.io/github/stars/louislam/uptime-kuma?style=social&color=white)](https://github.com/louislam/uptime-kuma/stargazers) | 🟢 **Self-Hosted Uptime & HTTP Probing** | Multi-protocol HTTP(s), TCP, DNS, and Ping monitoring for edge endpoints with status pages and alerts. |
| **[ClickHouse/ClickHouse](https://github.com/ClickHouse/ClickHouse)** | [![GitHub stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers) | ⚡ **Real-Time Edge Log Analytics DB** | High-throughput columnar database widely used to store and query billions of CDN access logs in real time. |
| **[vectordotdev/vector](https://github.com/vectordotdev/vector)** | [![GitHub stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers) | 📡 **Edge Log & Metric Pipeline** | High-performance observability router for ingesting, transforming, and streaming CDN/edge logs to ClickHouse, S3, or Datadog. |
| **[TwiN/gatus](https://github.com/TwiN/gatus)** | [![GitHub stars](https://img.shields.io/github/stars/TwiN/gatus?style=social&color=white)](https://github.com/TwiN/gatus/stargazers) | 🔍 **Automated Health & Edge Status** | Developer-oriented health dashboard for HTTP, DNS, ICMP, and TLS certificate checks across edge PoPs. |
| **[fluent/fluent-bit](https://github.com/fluent/fluent-bit)** | [![GitHub stars](https://img.shields.io/github/stars/fluent/fluent-bit?style=social&color=white)](https://github.com/fluent/fluent-bit/stargazers) | 🪵 **Lightweight Log Processor** | Fast, low-footprint log and metrics forwarder for edge nodes, Kubernetes ingress, and CDN log pipelines. |
| **[prometheus/blackbox_exporter](https://github.com/prometheus/blackbox_exporter)** | [![GitHub stars](https://img.shields.io/github/stars/prometheus/blackbox_exporter?style=social&color=white)](https://github.com/prometheus/blackbox_exporter/stargazers) | 🛰️ **Synthetic Blackbox Probing** | Prometheus exporter for probing CDN endpoints over HTTP, HTTPS, DNS, TCP, and ICMP with TLS/latency metrics. |
| **[open-telemetry/opentelemetry-collector](https://github.com/open-telemetry/opentelemetry-collector)** | [![GitHub stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector/stargazers) | 🔗 **Vendor-Neutral Telemetry** | Receives, processes, and exports W3C Trace Context, edge metrics, and logs across multi-CDN architectures. |
| **[sitespeedio/sitespeed.io](https://github.com/sitespeedio/sitespeed.io)** | [![GitHub stars](https://img.shields.io/github/stars/sitespeedio/sitespeed.io?style=social&color=white)](https://github.com/sitespeedio/sitespeed.io/stargazers) | 🚀 **Web Performance & Core Web Vitals** | Synthetic browser testing suite measuring TTFB, LCP, INP, and CDN cache efficiency across global regions. |
| **[jsdelivr/globalping](https://github.com/jsdelivr/globalping)** | [![GitHub stars](https://img.shields.io/github/stars/jsdelivr/globalping?style=social&color=white)](https://github.com/jsdelivr/globalping/stargazers) | 🌍 **Distributed Edge Probe Network** | Open-source global network of probes for running `ping`, `traceroute`, `dns`, and `http` tests from thousands of locations. |

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-CDN-Edge-Monitoring&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-CDN-Edge-Monitoring&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome CDN & Edge Monitoring**! 🙏

If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute your favorite edge monitoring tools
- 📢 **Share** it with your team and the broader DevOps / SRE community
- ☕ **Buy me a coffee** via the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutaa2007)
