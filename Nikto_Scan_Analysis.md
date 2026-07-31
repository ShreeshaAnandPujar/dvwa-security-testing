# Nikto Web Server Scan Analysis

This guide documents the web server vulnerability scan conducted against the DVWA host using the Nikto Web Server Scanner, analyzing the results and proposing server hardening mitigations.

---

## 👤 Author Information
- **Prepared by**: Shreesha Anand Pujar  
- **LinkedIn**: [Shreesha Anand Pujar](https://www.linkedin.com/in/shreesha-anand-pujar-ba1b96369/)  
- **Date**: August 2025  

---

## 📌 Nikto Scanner Overview
**Nikto** is an open-source web server scanner that performs comprehensive tests against web servers for multiple items, including:
- Over 6,700 potentially dangerous files/programs.
- Outdated versions of server software.
- Specific version-related problems.
- Server configuration items (e.g., directory listing enabled, exposed administrative pages, missing headers).

---

## 🧪 Scan Execution

The scan was executed against the target web host (localhost/127.0.0.1) and exported to an HTML format for presentation.

### Scan Command:
```bash
nikto -h http://127.0.0.1 -o dvwa-nikto-report.html -Format html
```

---

## 🔍 Key Findings & Security Risks

The scanner identified several critical configuration issues, missing security headers, and outdated components.

### 1. Information Disclosure (Apache Server & PHP Details)
- **Finding**: The server banners expose detailed version information (e.g., Apache version, PHP version).
- **Risk**: Attackers can search for known public exploits (CVEs) specific to the running version of the software.

### 2. Directory Listing Enabled
- **Finding**: Indexes are enabled, allowing users to browse directory structures where index pages (like `index.php` or `index.html`) are missing.
- **Risk**: Exposure of internal folder structures, configuration scripts, backup files, and source code.

### 3. Exposed Sensitive Administration and Status Pages
- **Finding**: The Apache Server Status page and config/setup directories were accessible without authentication.
- **Risk**: Leakage of real-time server statistics, active client IPs, and server load details.

### 4. Missing Security Headers
- **Finding**: Essential security headers such as `X-Frame-Options`, `X-Content-Type-Options`, and HTTP Strict Transport Security (`HSTS`) were missing.
- **Risk**: Increases susceptibility to clickjacking, MIME-sniffing, and credential sniffing over unencrypted channels.

![Nikto Scan Report](Tools/NiktoReport.html.png)

---

## 🛡️ Remediation & Server Hardening

To secure the Apache and PHP environment against the findings, the following actions must be taken:

### 1. Disable Server Signatures & Hide Version Details
Edit the Apache configuration file (e.g., `/etc/apache2/apache2.conf` or `/etc/httpd/conf/httpd.conf`):
```apache
# Turn off signature on server-generated pages
ServerSignature Off

# Only return "Apache" in the Server header instead of full version/OS details
ServerTokens Prod
```

### 2. Disable Directory Indexes (Listing)
Disable directory listing by modifying the directory options in the Apache configuration:
```apache
<Directory /var/www/>
    Options -Indexes +FollowSymLinks
    AllowOverride None
    Require all granted
</Directory>
```
*(Removing `Indexes` prevents browsing folders directly).*

### 3. Restrict Access to Status & Configuration Directories
Restrict access to the Apache status module:
```apache
<Location "/server-status">
    SetHandler server-status
    Require local
</Location>
```

### 4. Implement Security Headers
Add security headers to the Apache configuration or `.htaccess`:
```apache
Header set X-Frame-Options "DENY"
Header set X-Content-Type-Options "nosniff"
Header set X-XSS-Protection "1; mode=block"
Header set Content-Security-Policy "default-src 'self';"
```
*(Requires the `headers` Apache module enabled: `a2enmod headers`).*
