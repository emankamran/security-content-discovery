# Content Discovery in Practice: A Security SME Case Study

## Executive Summary

I explored content discovery on a training web application as a personal learning project — mainly for fun and exploration. This write-up summarized what I tried, what worked, and what I learned, covering manual, automated, and OSINT techniques with reproducible steps and screenshots.

## Scope and Objectives

- Identify hidden or unlinked content (files, directories, endpoints)
- Enumerate indicators of the underlying framework and versions
- Trace client-side behaviors that may expose content or hints
- Produce a repeatable workflow for junior analysts and stakeholders

## Environment

- Target: Acme IT Support (THM lab)
- Analyst Workstation: THM AttackBox (Firefox, curl, ffuf, dirb, gobuster)
- Platform: TryHackMe (THM) training environment
- Evidence: Screenshots stored in `screenshots/`

## Methodology and Evidence

In this personal project, I explored practical ways to discover hidden or private content on a webserver that could lead to new vulnerabilities.

### What Is Content Discovery?

Firstly, I asked: in the context of web application security, what is content? Content could be many things—a file, video, picture, backup, or a website feature.I wasn’t focused on the obvious; I targeted items not immediately presented and often not intended for public access.

This content could be, for example, pages or portals intended for staff usage, older versions of the website, backup files, configuration files, administration panels, etc.

I covered three approaches: Manual, Automated, and OSINT (Open-Source Intelligence).

I used the TryHackMe AttackBox for all steps in this walkthrough.

I began with several manual checks to start discovering more content.

### Robots.txt

The robots.txt file tells search engines which pages they are and aren’t allowed to index. It is common to restrict areas like admin portals or customer files. I used this file as a roadmap to paths owners didn’t intend to expose.

I reviewed `http://10.201.86.161/robots.txt` in Firefox on the AttackBox to identify disallowed paths.

![robots.txt disallow example](../screenshots/robots-disallow-staff-portal.png)

### Favicon

The favicon is a small icon displayed in the browser tab for site branding.

When frameworks are used, default favicons are sometimes left in place. I hashed and compared the favicon against OWASP’s database (`https://wiki.owasp.org/index.php/OWASP_favicon_database`) to infer the stack, then pivoted to external docs for more details.

Practical Exercise:

On the AttackBox, I opened `https://static-labs.tryhackme.cloud/sites/favicon/` and confirmed a favicon was present (tab icon).

Viewing the page source, I noted a link to `images/favicon.ico`.

I downloaded and hashed the favicon to look it up in the OWASP database:

![Favicon hash via curl | md5sum](../screenshots/favicon-md5-hash.png)

Compare the hash to the OWASP favicon database to infer the framework/stack:

![OWASP favicon database](../screenshots/owasp-favicon-database.png)

![OWASP favicon database match](../screenshots/owasp-favicon-database-match.png)

### Sitemap.xml

Unlike robots.txt, `sitemap.xml` lists content intended for indexing. I often found legacy or hard-to-navigate pages here that still resolved.

I reviewed `http://10.201.86.161/sitemap.xml` for additional, less-visible content.

![sitemap.xml revealing hidden paths](../screenshots/sitemap-xml-hidden-path.png)

### HTTP Headers

When I made requests, I inspected HTTP response headers to learn webserver and runtime details (e.g., NGINX and PHP versions) and assessed potential vulnerabilities. I used verbose curl to view headers:

```bash
curl -v http://10.201.86.161/ -o /dev/null
```

![HTTP headers with server and flag](../screenshots/curl-verbose-http-headers.png)

### Framework Stack

After inferring the framework (via favicon or source clues like comments/credits), I visited the framework’s site to learn defaults and documentation paths that often led to discoverable content.

In the Acme IT Support site (`http://10.201.86.161`), I found a footer comment with a page load time and a link to `https://static-labs.tryhackme.cloud/sites/thm-web-framework`. The documentation revealed the framework’s admin path, which I validated on the target.

![Framework admin portal (THM Web Framework)](../screenshots/thm-web-framework-admin-login.png)

## Manual Discovery Checklist

- robots.txt: Enumerate disallowed paths for administrative or internal areas
- sitemap.xml: List intended indexed content, including legacy or niche pages
- Page Source: Comments, credits, framework links, and hard-coded asset paths
- Favicon Hash: Compare against known framework icons to infer stack
- Response Headers: `Server`, `X-Powered-By`, and framework-specific hints

## Automated Discovery (Lab-Ready Commands)

From the AttackBox, I ran automated enumeration to discover common files and directories. I tuned status codes and threads for stability.

I used `SecLists` (preinstalled on AttackBox) for robust coverage of common routes and file types.

Example tool outputs from my run:

![ffuf enumeration results](../screenshots/ffuf-enumeration-results.png)

![gobuster enumeration results](../screenshots/gobuster-enumeration-results.png)

## OSINT Augmentation

- Google Dorks: `site:target.tld inurl:admin`, `filetype:pdf`, `intitle:login`
- Wappalyzer: Rapid technology fingerprinting (frameworks, CMS, services)
- Wayback Machine: Historic routes that may remain live
- GitHub: Public repos, code leaks, and configuration artifacts
- Cloud Storage: Patterns like `{name}.s3.amazonaws.com` for exposed buckets

## Findings and Recommendations

- Hidden Routes: I surfaced secret/unlinked paths via source review
- Browsable Directories: Disable directory listing and remove sensitive files
- Outdated Framework Signals: Remove version banners; patch to supported releases
- Client-Side Reliance: Never protect sensitive data with UI-only blockers
- Observable Endpoints: Apply authentication/authorization and minimize error leakage

## Remediation priorities:

1. Disable autoindex; restrict static directories
2. Remove sensitive comments, banners, and version identifiers
3. Patch frameworks and dependencies promptly
4. Enforce server-side access controls; treat client code as transparent
5. Review AJAX endpoints for least privilege and minimal disclosure

## Appendix: Repro Steps (Condensed)

1. Browsed the homepage → viewed source → collected hinted routes
2. Checked `robots.txt` and `sitemap.xml`
3. Probed static asset directories and confirmed listings
4. Noted framework hints; validated versions and admin paths
5. Used DevTools (Inspector, Sources, Network) to capture behavior and endpoints
6. Ran automated enumeration (ffuf/dirb/gobuster) with SecLists
