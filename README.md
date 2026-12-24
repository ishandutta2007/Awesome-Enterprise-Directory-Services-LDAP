![Enterprise Directory Services (LDAP) Banner](assets/banner.svg)

# 🔐 Awesome Enterprise Directory Services (LDAP)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/Protocol-LDAPv3%20%7C%20LDAPS%20%7C%20Kerberos-0ea5e9?style=flat-square" alt="Protocols" />
  <img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square" alt="PRs Welcome" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

> **Curated Directory of Enterprise LDAPv3 Servers, Active Directory-Compatible Domain Controllers, Cloud Identity Providers, Kerberos & RADIUS Authentication, and Open-Source IAM Projects**  
> **Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source GitHub projects** for **Enterprise Directory Services (LDAP)**. These servers, cloud directories, and authentication bridges serve as the authoritative system of record for organizational users, groups, organizational units (OUs), SSH public keys, and device identities—authenticating infrastructure, Linux/Windows endpoints, VPNs, Wi-Fi (802.1X), and legacy enterprise apps via **LDAPv3**, **LDAPS**, **Kerberos**, **RADIUS**, and **SCIM**.

**Category Leaders** include Google Cloud Identity (Secure LDAP), Microsoft Active Directory & Entra Domain Services, Oracle Unified Directory (OUD), Red Hat Identity Management (Enterprise FreeIPA), Okta Universal Directory, PingDirectory, JumpCloud, Foxpass (Splashtop), OneLogin Cloud Directory, and Symas OpenLDAP Enterprise.

