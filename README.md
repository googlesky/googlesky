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
| [CVE-2026-137907](https://github.com/googlesky/CVE-2026-137907) | FFmpeg 3.0 before 8.1.3 boxblur heap buffer overflow (CVE-2026-137907): query_formats accepts 32-bit float media while blur buffers hold 2 bytes per pixel. Differential ASan lab: 8.1.2 aborts with an OOB write, 8.1.3 rejects the format.… |
| [CVE-2026-133250](https://github.com/googlesky/CVE-2026-133250) | @fastify/middie &lt;9.3.8 (CVE-2026-133250, CVSS 9.1): path-to-regexp and find-my-way disagree on crafted targets, letting unauthenticated clients reach handlers behind path-scoped auth middleware. Differential: four bypass forms succeed on… |
| [CVE-2026-93479](https://github.com/googlesky/CVE-2026-93479) | NGINX 1.30.0-1.30.5 heap buffer overflow in script evaluation: a lazy regex map rewrites a capture after measurement, so root consumes the reserved URI space and the append overflows the heap. ASan differential: vulnerable worker aborts,… |
| [CVE-2023-38831](https://github.com/googlesky/CVE-2023-38831) | WinRAR duplicate-name folder trick executes a hidden script. Fixed in 6.23. Differential: script extracted on vuln, archive refused on fixed |
| [CVE-2022-29464](https://github.com/googlesky/CVE-2022-29464) | WSO2 unrestricted file upload with traversal writes a WAR under the web root. Fixed in April 2022 hotfix. Differential: WAR uploaded on vuln, refused on fixed |
| [CVE-2021-21985](https://github.com/googlesky/CVE-2021-21985) | vCenter vSphere Client VSAN health plugin RCE. Fixed in 6.5 U3n/6.7 U3m/7.0 U2c. Differential: expression executed on vuln, refused on fixed |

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
