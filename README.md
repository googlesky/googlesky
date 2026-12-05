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
| [CVE-2026-144409](https://github.com/googlesky/CVE-2026-144409) | vue-i18n prototype pollution (CVE-2026-144409, HIGH): locale names like __proto__ or constructor write into Object.prototype or the global Object via merge/set APIs. Real-library differential: vuln pollutes Object.prototype, fixed ignores… |
| [CVE-2026-142610](https://github.com/googlesky/CVE-2026-142610) | Laravel numeric exponent DoS (CVE-2026-142610, HIGH): multiple_of and field-comparison rules expand extreme scientific-notation input with arbitrary precision, exhausting memory/CPU. Differential with upstream payload: vuln expands 100M… |
| [CVE-2026-142596](https://github.com/googlesky/CVE-2026-142596) | Mongoose sanitizeProjection bypass (CVE-2026-142596, HIGH): expression, array, nested and +path projections still include select:false fields despite sanitization. Real-library differential: vuln keeps secret expressions, fixed collapses… |
| [CVE-2026-142652](https://github.com/googlesky/CVE-2026-142652) | Agenta span full-text SQL injection (CVE-2026-142652, HIGH): the content filter inserts the search term into SQL text, enabling blind cross-tenant tracing reads. Real SQLAlchemy differential: vuln SQL contains SLEEP(2), fixed binds the… |
| [CVE-2026-142651](https://github.com/googlesky/CVE-2026-142651) | WhoDB unauthenticated host file read (CVE-2026-142651, HIGH): forged IsProfile and allowAllFiles from token credentials let LOAD DATA LOCAL INFILE read host files. Differential from exact trust decision: vuln exfiltrates, fixed rejects.… |
| [CVE-2026-65840](https://github.com/googlesky/CVE-2026-65840) | Fider multi-tenant verification-key bypass (CVE-2026-65840, CRITICAL): a key issued on Tenant A authenticates on Tenant B because the lookup omits tenant_id, enabling cross-tenant takeover. Differential from exact predicate change: vuln… |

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
