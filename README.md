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
| [CVE-2026-137190](https://github.com/googlesky/CVE-2026-137190) | Vite+ &lt; 1.5.1 vp env use shell injection (CVE-2026-137190, HIGH): an attacker-controlled registry version string is interpolated unquoted into a shell export evaluated by the profile wrapper. Differential from exact upstream payloads: vuln… |
| [CVE-2026-116196](https://github.com/googlesky/CVE-2026-116196) | rclone &lt; 1.75.2 B2 credential leak on redirect (CVE-2026-116196, HIGH): Go's default redirect policy replays the B2 token on HTTPS-to-HTTP downgrades and forwards SSE-C keys cross-host. Go differential from exact upstream headers: vuln… |
| [CVE-2026-120705](https://github.com/googlesky/CVE-2026-120705) | GeoServer gs-wfs-core &lt; 2.27.7/2.28.6/3.0.2 stored-query XXE (CVE-2026-120705, HIGH): caller-influenced XML is parsed without an entity resolver, so xi:include reads local files. Java differential from exact upstream fixture: vuln… |
| [CVE-2026-138092](https://github.com/googlesky/CVE-2026-138092) | llama.cpp &lt;= 0.8.0 ggml_roll signed integer overflow (CVE-2026-138092): abs(INT_MIN) overflows before the bounds check, invoking UB. UBSan differential from exact upstream code: vuln flags signed negation overflow, fixed rejects. Includes… |
| [CVE-2026-70094](https://github.com/googlesky/CVE-2026-70094) | Visual Studio Code &lt; 1.145.3 JS debugger auto-attach untrusted search path RCE (CVE-2026-70094, HIGH): workspace-controlled terminalOptions set the debug executable before Workspace Trust, executing code on folder open. Differential from… |
| [CVE-2026-120780](https://github.com/googlesky/CVE-2026-120780) | Visual Studio Code &lt; 1.145.3 serve-web release downgrade RCE (CVE-2026-120780, CVSS 8.3): unauthenticated requests start an obsolete server release before auth. Differential from exact upstream code: vuln reaches release-start routing,… |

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
