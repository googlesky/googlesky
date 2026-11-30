<div align="center">
  <a href="https://hieulp.1devops.io/googlesky/" aria-label="Open the interactive Three.js artwork">
    <img src="assets/profile-header.gif" alt="Freedom Windss — DevOps, SRE and Security Researcher" width="100%">
  </a>
</div>

<div align="center">
  <a href="https://1devops.io"><strong>Website</strong></a> ·
  <a href="https://www.linkedin.com/in/googlesky/">LinkedIn</a> ·
  <a href="mailto:hieulp@1devops.io">Email</a> ·
  <a href="https://1devops.io/#contact">Work with me</a>
</div>

## Hi, I'm Freedom Windss 👋

**Senior DevOps/SRE Engineer and Security Researcher** with **13+ years of experience** building resilient cloud infrastructure, automating delivery, and turning operational complexity into systems teams can confidently own.

I work across the full lifecycle — architecture, Kubernetes, Infrastructure as Code, CI/CD, observability, incident response, and security. I also publish open-source tools and reproducible vulnerability research with clear evidence, root-cause analysis, and mitigation guidance.

### What I focus on

- **Platform engineering:** production-grade Kubernetes, cloud architecture, GitOps, and automated delivery.
- **Reliability:** observability, performance, incident response, disaster recovery, and practical runbooks.
- **Security research:** hands-on analysis in isolated labs, validated against both vulnerable and patched versions.
- **Open source:** small, useful tools, community firmware, public datasets, and documentation that helps others reproduce the result.

> **Research approach:** reproduce → isolate root cause → validate vulnerable vs. fixed → document impact and mitigations.

## Explore my work

The lists below are generated from my public GitHub repositories — new projects appear automatically.

<!-- PROJECTS:START -->
### Latest security research

| Project | Description |
| --- | --- |
| [CVE-2026-138223](https://github.com/googlesky/CVE-2026-138223) | Databasement up to 1.7.12 toast icon template injection (CVE-2026-138223, CVSS 10.0): the toast helper concatenated the client icon argument into a rendered Blade string, compiling an injected expression. Differential: vulnerable compiles… |
| [CVE-2026-138286](https://github.com/googlesky/CVE-2026-138286) | AutoCua up to 0.1.9 Telegram owner authentication bypass (CVE-2026-138286, CVSS 10.0): the bot let the first chat that messaged it claim ownership with no pairing secret. Differential: vulnerable grants an attacker chat, fixed denies it.… |
| [CVE-2026-138445](https://github.com/googlesky/CVE-2026-138445) | umami up to 3.5.0 Reports API SQL injection (CVE-2026-138445, CVSS 9.9): filtersObjectToArray spread client filter fields so a crafted prefix reached unquoted PostgreSQL WHERE text. Differential: vulnerable SQL carries the injection, fixed… |
| [CVE-2026-138444](https://github.com/googlesky/CVE-2026-138444) | CHGNet up to 0.4.2 unsafe checkpoint deserialization (CVE-2026-138444, CVSS 7.8): CHGNet.from_file used torch.load(weights_only=False), so a pickle __reduce__ gadget in a crafted checkpoint executes arbitrary commands. Differential: unsafe… |
| [CVE-2026-138163](https://github.com/googlesky/CVE-2026-138163) | Gammu before 1.45.2 heap buffer overflow (CVE-2026-138163, CVSS 7.8): ReadWAPSettingsEntry writes Title/HomePage into a fixed four-entry array with no count check, so a crafted backup overflows it. ASan differential: vulnerable aborts with… |
| [CVE-2026-97152](https://github.com/googlesky/CVE-2026-97152) | nanomsg before 1.2.3 WebSocket handshake buffer overflow (CVE-2026-97152, CVSS 8.6): an attacker-controlled Sec-WebSocket-Version header is formatted into a fixed response buffer with sprintf. ASan differential: 1.2.2 aborts with an… |

### Open source & community

| Project | Description |
| --- | --- |
| [vietlott-data](https://github.com/googlesky/vietlott-data) | Vietlott lottery data crawler - Auto-updated daily at midnight |
| [thue-2026](https://github.com/googlesky/thue-2026) | Công cụ tính thuế thu nhập cá nhân Việt Nam miễn phí. So sánh luật thuế cũ (7 bậc) và mới 2026 (5 bậc). Tính GROSS-NET, quyết toán thuế, thưởng Tết, ESOP, thuế chứng khoán, thuế cho thuê nhà, vay mua nhà. |
| [RG-MA2820-OpenWrt-Community](https://github.com/googlesky/RG-MA2820-OpenWrt-Community) | Community OpenWrt hybrid build system for Ruijie RG-MA2820(T), with per-device calibration, A/B rollback and wired roaming |
| [1sh.pw](https://github.com/googlesky/1sh.pw) | URL Shortener with Analytics on Cloudflare Workers |

<sub>Updated automatically from public repositories. Forks, archived projects, and repositories without descriptions are excluded.</sub>
<!-- PROJECTS:END -->

## Engineering toolbox

| Domain | Tools and practices |
| --- | --- |
| **Cloud & platforms** | AWS · Azure · GCP · Kubernetes · Docker |
| **IaC & delivery** | Terraform · Ansible · Helm · Argo CD · GitHub Actions · GitLab CI · Jenkins |
| **Observability** | Prometheus · Grafana · ELK · Datadog |
| **Security** | Vault · Falco · Trivy · DevSecOps · Vulnerability research |
| **Languages** | Go · Python · TypeScript · Shell · C |

### How I work

**Boring infrastructure where it matters, measurable reliability everywhere, and security claims backed by reproducible evidence.** I care about clean handover, useful documentation, and leaving teams stronger than I found them.

---

<div align="center">
  Based in Ho Chi Minh City, Vietnam · Working remotely worldwide<br>
  <a href="https://1devops.io">1devops.io</a> · <a href="mailto:hieulp@1devops.io">hieulp@1devops.io</a>
</div>
