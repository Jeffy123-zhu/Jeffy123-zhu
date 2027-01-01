<div align="center">

# Jeffrey Zhu

**Security Researcher · Open-Source Builder · CTF Challenge Author**

Cybersecurity student at Rochester Institute of Technology, focused on vulnerability research, authorization testing, cloud security, and practical security tooling.

[![GitHub](https://img.shields.io/badge/GitHub-Jeffy123--zhu-181717?style=flat-square&logo=github)](https://github.com/Jeffy123-zhu)
[![RIT](https://img.shields.io/badge/Cybersecurity-RIT-F76902?style=flat-square)](https://www.rit.edu/computing/department-cybersecurity)
[![Email](https://img.shields.io/badge/Email-jeffyzhu62%40gmail.com-0A66C2?style=flat-square)](mailto:jeffyzhu62@gmail.com)
[![OWASP](https://img.shields.io/badge/OWASP-Member%20%26%20Contributor-000000?style=flat-square&logo=owasp&logoColor=white)](https://owasp.org/)

</div>

---

## Verified Vulnerability Research

| Identifier | Project | Finding | Public credit |
| :--- | :--- | :--- | :--- |
| [CVE-2026-162737](https://access.redhat.com/security/cve/CVE-2026-162737) | Red Hat Cryostat | Stored credential disclosure through a discovery-plugin callback authorization bypass | Red Hat: “thank Runze Zhu for reporting this issue” |
| [CVE-2026-160698](https://cveawg.mitre.org/api/cve/CVE-2026-160698) · [GHSA-jrqg-57x3-wh29](https://github.com/vstorm-co/full-stack-ai-agent-template/security/advisories/GHSA-jrqg-57x3-wh29) | Vstorm Full-Stack AI Agent Template | Cross-tenant RAG authorization failures and unauthenticated status streams | GitHub Advisory reporter: `Jeffy123-zhu` · High severity |
| [CVE-2026-160699](https://cveawg.mitre.org/api/cve/CVE-2026-160699) | VoiceMode | MCP installer path control enabling arbitrary writable-directory deletion or destructive Git cleanup | [VoiceMode v9.2.0](https://github.com/mbailey/voicemode/releases/tag/v9.2.0) credits `@Jeffy123-zhu` |

### Coordinated Disclosure Pipeline

- **1 additional CVE reserved** with **Red Hat Product Security**
- **5 private GitHub Security Advisories** coordinated with **Canonical**, **Alibaba Cloud**, and open-source maintainers

Identifiers, affected products, and technical details will be added after the CNA or vendor publishes them.

### Responsible Disclosure Experience

Additional reports have been submitted through security channels at **OpenAI**, **Ericsson**, the **Apache Software Foundation**, **Oracle**, **Cisco**, **Snowflake**, **Elastic**, **CISA**, and **GSA**. Submission does not imply confirmation; publicly verified credits are listed above.

## Professional Affiliation & Contributions

- **OWASP Foundation Member**
- **OWASP Contributor:** authored and merged [OWASP/wrongsecrets #2638](https://github.com/OWASP/wrongsecrets/pull/2638), adding a hard cloud-log secret leakage challenge for AWS, GCP, and Azure with eight passing tests.

## Open Source

### [LogSpecter](https://github.com/Jeffy123-zhu/logspecter)

A flat-memory secret scanner, local MCP/LLM redaction shield, `SpecterQL` query engine, and cross-log blast-radius analyzer for cloud logs.

[![PyPI](https://img.shields.io/pypi/v/logspecter.svg?style=flat-square&color=0284C7)](https://pypi.org/project/logspecter/)
[![Downloads](https://img.shields.io/pepy/dt/logspecter?style=flat-square&color=4F46E5)](https://pepy.tech/project/logspecter)
[![BlackArch](https://img.shields.io/badge/BlackArch-official-1793D1?style=flat-square&logo=archlinux&logoColor=white)](https://github.com/BlackArch/blackarch/tree/master/packages/logspecter)
[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-active-0F766E?style=flat-square)](https://registry.modelcontextprotocol.io/v0/servers?search=logspecter)
[![GitHub Marketplace](https://img.shields.io/badge/GitHub%20Marketplace-Action-7C3AED?style=flat-square&logo=githubactions&logoColor=white)](https://github.com/marketplace/actions/logspecter-secret-scan)
[![OpenSSF](https://www.bestpractices.dev/projects/14441/badge)](https://www.bestpractices.dev/projects/14441)
[![SLSA](https://img.shields.io/badge/SLSA-Level%203-2563EB?style=flat-square)](https://github.com/Jeffy123-zhu/logspecter/attestations)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25640660.svg)](https://doi.org/10.5281/zenodo.25640660)

## CTF & Applied Security

- **NSA Codebreaker Challenge 2026:** completed all **8/8 scored tasks** across forensics, reverse engineering, network analysis, cryptanalysis, and vulnerability exploitation. Provisional individual rank **#134**; RIT currently ranks **#6 in Division D-4**, with one RIT solver reaching Task 8. Final standings close January 20, 2027. [Official leaderboard](https://nsa-codebreaker.org/leaderboard)
- **HTS 2k25 — Hack The Shield:** 1st Place.
- **Challenge authoring:** five original challenges submitted across Hack The Box, TryHackMe, Root-Me, and OtterSec's The Last CTF. These are listed as submissions, not acceptances, while review is pending.

## Current Focus

- Authorization testing for BOLA/IDOR and GraphQL APIs
- Parser differentials, reverse-proxy/cache behavior, and realistic Web challenge design
- Secret detection, redaction, and incident blast-radius analysis
- Secure MCP and agentic-AI integrations

---

<div align="center">

**Build defensible tools. Report responsibly. Make security failures reproducible.**

</div>
