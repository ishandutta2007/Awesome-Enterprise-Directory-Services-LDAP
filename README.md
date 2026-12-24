# Awesome-Enterprise-Directory-Services-LDAP

# Top Enterprise Directory Services (LDAP) Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Enterprise LDAPv3 Directory Servers, Active Directory-Compatible Domain Controllers, Kerberos & RADIUS Authentication, SCIM Provisioning, Web Admin Consoles & Identity Federation Bridges*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Directory Services (LDAP)**. These servers, cloud directories, and authentication bridges serve as the authoritative system of record for organizational users, groups, organizational units (OUs), SSH public keys, and device identities—authenticating infrastructure, Linux/Windows endpoints, VPNs, Wi-Fi (802.1X), and legacy enterprise apps via LDAPv3, LDAPS, Kerberos, RADIUS, and SCIM.

**Examples** include Oracle Unified Directory (OUD), Microsoft Active Directory & Entra Domain Services, Okta Universal Directory, JumpCloud, PingDirectory, FreeIPA (Red Hat IdM), OpenLDAP (Enterprise/Symas), Google Cloud Identity (Secure LDAP), Foxpass (Splashtop), and OneLogin Cloud Directory (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, full-featured LDAPv3 & Active Directory domain controllers (OpenLDAP, 389 Directory Server, Samba AD DC, FreeIPA, Apache Directory Server), lightweight modern LDAP/IdP servers (LLDAP, Kanidm, Glauth, Authentik), and web administration & sync engines (phpLDAPadmin, LAM, Apache Directory Studio, LSC) — ideal for IAM architects, Linux/Windows sysadmins, SecOps engineers, and infrastructure teams.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle Unified Directory (OUD)](https://oracle.com)**  
  All-in-one enterprise directory solution combining high-scalability LDAPv3 storage, directory proxy, virtual directory, and multi-master replication for mission-critical Oracle and enterprise workloads.

- **[Microsoft Active Directory & Entra Domain Services](https://microsoft.com)**  
  Ubiquitous enterprise directory infrastructure uniting on-premises Active Directory Domain Services (AD DS) with cloud-managed Entra ID and managed LDAP/Kerberos domain controllers.

- **[Okta Universal Directory & LDAP Interface](https://okta.com)**  
  Cloud-native user store and cloud-hosted LDAP-as-a-Service enabling legacy LDAP applications, VPNs, and Linux servers to authenticate directly against Okta identities and MFA policies.

- **[JumpCloud Open Directory Platform](https://jumpcloud.com)**  
  Cloud directory service offering hosted LDAPv3, RADIUS, SSO, and cross-platform device management (Windows, macOS, Linux) without requiring on-premises domain controllers.

- **[PingDirectory (Ping Identity)](https://pingidentity.com)**  
  High-performance, cloud-ready enterprise LDAP directory engineered to store hundreds of millions of user profiles with sub-millisecond reads, fine-grained access controls, and multi-region sync.

- **[Red Hat Identity Management (Enterprise FreeIPA)](https://redhat.com)**  
  Commercial enterprise support and hardened distribution of FreeIPA delivering integrated LDAP, Kerberos, DNS, PKI Certificate Authority, and Active Directory trust for Red Hat Enterprise Linux fleets.

- **[Symas OpenLDAP Enterprise](https://symas.com)**  
  Enterprise-supported distribution of OpenLDAP with LMDB storage optimization, zero-downtime replication, security hardening, and 24/7 production SLA support.

- **[Google Cloud Identity (Secure LDAP Service)](https://google.com)**  
  Cloud-hosted identity platform featuring a Secure LDAP (LDAPS) interface so Google Workspace and Cloud Identity users can authenticate into traditional LDAP-dependent apps and infrastructure.

- **[Foxpass (by Splashtop)](https://foxpass.com)**  
  Cloud-hosted LDAP and RADIUS server built for engineering teams to manage SSH keys, Wi-Fi 802.1X, VPN logins, and server access synced from Google Workspace, Okta, or Entra ID.

- **[OneLogin Cloud Directory & Virtual LDAP](https://oneidentity.com)**  
  Unified cloud directory and virtual LDAP service bridging Active Directory, HRIS sources, and cloud identity providers into legacy on-premises applications.

## Open-Source GitHub Projects

- **[OpenLDAP (`openldap/openldap`)](https://github.com)**  
  Flagship, ultra-fast open-source implementation of the Lightweight Directory Access Protocol (LDAPv3) backed by the Lightning Memory-Mapped Database (LMDB) and multi-provider replication (`syncrepl`).

- **[389 Directory Server (`389ds/389-ds-base`)](https://github.com)**  
  Enterprise-grade, high-concurrency open-source LDAPv3 server developed by Fedora/Red Hat featuring multi-supplier replication, online schema updates, dynamic plugins, and a modern Cockpit web UI.

- **[FreeIPA (`freeipa/freeipa`)](https://github.com)**  
  Comprehensive open-source integrated identity and authentication suite combining 389 Directory Server (LDAP), MIT Kerberos KDC, Dogtag PKI CA, BIND DNS, and HBAC/sudo policies for Linux/Unix networks.

- **[Samba Active Directory Domain Controller (`samba-team/samba`)](https://github.com)**  
  Industry-standard open-source re-implementation of SMB/CIFS and Active Directory Domain Services providing full LDAP, Kerberos, Group Policy (GPO), and Windows domain join compatibility.

- **[LLDAP (`lldap/lldap` - Light LDAP)](https://github.com)**  
  Modern, lightweight, opinionated open-source LDAP authentication server written in Rust with a clean web UI—purpose-built for self-hosted apps (Nextcloud, Jellyfin, Authelia, Authentik) without complex schema overhead.

- **[Kanidm (`kanidm/kanidm`)](https://github.com)**  
  Security-hardened, modern identity management server written in Rust offering read-only LDAPv3 compatibility alongside OAuth2/OIDC, RADIUS, SSH key distribution, and hardware WebAuthn passkeys.

- **[Apache Directory Server (`apache/directory-server`)](https://github.com)**  
  Embeddable, extensible open-source LDAPv3 and Kerberos v5 server written in pure Java—widely used both in production and as an in-memory directory for automated integration testing.

- **[GLAuth (`glauth/glauth`)](https://github.com)**  
  Ultra-lightweight, single-binary open-source LDAP authentication server written in Go configured via simple TOML/SQLite/PostgreSQL backends for centralized Linux SSH and app logins.

- **[OpenDJ (Open Identity Platform Community Fork)](https://github.com)**  
  Community-maintained open-source Java LDAPv3 directory server (continuation of ForgeRock OpenDJ) offering multi-master replication, REST-to-LDAP gateways, and high scalability.

- **[Authentik (`goauthentik/authentik`)](https://github.com)**  
  Flexible open-source Identity Provider (IdP) featuring a built-in LDAP Outpost that exposes cloud/SSO users, groups, and MFA policies over standard LDAP/LDAPS to legacy apps.

- **[Keycloak (`keycloak/keycloak`)](https://github.com)**  
  CNCF open-source Identity and Access Management platform featuring bidirectional LDAP and Active Directory user federation, Kerberos SPNEGO login, and attribute/group mappers.

- **[Dex (`dexidp/dex`)](https://github.com)**  
  Lightweight CNCF open-source OpenID Connect (OIDC) federated identity broker bridging upstream OpenLDAP, 389-DS, and Active Directory groups into Kubernetes and cloud-native tools.

- **[Authelia (`authelia/authelia`)](https://github.com)**  
  Open-source authentication and authorization server providing 2FA/WebAuthn SSO backed natively by OpenLDAP, LLDAP, or Active Directory directories.

- **[Apache Directory Studio (`apache/directory-studio`)](https://github.com)**  
  Premier cross-platform open-source desktop LDAP browser, schema editor, LDIF importer/exporter, and ACI/ACL visual workbench for managing any LDAPv3 server.

- **[LDAP Account Manager (`LDAPAccountManager/lam`)](https://github.com)**  
  Feature-rich open-source web frontend for managing POSIX users, Samba accounts, organizational units, SSH keys, and password policies in OpenLDAP and 389 Directory Server.

- **[phpLDAPadmin (`leenooks/phpLDAPadmin`)](https://github.com)**  
  Classic, widely deployed open-source web-based LDAP administration tool for browsing directory trees, editing LDIF attributes, and managing schemas across LDAP servers.

- **[SSSD (`SSSD/sssd` - System Security Services Daemon)](https://github.com)**  
  Essential open-source Linux client daemon providing cached offline authentication, identity resolution, and sudo/HBAC policy enforcement against LDAP, FreeIPA, and Active Directory.

- **[FreeRADIUS (`FreeRADIUS/freeradius-server`)](https://github.com)**  
  World's most widely deployed open-source RADIUS server seamlessly querying OpenLDAP, FreeIPA, and Active Directory to authenticate Wi-Fi 802.1X, VPNs, and network switches.

- **[LSC (`lsc-project/lsc` - LDAP Synchronization Connector)](https://github.com)**  
  Open-source identity synchronization engine designed to replicate and transform user and group records between SQL databases, CSV/HR feeds, Active Directory, and OpenLDAP.