**Open-Source Emphasis**: Expanded with major active projects for self-hosting—full-featured LDAPv3 & Active Directory domain controllers (OpenLDAP, 389 Directory Server, Samba AD DC, FreeIPA, Apache Directory Server), modern lightweight LDAP/IdP servers (Authentik, LLDAP, Kanidm, Glauth), Dockerized LDAP (`docker-openldap`), and web administration consoles (phpLDAPadmin, LDAP Account Manager) — ideal for IAM architects, Linux/Windows sysadmins, SecOps engineers, and infrastructure teams.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [📈 Star History](#-star-history)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

- **Estimated Market Size:** The global directory software and directory services market is valued at **$8.4B–$14.6B** in 2025–2026 (~9.9% CAGR), within the broader Identity and Access Management (IAM) market projected at **$28.7B–$29.7B** in 2026.
- **Market Structure:** The sector exhibits **medium concentration (moderately fragmented)**—anchored by dominant ecosystem incumbents like **Microsoft (Active Directory / Entra ID)** and **Okta**, while the remaining share is distributed across specialized cloud-directory, hybrid-sync, and open-source providers.

---

## ☁️ SaaS / Hosted Platforms

| Product | Description | Company Size (Revenue / Valuation) | Pricing | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Google Cloud Identity (Secure LDAP Service)](https://google.com)** | Cloud-hosted identity platform featuring a Secure LDAP (LDAPS) interface so Google Workspace and Cloud Identity users can authenticate into traditional LDAP-dependent apps and infrastructure. | ~$350B+ annual revenue (Alphabet) | Cloud Identity Premium starts at $6.00/user/month (annual plan) or $7.20/user/month (flexible plan) | Cloud Identity Free includes up to 50 user licenses (increasable via support), but Secure LDAP requires Cloud Identity Premium |
| **[Microsoft Active Directory & Entra Domain Services](https://microsoft.com)** | Ubiquitous enterprise directory infrastructure uniting on-premises Active Directory Domain Services (AD DS) with cloud-managed Entra ID and managed LDAP/Kerberos domain controllers. | ~$245B+ annual revenue (Microsoft) | Standard SKU starts at ~$100+/month (hourly-metered, up to 25,000 objects & 3,000 auth/hr; scales to Enterprise and Premium SKUs) | No free tier; Azure Free Account provides $200 credit for 30 days (hourly billing rapidly consumes credits) |
| **[Red Hat Identity Management (Enterprise FreeIPA)](https://redhat.com)** | Commercial enterprise support and hardened distribution of FreeIPA delivering integrated LDAP, Kerberos, DNS, PKI Certificate Authority, and Active Directory trust for Red Hat Enterprise Linux fleets. | ~$62B+ annual revenue (IBM) / $34B acquisition valuation | Included with RHEL; Standard Production subscription starts at $349/year per system (Premium 24x7 starts at $1,299+/year) | 60-day self-supported RHEL evaluation trial; or free 1-year Red Hat Developer Subscription ($0/year for individual/dev use) |
| **[Oracle Unified Directory (OUD)](https://oracle.com)** | All-in-one enterprise directory solution combining high-scalability LDAPv3 storage, directory proxy, virtual directory, and multi-master replication for mission-critical Oracle and enterprise workloads. | ~$53B+ annual revenue (Oracle) | Licensed via Oracle Processor or Named User Plus (NUP) metrics (bundled in Oracle Directory Services Plus; requires Oracle Sales quote) | 30-day evaluation license for on-prem PoC download; or $300 OCI Free Trial credits for 30 days (no Always Free OUD PaaS) |
| **[Okta Universal Directory & LDAP Interface](https://okta.com)** | Cloud-native user store and cloud-hosted LDAP-as-a-Service enabling legacy LDAP applications, VPNs, and Linux servers to authenticate directly against Okta identities and MFA policies. | ~$2.92B annual revenue (~$35B market cap) | Starter Suite starts at $6/user/month (billed annually, $1,500/year minimum contract; standalone UD add-on ~$1–$2/user/month) | 30-day free trial (full Workforce Identity platform access; no credit card required) |
| **[PingDirectory (Ping Identity)](https://pingidentity.com)** | High-performance, cloud-ready enterprise LDAP directory engineered to store hundreds of millions of user profiles with sub-millisecond reads, fine-grained access controls, and multi-region sync. | ~$270M–$300M annual revenue ($2.8B acquisition valuation) | Enterprise bundles start at ~$35,000–$50,000+/year (PingOne cloud SaaS starts at ~$0.80–$3.00+/user/month; PingDirectory requires custom quote) | Guided platform free trial / developer evaluation available upon request via Ping Identity |
| **[JumpCloud Open Directory Platform](https://jumpcloud.com)** | Cloud directory service offering hosted LDAPv3, RADIUS, SSO, and cross-platform device management (Windows, macOS, Linux) without requiring on-premises domain controllers. | ~$105M–$150M ARR ($2.6B valuation) | Standalone modules start at $3/user/month billed annually ($4/month); Device Management starts at $9/user/month; SSO & MFA at $11/user/month | 30-day free trial for new accounts (no permanent free tier for new sign-ups; legacy accounts pre-Feb 2024 grandfathered up to 10 users & 10 devices) |
| **[Foxpass (by Splashtop)](https://foxpass.com)** | Cloud-hosted LDAP and RADIUS server built for engineering teams to manage SSH keys, Wi-Fi 802.1X, VPN logins, and server access synced from Google Workspace, Okta, or Entra ID. | ~$100M–$150M annual revenue ($1B+ unicorn valuation) | Standard & Advanced tiers (Cloud LDAP / Cloud PKI) priced per team/endpoints (~few thousand dollars/year for SMBs; requires Splashtop quote) | 30-day free trial with full access to Wi-Fi and server access control (no credit card required) |
| **[OneLogin Cloud Directory & Virtual LDAP](https://oneidentity.com)** | Unified cloud directory and virtual LDAP service bridging Active Directory, HRIS sources, and cloud identity providers into legacy on-premises applications. | ~$50M–$60M annual revenue (subsidiary of Quest Software) | Basic tier starts at $3.00/user/month; Essentials at $6.00/user/month; Business at $10.00/user/month | 30-day free trial for the OneLogin platform |
| **[Symas OpenLDAP Enterprise](https://symas.com)** | Enterprise-supported distribution of OpenLDAP with LMDB storage optimization, zero-downtime replication, security hardening, and 24/7 production SLA support. | <$20M estimated annual revenue (privately held) | Bronze Support starts at $1,000/instance/year; Gold Support starts at $6,000/instance/year (business hours) or $9,000/instance/year (24x7x365) | Core OpenLDAP software is $0 (open-source, unlimited use); no separate free trial for commercial SLA support |

---

## 🛠️ Open-Source GitHub Projects

- **[Authentik (`goauthentik/authentik`)](https://github.com/goauthentik/authentik)** [![GitHub stars](https://img.shields.io/github/stars/goauthentik/authentik?style=social&color=white)](https://github.com/goauthentik/authentik/stargazers)  
  Open-source Identity Provider (IdP) with built-in LDAP outpost support, SAML, OIDC, SCIM provisioning, and flexible authentication flows for self-hosted and enterprise environments.

- **[LLDAP (`lldap/lldap` - Light LDAP)](https://github.com/lldap/lldap)** [![GitHub stars](https://img.shields.io/github/stars/lldap/lldap?style=social&color=white)](https://github.com/lldap/lldap/stargazers)  
  Modern, lightweight, opinionated open-source LDAP authentication server written in Rust with a clean web UI—purpose-built for self-hosted apps (Nextcloud, Jellyfin, Authelia, Authentik) without complex schema overhead.

- **[Kanidm (`kanidm/kanidm`)](https://github.com/kanidm/kanidm)** [![GitHub stars](https://img.shields.io/github/stars/kanidm/kanidm?style=social&color=white)](https://github.com/kanidm/kanidm/stargazers)  
  Security-hardened, modern identity management server written in Rust offering read-only LDAPv3 compatibility alongside OAuth2/OIDC, RADIUS, SSH key distribution, and hardware WebAuthn passkeys.

- **[Docker OpenLDAP (`osixia/docker-openldap`)](https://github.com/osixia/docker-openldap)** [![GitHub stars](https://img.shields.io/github/stars/osixia/docker-openldap?style=social&color=white)](https://github.com/osixia/docker-openldap/stargazers)  
  Popular containerized OpenLDAP image with TLS/LDAPS automation, multi-master replication support, and environment-variable-driven bootstrapping for Kubernetes and Docker deployments.

- **[GLAuth (`glauth/glauth`)](https://github.com/glauth/glauth)** [![GitHub stars](https://img.shields.io/github/stars/glauth/glauth?style=social&color=white)](https://github.com/glauth/glauth/stargazers)  
  Lightweight, zero-dependency LDAP authentication server written in Go, supporting TOML/SQLite/PostgreSQL backends and pluggable handlers for DevOps and homelab environments.

- **[FreeIPA (`freeipa/freeipa`)](https://github.com/freeipa/freeipa)** [![GitHub stars](https://img.shields.io/github/stars/freeipa/freeipa?style=social&color=white)](https://github.com/freeipa/freeipa/stargazers)  
  Comprehensive open-source integrated identity and authentication suite combining 389 Directory Server (LDAP), MIT Kerberos KDC, Dogtag PKI CA, BIND DNS, and HBAC/sudo policies for Linux/Unix networks.

- **[Samba Active Directory Domain Controller (`samba-team/samba`)](https://github.com/samba-team/samba)** [![GitHub stars](https://img.shields.io/github/stars/samba-team/samba?style=social&color=white)](https://github.com/samba-team/samba/stargazers)  
  Industry-standard open-source re-implementation of SMB/CIFS and Active Directory Domain Services providing full LDAP, Kerberos, Group Policy (GPO), and Windows domain join compatibility.

- **[phpLDAPadmin (`leenooks/phpLDAPadmin`)](https://github.com/leenooks/phpLDAPadmin)** [![GitHub stars](https://img.shields.io/github/stars/leenooks/phpLDAPadmin?style=social&color=white)](https://github.com/leenooks/phpLDAPadmin/stargazers)  
  Classic web-based LDAP administration console enabling sysadmins to browse directory trees, manage users/groups, edit attributes, and import/export LDIF files from any browser.

- **[OpenLDAP (`openldap/openldap`)](https://github.com/openldap/openldap)** [![GitHub stars](https://img.shields.io/github/stars/openldap/openldap?style=social&color=white)](https://github.com/openldap/openldap/stargazers)  
  Flagship, ultra-fast open-source implementation of the Lightweight Directory Access Protocol (LDAPv3) backed by the Lightning Memory-Mapped Database (LMDB) and multi-provider replication (`syncrepl`).

- **[LDAP Account Manager (`LDAPAccountManager/lam`)](https://github.com/LDAPAccountManager/lam)** [![GitHub stars](https://img.shields.io/github/stars/LDAPAccountManager/lam?style=social&color=white)](https://github.com/LDAPAccountManager/lam/stargazers)  
  Feature-rich web frontend for managing Unix, Samba, Kolab, and Asterisk entries stored in an LDAP directory, complete with PDF export, bulk CSV upload, and self-service password reset.

- **[389 Directory Server (`389ds/389-ds-base`)](https://github.com/389ds/389-ds-base)** [![GitHub stars](https://img.shields.io/github/stars/389ds/389-ds-base?style=social&color=white)](https://github.com/389ds/389-ds-base/stargazers)  
  Enterprise-grade, high-concurrency open-source LDAPv3 server developed by Fedora/Red Hat featuring multi-supplier replication, online schema updates, dynamic plugins, and a modern Cockpit web UI.

- **[Apache Directory Server (`apache/directory-server`)](https://github.com/apache/directory-server)** [![GitHub stars](https://img.shields.io/github/stars/apache/directory-server?style=social&color=white)](https://github.com/apache/directory-server/stargazers)  
  Embeddable, extensible open-source LDAPv3 and Kerberos v5 server written in pure Java—widely used both in production and as an in-memory directory for automated integration testing.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Enterprise-Directory-Services-LDAP&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Enterprise-Directory-Services-LDAP&type=date&legend=top-left)

---

## 🤝 How to Contribute

Contributions are welcome! Please open a Pull Request to add or update entries:
1. Keep descriptions factual, concise, and focused on LDAP/directory capabilities.
2. Link to official websites or official GitHub repositories.
3. For SaaS entries, include verified starting pricing, company size, and free tier/trial limits.

---

## ⚠️ Disclaimer

All trademarks, product names, and company logos are the property of their respective owners. Pricing, revenue/valuation figures, and free tier limits are compiled from public sources and vendor documentation and are subject to change.

---

## 💖 Support

Thank you for exploring **Awesome Enterprise Directory Services (LDAP)**! If you found this curated list helpful:

- ⭐ **Star** this repository to help others discover it.
- 🍴 **Fork** it to customize or contribute your own additions.
- 📢 **Share** it with your team, IAM architects, and sysadmin communities.
- ☕ **Buy me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007) to support ongoing maintenance and updates.
