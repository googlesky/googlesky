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
| [CVE-2026-151154](https://github.com/googlesky/CVE-2026-151154) | FusionPBX OS command injection (CVE-2026-151154, CRITICAL): quote() only quoted values with whitespace, so a whitespace-free caller ID name with shell metacharacters ran unquoted. Differential: vuln injects, fixed quotes. Includes lab,… |
| [CVE-2026-150674](https://github.com/googlesky/CVE-2026-150674) | better-auth account takeover (CVE-2026-150674, CRITICAL): emailOTP resolves accent-variant email to victim account on accent-insensitive DBs. Differential: vuln issues OTP, fixed rejects. Includes lab, PoC, exploit. |
| [CVE-2026-150683](https://github.com/googlesky/CVE-2026-150683) | Incus auth bypass (CVE-2026-150683, CRITICAL): forwarded requestor headers trusted, restricted cert holder impersonates admin. Differential: vuln impersonates, fixed strips. Includes lab, PoC, exploit. |
| [CVE-2026-95858](https://github.com/googlesky/CVE-2026-95858) | CircleCI MCP Server unauthenticated remote transport exposure (CVE-2026-95858, CRITICAL): shared-token mode on a non-loopback bind. Differential: vuln starts exposed, fixed refuses. Includes lab, PoC, exploit. |
| [CVE-2026-77402](https://github.com/googlesky/CVE-2026-77402) | Spiral Framework session id path traversal (CVE-2026-77402, CRITICAL): inert validID() accepts any sid including path traversal, arbitrary file write. Differential: vuln accepts, fixed rejects. Includes lab, PoC, exploit. |
| [CVE-2026-145783](https://github.com/googlesky/CVE-2026-145783) | pgAdmin 4 Kerberos auth bypass (CVE-2026-145783, CRITICAL): non-Negotiate Authorization header treated as successful Kerberos auth. Differential: vuln logs in, fixed rejects. Includes lab, PoC, exploit. |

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
