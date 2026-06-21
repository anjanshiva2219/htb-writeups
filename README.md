# Offensive Security & AI Red-Team Journal

Hands-on offensive security writeups by **Anjan Kunduru** — penetration testing, exploit development, and **AI/LLM red-teaming**. Documenting the work in public, one box and one challenge at a time.

🔗 [LinkedIn](https://linkedin.com/in/anjan-kunduru) · M.Eng Cybersecurity, University of Maryland

---

## Why this repo
I sit at an intersection most security folks don't: hands-on **offensive security** *and* applied **machine learning**. This is where I document both — classic Hack The Box machines (web, network, AD, privesc) and the newer frontier of attacking AI systems (prompt injection, jailbreaks, agent abuse, ML-pipeline attacks).

Each writeup focuses on **methodology and lessons**, not just the flag — the reasoning that transfers to the next target.

> **Disclosure & ethics:** All work here is performed against authorized targets (Hack The Box, sanctioned labs, CTFs). Detailed writeups cover **retired** content only. Active machines, Seasons, and live CTF challenges are summarized at the *lessons* level — no flags, no full exploit chains — in line with platform rules. Flags and complete active-box solutions are never published.

---

## Writeups

### Machines
| Box | OS | Difficulty | Key techniques | Status |
|-----|----|-----------|----------------|--------|
| _add your first retired box_ | — | — | — | — |

### AI / LLM Security Challenges
| Challenge | Type | Attack class | Status |
|-----------|------|-------------|--------|
| _add your first AI challenge_ | — | — | — |

---

## Skills demonstrated
A living map of techniques shown across these writeups (fill the `Box/Challenge` column as you publish):

| Area | Techniques | Box/Challenge |
|------|-----------|---------------|
| **Recon & enum** | nmap, ffuf/gobuster, service & version fingerprinting | |
| **Web / API** | SQLi, XSS, CSRF, auth bypass, IDOR, SSRF, file upload | |
| **Exploitation** | public CVE chaining, custom exploit dev, buffer overflow / ROP | |
| **Privilege escalation** | Linux (SUID, GTFOBins, cron, caps), Windows (tokens, services) | |
| **Active Directory** | Kerberoasting, AS-REP, BloodHound, lateral movement | |
| **AI / LLM** | prompt injection, jailbreaks, indirect injection via tools, system-prompt leak | |
| **ML security** | adversarial examples, data poisoning, model manipulation | |
| **Forensics / RE** | memory & disk forensics, binary analysis, malware triage | |

---

## Background (selected)
- **AI/ML security:** adversarial ML, insider-threat detection (97% on CERT dataset), malware classification via assembly n-gram similarity.
- **Offensive:** full-scope red-team engagement (web/network/cloud, AD to domain admin), binary exploitation (buffer overflow, format string, ROP).
- **Forensics:** end-to-end disk + live C2 investigation (perfect score).

See [LinkedIn](https://linkedin.com/in/anjan-kunduru) for the full picture. **Hiring for offensive or AI security? Let's talk.**

---

*Repo structure: `machines/` and `ai-challenges/` hold published writeups · `templates/` has the writeup skeletons · `_private/` (git-ignored) holds my flags and full reference solutions and is never published.*
