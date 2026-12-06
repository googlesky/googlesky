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
| [CVE-2026-140229](https://github.com/googlesky/CVE-2026-140229) | node-tar decompression-bomb OOM (CVE-2026-140229, HIGH): the ratio guard runs after inflation, so a 65 KB zstd archive kills the process at default options. Real-library differential: vuln SIGKILLed, fixed rejects with a catchable ratio… |
| [CVE-2026-145364](https://github.com/googlesky/CVE-2026-145364) | Istio ambient mTLS precedence bypass (CVE-2026-145364, HIGH, CVSS 8.2): a STRICT port on a PERMISSIVE/DISABLE workload is skipped under mesh-wide STRICT, allowing plaintext. Differential from exact boolean expressions: vuln skips the rule,… |
| [CVE-2026-144419](https://github.com/googlesky/CVE-2026-144419) | Istio HTTP/2 method-case authorization bypass (CVE-2026-144419, HIGH): the :method matcher was case-sensitive, so lowercase HTTP/2 methods bypassed DENY rules. Differential: vuln forwards, fixed matches case-insensitively. Includes lab,… |
| [CVE-2026-144408](https://github.com/googlesky/CVE-2026-144408) | vue-i18n sanitizer bypass (CVE-2026-144408, HIGH): an unterminated attribute value keeps its javascript: URL because the regexes require a closing quote, enabling stored XSS. Differential from exact upstream regexes: vuln retains the URL,… |
| [CVE-2026-144409](https://github.com/googlesky/CVE-2026-144409) | vue-i18n prototype pollution (CVE-2026-144409, HIGH): locale names like __proto__ or constructor write into Object.prototype or the global Object via merge/set APIs. Real-library differential: vuln pollutes Object.prototype, fixed ignores… |
| [CVE-2026-142610](https://github.com/googlesky/CVE-2026-142610) | Laravel numeric exponent DoS (CVE-2026-142610, HIGH): multiple_of and field-comparison rules expand extreme scientific-notation input with arbitrary precision, exhausting memory/CPU. Differential with upstream payload: vuln expands 100M… |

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
