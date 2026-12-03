# Awesome-User-Behavior-Action-Analytics

# Top User Behavior & Action Analytics Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Product Analytics, Event Tracking, Session Replay, Funnels, Heatmaps & Real User Monitoring*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **User Behavior & Action Analytics**. These tools capture clicks, page views, journeys, and performance so product and engineering teams can understand how people actually use applications.

**Examples** include Dynatrace User Action Analytics, Amplitude, Mixpanel, Heap, PostHog, FullStory, Pendo, Contentsquare, Google Analytics, and Glassbox.

**Open-source emphasis**: Product analytics and session replay have strong open options. **PostHog**, **Matomo**, **OpenReplay**, **Umami**, **Plausible**, **Countly**, **Snowplow**, and **rrweb** cover events, funnels, and replay without locking data in a vendor. This section is heavily expanded.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Amplitude, Mixpanel, Heap, PostHog Cloud](https://amplitude.com/)**  
  Product analytics platforms—event tracking, funnels, retention, cohorts, and behavioral paths for growth and product teams.

- **[FullStory, Contentsquare, Glassbox, Pendo](https://www.fullstory.com/)**  
  Digital experience and session analytics—replay, heatmaps, frustration signals, and in-app guidance layered on behavior data.

- **[Dynatrace User Action Analytics, Google Analytics, other RUM/product suites](https://www.dynatrace.com/)**  
  Enterprise observability and web analytics—user actions tied to performance, plus marketing-oriented traffic analytics.

- **[Other commercial behavior analytics platforms](https://www.pendo.io/)**  
  Additional journey analytics, voice-of-customer, and product intelligence products.

## Open-Source GitHub Projects

### Product Analytics Platforms

- **[PostHog](https://github.com/PostHog/posthog)**  
  Leading open-source product OS—events, funnels, feature flags, session replay, experiments, and surveys; self-host or use cloud.

- **[Matomo](https://github.com/matomo-org/matomo)**  
  Open web and product analytics—privacy-focused tracking, goals, funnels, and on-premise control as a GA-style alternative.

- **[Countly](https://github.com/Countly/countly-server)**  
  Open product analytics for web and mobile—events, retention, crash analytics, and push; community and enterprise editions.

- **[Snowplow](https://github.com/snowplow/snowplow)**  
  Open behavioral data pipeline—collect, validate, and load first-party events into your warehouse for custom analytics.

- **[Umami](https://github.com/umami-software/umami)**  
  Simple, fast, privacy-focused open website analytics—lightweight alternative to mainstream trackers.

- **[Plausible Analytics](https://github.com/plausible/analytics)**  
  Open, privacy-first web analytics—simple dashboards, no cookies by default, self-hostable (AGPL).

### Session Replay & Frontend Capture

- **[OpenReplay](https://github.com/openreplay/openreplay)**  
  Open session replay and product analytics—devtools-like replay, error tracking, and product insights you can self-host.

- **[rrweb](https://github.com/rrweb-io/rrweb)**  
  Open library for recording and replaying web sessions—foundation used by many replay products.

- **[Highlight.io](https://github.com/highlight/highlight)**  
  Open monitoring with session replay, error tracking, and logging for full-stack visibility.

### Real User Monitoring & Telemetry

- **[Grafana Faro](https://github.com/grafana/faro)**  
  Open frontend observability—RUM, errors, and traces aimed at browser applications.

- **[OpenTelemetry JavaScript / browser instrumentation](https://github.com/open-telemetry/opentelemetry-js)**  
  Open standard for traces, metrics, and logs—including browser instrumentation for user-action correlation.

- **[Elastic RUM / APM agents (open components)](https://github.com/elastic)**  
  Open agents and stacks often used for real-user and application performance monitoring.

### Lightweight & Privacy-Oriented Trackers

- **[GoatCounter](https://github.com/arp242/goatcounter)**  
  Open, simple web analytics—privacy-respecting and easy to self-host.

- **[Ackee](https://github.com/electerious/Ackee)**  
  Open, self-hosted analytics tool—privacy-friendly visitor insights.

- **[Offen](https://github.com/offen/offen)**  
  Open, fair web analytics—auditable and designed with end-user transparency in mind.

### Additional Strong Open-Source Options

- **All-in-one product analytics + replay**: PostHog or OpenReplay.
- **Classic web analytics ownership**: Matomo.
- **Warehouse-native behavioral data**: Snowplow.
- **Minimal privacy analytics**: Umami, Plausible, or GoatCounter.
- **Composable stacks**: Browser SDK (PostHog/rrweb/OTel) → events in your DB/warehouse → dashboards in Metabase/Grafana; or full self-hosted PostHog.
- Commercial platforms still lead for scale, support, and polished cross-channel journey UI.

**Frameworks for building custom systems**:  
**PostHog** or **Matomo** for turnkey product/web analytics; **OpenReplay**/**rrweb** for session replay; **Snowplow** when the warehouse is the system of record; **OpenTelemetry** to link user actions with backend traces.  
Fully open user behavior analytics is production-ready for privacy-sensitive and cost-conscious teams.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS/hosted or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Behavior analytics processes personal data—comply with GDPR/CCPA, honor consent, minimize PII in event payloads, and secure self-hosted deployments. Session replay can capture sensitive form fields unless masked.
- Open-source tools offer data ownership and transparency. SaaS platforms shift storage, query scale, and support to the vendor. Neither replaces clear product questions and ethical data use.

---

**Made for product managers, growth engineers, and teams who want to understand users without surrendering their event data.**  
Let's expand open user behavior and action analytics while recognizing the depth and polish of leading commercial product and experience analytics platforms.
