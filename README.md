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
| [CVE-2026-61534](https://github.com/googlesky/CVE-2026-61534) | yayson &lt;= 4.2.0 prototype pollution (CVE-2026-61534, CRITICAL): Store/LegacyStore key plain-object caches with untrusted JSON:API type/id/member names, so type='__proto__' writes attacker data onto Object.prototype. Differential from exact… |
| [CVE-2026-46364](https://github.com/googlesky/CVE-2026-46364) | phpMyFAQ 4.2.0-alpha unauthenticated User-Agent SQL injection (CVE-2026-46364, CRITICAL): BuiltinCaptcha interpolates the User-Agent into DELETE/INSERT SQL without escaping on every /api/captcha hit. Differential from exact upstream code:… |
| [CVE-2026-110644](https://github.com/googlesky/CVE-2026-110644) | nodejs-whisper &lt;= 0.3.1 command injection (CVE-2026-110644, CRITICAL): convertToWavType interpolates a user-influenced filename into a shell command, so a double quote injects an arbitrary command. Differential from exact upstream code:… |
| [CVE-2026-140003](https://github.com/googlesky/CVE-2026-140003) | websocket-driver draft76 handshake DoS (CVE-2026-140003, HIGH): a derived key value above 32 bits crashes the process in Buffer.writeUInt32BE. Differential from exact upstream fix: vuln crashes, fixed returns handled 400. Includes lab,… |
| [CVE-2026-140005](https://github.com/googlesky/CVE-2026-140005) | websocket-driver pong callback collision DoS (CVE-2026-140005, HIGH): a pong payload naming an Object property (__proto__) invokes a non-function callback and crashes the process. Differential from exact upstream fix: vuln crashes, fixed… |
| [CVE-2026-94598](https://github.com/googlesky/CVE-2026-94598) | NukeViet &lt; 4.6.01 sanitizer internal-marker stored XSS (CVE-2026-94598, HIGH): a srcdoc value carrying a placeholder marker bypasses filtering and becomes a live script tag, reachable unauthenticated via contact form. Differential from… |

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
