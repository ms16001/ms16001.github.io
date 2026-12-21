# Musa Scott — Cybersecurity Portfolio

This repository powers [ms16001.github.io](https://ms16001.github.io), a recruiter-focused professional portfolio for cybersecurity and IT work.

## Case studies

Full write-ups and evidence for every lab are collected in one repository, [security-operations-lab](https://github.com/ms16001/security-operations-lab).

### SOC home lab (`project-soc-lab.html`)

Part 1 documents building a small enterprise SOC on an Apple Silicon Mac: a Samba Active Directory domain controller, a domain-joined Windows 11 workstation with Sysmon, and Splunk collecting Windows, Sysmon, Linux, and Samba audit logs. Full build notes live in [security-operations-lab/soc-home-lab](https://github.com/ms16001/security-operations-lab/tree/main/soc-home-lab).

### TCP attacks & defensive analysis (`project-tcp.html`)

The TCP security lab documents six stages of an authorized SEED Labs investigation:

1. SYN flooding with SYN cookies disabled
2. SYN-cookie mitigation comparison
3. Manual TCP reset spoofing
4. Automated TCP reset injection
5. TCP session hijacking
6. Reverse-shell impact demonstration

Every stage includes an original screenshot, a concise technical explanation, and a recruiter note identifying the evidence to inspect.

## Technology

- Semantic HTML
- Responsive CSS
- Minimal vanilla JavaScript
- GitHub Pages deployment from `main`

## Local preview

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Responsible-use note

All security activity shown on this site was performed in an authorized, isolated educational environment against disposable Docker containers. The site does not provide operational instructions for targeting third-party systems.
