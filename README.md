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
| [CVE-2025-71481](https://github.com/googlesky/CVE-2025-71481) | Shinobi superuser auth bypass (CVE-2025-71481, CRITICAL): superAuth accepted the stored password hash as a valid password. Differential: vuln accepts stolen hash, fixed rejects. Includes lab, PoC, exploit. |
| [CVE-2026-149213](https://github.com/googlesky/CVE-2026-149213) | Webmin authentication bypass (CVE-2026-149213, CRITICAL): CRLF injection in miniserv external-auth lets an unauthenticated attacker log in as root. Differential: vuln accepts newline password, fixed rejects. Includes lab, PoC, exploit. |
| [CVE-2026-110801](https://github.com/googlesky/CVE-2026-110801) | ZITADEL Login V1 account pre-hijack (CVE-2026-110801, CRITICAL): forged external IdP callback fields created accounts bound to a victim identity without IdP verification. Differential: vuln creates forged account, fixed rejects. Includes… |
| [CVE-2026-95856](https://github.com/googlesky/CVE-2026-95856) | CircleCI MCP Server command injection (CVE-2026-95856, CRITICAL): unquoted fileName in run_evaluation_tests lets callers inject shell under the server token, unauthenticated in shared-token mode. Differential: vuln emits injecting command,… |
| [CVE-2026-110796](https://github.com/googlesky/CVE-2026-110796) | ZITADEL passkey enrollment bypass (CVE-2026-110796, CRITICAL): addU2F/verifyU2F registered credentials on identify-only sessions with no verified primary factor. Differential from exact guard: vuln enrolls, fixed rejects. Includes lab,… |
| [CVE-2026-62970](https://github.com/googlesky/CVE-2026-62970) | Nextcloud MCP Server cross-user scope tampering (CVE-2026-62970, HIGH): username equality alone served as authentication, letting any caller who knows a victim's username read or rewrite that victim's scopes with an arbitrary password.… |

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
