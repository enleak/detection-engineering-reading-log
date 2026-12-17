# Detection Engineering Reading Log

A collection of detection engineering blogs and reading material.

## Reading queue

| Status | Resource | Source | Topic | Added | Notes |
|---|---|---|---|---|---|
| Finished | [A Five-Year Retrospective on Detection as Code](https://www.magonia.io/research/a-five-year-retrospective-on-detection-as-code/) | Magonia | Detection as Code | 2026-10-21 | — |
| Finished | [Detectors as Code](https://www.magonia.io/research/detectors-as-code/) | Magonia | Detection engineering | 2026-10-21 | — |
| Finished | [Test-Driven Development](https://martinfowler.com/bliki/TestDrivenDevelopment.html?ref=magonia.io) | Martin Fowler | Testing methodology | 2026-10-21 | — |
| Finished | [Alerting and Detection Strategy Framework](https://blog.palantir.com/alerting-and-detection-strategy-framework-52dc33722df2) | Palantir | Detection strategy and alert lifecycle | 2026-10-21 | ADS framework covering documentation, blind spots, validation, peer review, and response guidance. |
| Finished | [Log Health Monitoring](https://www.lopes.id/log/log-health-monitoring/) | Joe Lopes (lopes.log) | SIEM ingestion health and anomaly detection | 2026-10-22 | — |
| Finished | [How to ensure SIEM health and data quality](https://expel.com/cyberspeak/how-to-ensure-siem-health-and-data-quality/) | Expel | SIEM health monitoring and data quality | 2026-10-22 | — |
| Finished | [Percentiles vs Averages](https://clickhouse.com/resources/engineering/percentiles-vs-averages) | ClickHouse | Percentiles and latency measurement | 2026-10-24 | — |
| Finished | [Tail Latency](https://clickhouse.com/resources/engineering/tail-latency) | ClickHouse | Tail latency and system performance | 2026-10-24 | — |
| Finished | [No More Parser Maintenance: Why Detection Engineering Can't Work Without a Pipeline That Keeps Up](https://www.axoflow.com/blog/detection-engineering-data-quality-log-pipeline) | Axoflow | Data quality, log pipelines, and detection reliability | 2026-10-24 | — |
| Finished | [Detection Validation and Decay](https://socprime.com/blog/detection-validation-and-decay/) | SOC Prime | Detection validation and silent rule decay | 2026-10-24 | — |
| Finished | [Building a CI/CD Pipeline for RunReveal Detections: Detections-as-Code in Action](https://blog.runreveal.com/runreveal-detection-cicd-guide/) | RunReveal | Detection as Code, CI/CD, testing, and deployment | 2026-10-26 | — |
| Finished | [The Engineer's Guide to Elastic Detections as Code](https://www.elastic.co/security-labs/blog/detection-as-code-timeline-and-new-features) | Elastic Security Labs | Detection as Code tooling and workflows | 2026-10-26 | — |
| Finished | [Record P90, P95, and P99 aggregations](https://www.tines.com/stories/whats-new/record-charts-p90-p95-and-p99-aggregations/) | Tines | Tail percentiles in record charts, dashboards, and query API | 2026-10-26 | — |
| Finished | [Testing](https://docs.panther.com/detections/testing) | Panther | Detection unit testing, test events, and mocks | 2026-10-26 | — |
| Finished | [What is OCSF and How Do You Implement It?](https://www.datadoghq.com/knowledge-center/ocsf/) | Datadog | OCSF, security log normalization, and telemetry pipelines | 2026-10-30 | — |
| Finished | [When Your Parser Breaks: Schema Drift and Detection Gaps That Sneak Up On You](https://axoflow.com/blog/parser-schema-drift-detection-gaps) | Axoflow | Parser schema drift and detection gaps | 2026-11-05 | — |
| Finished | [Troubleshoot Parsers](https://www.sumologic.com/help/docs/cse/troubleshoot/troubleshoot-parsers/) | Sumo Logic | Cloud SIEM parser troubleshooting | 2026-11-05 | — |
| Finished | [Enterprise SIEMs miss 76 percent of attack techniques](https://betanews.com/article/enterprise-siems-miss-76-percent-of-attack-techniques/) | BetaNews | SIEM detection coverage gaps | 2026-11-05 | — |
| Finished | [Automating cybersecurity threat detections with GitLab CI/CD](https://about.gitlab.com/blog/automating-cybersecurity-threat-detections-with-gitlab-ci-cd/) | GitLab | Detection as Code and CI/CD | 2026-11-20 | — |
| Finished | [Zero Chaos: Scaling Detection Engineering at the Speed of Software, with Detection As Code](https://www.rapid7.com/blog/post/dr-scaling-engineering-detection-as-code/) | Rapid7 | Scaling detection engineering with Detection as Code | 2026-11-20 | — |
| Finished | [Build, test, and scale detections as code with Datadog Cloud SIEM](https://www.datadoghq.com/blog/detection-as-code-cloud-siem/) | Datadog | Detection as Code, testing, and Cloud SIEM | 2026-11-20 | — |
| Finished | [Building a CI/CD pipeline for Sigma rules](https://andreafortuna.org/2026/06/22/sigma-cicd-pipeline/) | Andrea Fortuna | Sigma rule CI/CD | 2026-11-20 | — |
| Finished | [Applying software engineering discipline to threat detection](https://andreafortuna.org/2026/06/17/detection-as-code/) | Andrea Fortuna | Detection as Code methodology | 2026-11-20 | — |
| Finished | [My Sigma rule was silently failing and the test suite didn't catch it](https://dev.to/tiltedlunar123/my-sigma-rule-was-silently-failing-and-the-test-suite-didnt-catch-it-1775) | DEV Community | Sigma rule testing and silent failures | 2026-11-20 | — |
| Finished | [Introducing Threatest, a CLI and Go framework for end-to-end testing of threat detection rules](https://securitylabs.datadoghq.com/articles/threatest-end-to-end-testing-threat-detection/) | Datadog Security Labs | End-to-end detection testing | 2026-11-20 | — |
| Finished | [Automate detection testing with GitLab CI/CD and Duo](https://about.gitlab.com/blog/automated-detection-testing-framework/) | GitLab | Scheduled end-to-end detection testing (WATCH) | 2026-12-06 | Weekly real actions in a test environment; SOAR recognises the test alerts. |
| Finished | [Launching Detections Safely with Better Testing & Validation](https://panther.com/blog/introducing-a-safer-smarter-way-to-launch-detections) | Panther | Detection testing and safe rollout | 2026-12-06 | — |
| Finished | [Data Replay (Beta)](https://docs.panther.com/detections/testing/data-replay) | Panther | Replaying historical logs against detections | 2026-12-06 | — |
| Finished | [EvidenceForge](https://github.com/Cisco-Talos/EvidenceForge) | Cisco Talos | Synthetic security log generation | 2026-12-06 | Recommended by Jason and Tyler. |
| Finished | [Hunting with Agents on Synthetic macOS ESF Telemetry (OBTS v9.0)](https://www.youtube.com/watch?v=Qar6GoUN5tE) | Sydney Marrone & Lauren Proehl | Synthetic telemetry for hunting and testing | 2026-12-06 | Talk shared by Tyler. |
| Finished | [Stratus Red Team](https://stratus-red-team.cloud/) | Datadog | Cloud attack emulation for detection validation | 2026-12-06 | — |
| Finished | [elastic/detection-rules](https://github.com/elastic/detection-rules) | Elastic | Rule repo with unit tests and test data | 2026-12-06 | — |
| Finished | [Splunk Attack Range](https://github.com/splunk/attack_range) | Splunk | Lab environments for attack simulation and detection testing | 2026-12-06 | — |
| Finished | [Detection Engineering Workflow (Summiting the Pyramid)](https://center-for-threat-informed-defense.github.io/summiting-the-pyramid/analytic-design/deworkflow/) | MITRE CTID | Robust analytic design | 2026-12-06 | — |
| Finished | [99% False Positives: A Qualitative Study of SOC Analysts' Perspectives on Security Alarms](https://www.usenix.org/conference/usenixsecurity22/presentation/alahmadi) | USENIX Security 2022 | Alert quality and false positives | 2026-12-06 | — |
| Finished | [Testing and validation in the modern security operations center](https://www.zscaler.com/blogs/cybersecurity-best-practices/testing-validation-security-operations-center) | Zscaler | SOC testing and validation | 2026-12-06 | — |
| Finished | [Monitor the health and audit the integrity of your Microsoft Sentinel analytics rules](https://learn.microsoft.com/en-us/azure/sentinel/monitor-analytics-rule-integrity) | Microsoft | Rule health monitoring | 2026-12-06 | — |
| Finished | [Threatest repository](https://github.com/DataDog/threatest) | Datadog | End-to-end detection testing framework | 2026-12-06 | — |
| Finished | [Correlation Rules](https://developer.crowdstrike.com/ngsiem/correlation-rules/) | CrowdStrike | NG-SIEM correlation rule reference | 2026-12-06 | — |
| Finished | [Atomic Red Team adds tests for cloud and containers](https://www.zscaler.com/blogs/cybersecurity-best-practices/art-cloud-containers) | Zscaler | Cloud and container attack tests | 2026-12-06 | — |
| Finished | [SSA Detection Testing](https://github.com/splunk/security_content/wiki/SSA-Detection-Testing/71ef9394011a347e9c5cc9af9b8c531b6cd502fb) | Splunk | Detection CI testing with recorded attack data | 2026-12-06 | — |
| Finished | [Summiting the Pyramid overview](https://center-for-threat-informed-defense.github.io/summiting-the-pyramid/overview/) | MITRE CTID | Detection quality and robustness framework | 2026-12-06 | — |
| Finished | [AI Detection Engineering: Write, Test & Tune Rules](https://panther.com/blog/ai-detection-engineering) | Panther | AI-assisted rule authoring and testing | 2026-12-06 | — |
| Finished | [Using panther-analysis](https://docs.panther.com/panther-developer-workflows/detections-repo) | Panther | Experimental detection status and release workflow | 2026-12-06 | — |
| Finished | [Supported Platforms](https://stratus-red-team.cloud/attack-techniques/supported-platforms/) | Stratus Red Team | Cloud emulation platform coverage | 2026-12-06 | — |
| Finished | [Autonomous threat hunting: a closed-loop hunt agent you can adapt](https://tresscross.blog/blog/technical+blogs/autonomous+threat+hunting+-+a+closed-loop+hunt+agent+you+can+adapt) | tresscross | Autonomous threat hunting and agent workflows | 2026-12-07 | — |
| Queued | [A quiet SIEM isn't a healthy SIEM, see what's missing with Elastic](https://www.elastic.co/blog/observability-for-SIEM) | Elastic | Pipeline SLOs and detection canaries | 2026-12-16 | Per-stage freshness, completeness and fidelity targets; canary events prove the path end to end. |
| Queued | [Blue Report 2026](https://www.picussecurity.com/resource/report/blue-report-2026) | Picus Labs | Why detection rules fail | 2026-12-16 | Log collection caused 41.5% of rule failures; event coalescing was the top single issue (14.7%). |
| Queued | [Threat detections coverage gaps report](https://www.helpnetsecurity.com/2026/09/25/threat-detections-coverage-gaps-report/) | Help Net Security (Conifers) | Broken detections at scale | 2026-12-16 | 47% of 14,652 detections need attention; no published method. |
| Queued | [Your Sigma Rule Converts Cleanly and Still Never Fires](https://ridgelinecyber.com/blog/detection-passes-every-check-still-never-fires/) | Ridgeline Cyber Defence | Misspelled fields and fixture tests | 2026-12-16 | Same failure as the OriginalFileName case; fix is true-positive and benign fixtures from real telemetry. |
| Queued | [Maintaining 99% OCSF Compliance at Enterprise Scale: The Schema Drift Challenge](https://www.databahn.ai/blog/maintaining-99-ocsf-compliance-at-enterprise-scale-the-schema-drift-challenge) | DataBahn | OCSF schema drift | 2026-12-16 | Vendor marketing; quarantine bad events instead of dropping them. |
| Queued | [Detection Health Monitoring and Silent Failure](https://threatintelligencelab.com/detection-engineering/detection-health-monitoring-silent-failure) | Threat Intelligence Lab | Control signals and silent failure | 2026-12-16 | Monitor the canary generator too. |
| Queued | [Semantic-Aware Parsing for Security Logs](https://arxiv.org/html/2506.17512v2) | UC Berkeley, Google, Corelight (arXiv) | LLM-generated parsers and OCSF mapping | 2026-12-16 | Naive LLM mapping invents fields that don't exist. |
| Queued | [How an S&P Financial Leader Uncovered a Security Gap Creating Critical Detection Blind Spots](https://www.picussecurity.com/resource/case-study/how-an-sp-financial-leader-uncovered-a-security-gap-creating-critical-detection-blind-spots) | Picus | Log truncation and detection blind spots | 2026-12-16 | Some regions silently truncated firewall payloads. |
| Queued | [Designing log pipelines for detection engineering](https://securityboulevard.com/2026/09/designing-log-pipelines-for-detection-engineering/) | Clear Path Security (Security Boulevard) | Log pipeline design checklist | 2026-12-16 | Keep raw events, version parsers, watch parse success and freshness. |
| Queued | [State of Detection Engineering 2026](https://www.anvilogic.com/report/state-of-detection-engineering) | SANS × Anvilogic | Detection engineering survey | 2026-12-16 | 307 practitioners; 42% have CI/CD. |
| Queued | [ITU-T SG17 contribution on X.icd-schemas (OCSF)](https://www.itu.int/md/T25-SG17-C-0778/en) | ITU | OCSF standardization | 2026-12-16 | Draft only; ratification not confirmed. |
