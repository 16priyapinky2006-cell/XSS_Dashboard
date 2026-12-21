# XSS Detection & Defense Lab

A hands-on cybersecurity project demonstrating Cross-Site Scripting (XSS) vulnerability exploitation and mitigation using DVWA (Damn Vulnerable Web Application).

## ⚠️ For local educational use only - not a production app

## Setup
docker-compose up -d
Access: http://localhost:4280 (admin/password)

## Vulnerability Demonstrated
Reflected XSS in the "What's your name?" field - payload `<script>alert(document.cookie)</script>` executed and exposed the session cookie.

## Defense Implemented
Added a Content-Security-Policy header (`default-src 'self'; script-src 'self'`) via Apache config (`apache-csp-config.conf`), blocking inline script execution.

## Result
- Before CSP: payload triggered an alert popup showing the session cookie
- After CSP: script was blocked; browser console showed a CSP violation error, and the input rendered as plain text

## Files
- `docker-compose.yml` — DVWA container setup
- `htaccess-with-csp.txt` — CSP rule (not enforced by Apache due to AllowOverride)
- `apache-csp-config.conf` — working CSP config applied at VirtualHost level
