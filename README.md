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
| [CVE-2026-64853](https://github.com/googlesky/CVE-2026-64853) | Versity Gateway CopyObject path traversal (CVE-2026-64853, HIGH): mismatched URL-decoding order lets an encoded ?versionId= separator fold ../ into the object key and read host files. Differential from exact upstream parsers: vuln folds… |
| [CVE-2026-64854](https://github.com/googlesky/CVE-2026-64854) | Versity Gateway LDAP filter injection (CVE-2026-64854, CRITICAL): an unauthenticated access-key-id becomes a live LDAP filter and exfiltrates S3 secret keys. Differential from exact upstream code: vuln injects, fixed escapes. Includes lab,… |
| [CVE-2026-104088](https://github.com/googlesky/CVE-2026-104088) | OpenBao &lt; v2.6.2 token creation via internal operation dispatching (CVE-2026-104088, CRITICAL): inline auth accepted ResolveRoleOperation and issued a token with policies. Differential from exact operation-type validation: vuln issues a… |
| [CVE-2026-45051](https://github.com/googlesky/CVE-2026-45051) | OpenAM WebAuthn deserialization (CVE-2026-45051, CRITICAL): unrestricted deserialization of a storage attribute enables RCE as the application server. Differential from exact fix logic: vuln executes the gadget, fixed rejects with… |
| [CVE-2026-68548](https://github.com/googlesky/CVE-2026-68548) | Algernon authorization bypass on case-insensitive filesystems (CVE-2026-68548, CRITICAL): case-sensitive HasPrefix lets /Admin/secret.lua evade the /admin gate and read protected content. Differential from exact gate: vuln reads the file,… |
| [CVE-2026-145240](https://github.com/googlesky/CVE-2026-145240) | Istio TPROXY mTLS bypass via stale conntrack (CVE-2026-145240, HIGH, CVSS 7.4): reusing a torn-down 4-tuple matches an ESTABLISHED divert and skips Envoy as plaintext. Differential from exact rule order: vuln diverts, fixed redirects SYN… |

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
