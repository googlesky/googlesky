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
| [CVE-2026-65840](https://github.com/googlesky/CVE-2026-65840) | Fider multi-tenant verification-key bypass (CVE-2026-65840, CRITICAL): a key issued on Tenant A authenticates on Tenant B because the lookup omits tenant_id, enabling cross-tenant takeover. Differential from exact predicate change: vuln… |
| [CVE-2026-135390](https://github.com/googlesky/CVE-2026-135390) | Pion DTLS shared SessionStore auth bypass (CVE-2026-135390, HIGH): a malicious server resumes its outbound client session at the listener and skips PSK/client-cert checks. Differential from exact usable() code: vuln accepts cross-role… |
| [CVE-2026-14534](https://github.com/googlesky/CVE-2026-14534) | fickling &lt;= 0.1.10 safety-check bypass (CVE-2026-14534, HIGH): _posixsubprocess, site and atexit gadgets are absent from the import denylist, so malicious pickles scan as LIKELY_SAFE. Real-library differential: 3/3 gadgets bypassed vs… |
| [CVE-2026-69180](https://github.com/googlesky/CVE-2026-69180) | TastyIgniter payregister &lt;= 4.2.1 forged Stripe webhook (CVE-2026-69180, HIGH): with no webhook secret the unsigned body is accepted, letting an attacker mark orders paid without payment. Differential from exact upstream code: vuln accepts… |
| [CVE-2026-10055](https://github.com/googlesky/CVE-2026-10055) | Eclipse Theia &lt; v1.73.0 request-service SSRF (CVE-2026-10055, HIGH): the backend forwards an arbitrary caller URL and returns the body, exposing internal HTTP and cloud metadata. Differential from exact upstream allowlist code: vuln… |
| [CVE-2026-135389](https://github.com/googlesky/CVE-2026-135389) | Pion DTLS client auth bypass (CVE-2026-135389, CRITICAL): a resumable session is published before Finished and client-cert checks, so an attacker resumes an unfinished handshake past authentication. Differential from exact upstream paths:… |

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
