---
layout: post
title: "Action Required: Manual update and security vulnerability disclosure"
author: Jacob Weisz
authorUrl: https://github.com/ocdtrekkie
---

We have been made aware of three significant vulnerabilities in Sandstorm. Two of them are within the components formerly known as "Sandstorm for Work" and will only apply to some installations, but one is available on all unpatched Sandstorm servers. All three were discovered by Michael Nutt with the assistance of AI tools.

For Sandstorm.io builds (0.308 and earlier)
---

We strongly recommend [migrating to Sandstorm.org releases](https://docs.sandstorm.org/en/latest/administering/migrate-from-io/) to ensure you get security fixes. Sandstorm servers on versions less than or equal to 0.308 require a manual migration to Sandstorm.org releases to receive updates. As some server administrators may not be ready to migrate, we include mitigation information and advice below for continuing to operate version 0.308 for the near future.

For Sandstorm builds (0.309 and later)
---

Unfortunately, alongside this release we discovered **our automatic update verification function fails to work on many systems**. If you are on our Sandstorm.org releases (builds 0.309 through 0.312), you will need to [run this manual update script](https://install.sandstorm.org/manualupdate.sh) to get back on track.

GHSA-vpw2-x6v7-c67m: Unauthenticated access to system log
---

This is the least severe (6.9 with CVSS4.0) of the three vulnerabilities, but it affects all Sandstorm servers.

[GHSA-vpw2-x6v7-c67m](https://github.com/sandstorm-org/sandstorm/security/advisories/GHSA-vpw2-x6v7-c67m) describes how to access the system log as an unauthenticated user. Some third-party DNS provider plugins for the built-in Let's Encrypt support may leak credentials in the system log, so you may wish to rotate these.

This is fixed in build 0.311.

If you are on 0.308 and you have a WAF or proxy in front of your Sandstorm server, you may be able to block access to the path to mitigate this vulnerability. Alternatively, as the log is not needed by Sandstorm, you could use a script to aggressively truncate this log.

GHSA-252r-xwh2-w6qp: Authentication bypass via unauthenticated LDAP binds
---

This is a critical vulnerability (9.1 with CVSS4.0) if you use LDAP on your Sandstorm server.

[GHSA0252r-xwh2-w6qp](https://github.com/sandstorm-org/sandstorm/security/advisories/GHSA-252r-xwh2-w6qp) describes an authentication bypass for the LDAP login method. If you have a vulnerable LDAP configuration, mitigate this vulnerability now. We cannot overstate how important this is.

This is fixed in build 0.311.

If you are on 0.308 and you have LDAP as a configured authentication provider, please verify you do not allow unauthenticated binds. Most LDAP servers do not allow unauthenticated binds by default, but most notably Microsoft Active Directory still does, and only introduced the ability to disable them in Windows Server 2019. The alternative is to disable LDAP authentication on your Sandstorm server.

GHSA-c4fq-wc6q-wxg4: SAML authentication bypass via XML signature wrapping and unsigned response content leads to account takeover
---

This is a critical vulnerability (9.3 with CVSS4.0) if you use SAML on your Sandstorm server.

[GHSA-c4fq-wc6q-wxg4](https://github.com/sandstorm-org/sandstorm/security/advisories/GHSA-c4fq-wc6q-wxg4) describes significant weaknesses in Sandstorm's SAML implementation. These vulnerabilities allow a user with valid credentials to log in as any other user.  Additionally, in some configurations, Sandstorm's SAML authentication would accept unsigned assertions, allowing anyone to log in as any user.

This is fixed in build 0.312.

If you are on 0.308 and you have SAML as a configured authentication provider, we recommend disabling SAML on your Sandstorm server until you can migrate to a newer release.

A note regarding CVEs
---

We requested CVEs for all three of these advisories from GitHub. Unfortunately, GitHub's response time for CVEs currently is [over five weeks](https://github.com/orgs/community/discussions/206454#discussioncomment-18358560). We will update this blog when we receive CVE identifiers, but in the interim we will defer to GHSA identifiers.

It's unfortunately quite hard to get CVE identifiers for open source vulnerabilities today. The structure of the CNA program means there is only one correct CNA to file with for any given product, and unless you [become your own CNA](https://github.com/ossf/wg-vulnerability-disclosures/blob/main/docs/guides/becoming-a-cna-as-an-open-source-org-or-project.md), getting numbers in a timely manner appears to be quite hard.

In order to even submit through GitHub, we needed to have control of the related repository, which [has now taken place](https://github.com/sandstorm-org/sandstorm). We've since opened private security vulnerability reporting through GitHub.