---
layout: single
title: "Write-ups"
permalink: /writeups/
author_profile: true
classes: wide
toc: true
toc_label: "Write-ups"
toc_icon: "pen"
---

<style>
.write-page {
  --green: #024115;
  --dark: #062b18;
  --gold: #c69b35;
  --light: #f0f6f1;
  color: #26352b;
  line-height: 1.75;
}

.write-page .hero {
  background: linear-gradient(135deg, #062b18, #07552b);
  color: white;
  padding: 55px 25px;
  border-radius: 18px;
  border-bottom: 5px solid var(--gold);
  text-align: center;
  margin: 20px 0 35px;
}

.write-page .hero .eyebrow {
  color: #e3c16b;
  text-transform: uppercase;
  letter-spacing: 3px;
  font-size: .8rem;
  font-weight: 800;
}

.write-page .hero h1 {
  color: white;
  font-size: clamp(2.2rem, 5vw, 3.5rem);
  margin: 12px 0;
}

.write-page .hero p {
  color: #e8f2e9;
  max-width: 680px;
  margin: 0 auto;
}

.write-page .section-title {
  color: var(--green);
  border-bottom: 2px solid var(--gold);
  padding-bottom: 12px;
  margin: 40px 0 22px;
}

.write-page .grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 20px;
  margin: 25px 0;
}

.write-page .card {
  background: white;
  border: 1px solid #dce8df;
  border-top: 4px solid var(--green);
  border-radius: 14px;
  padding: 27px 20px;
  box-shadow: 0 5px 18px rgba(0,0,0,.05);
  transition: transform .25s ease, box-shadow .25s ease;
}

.write-page .card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 25px rgba(0,0,0,.10);
}

.write-page .card h3 {
  color: var(--green);
  border: 0;
  margin: 10px 0;
}

.write-page .card p {
  font-size: .9rem;
  color: #66736a;
  margin-bottom: 12px;
}

.write-page .card a {
  color: var(--green);
  font-weight: 800;
  text-decoration: none;
}

.write-page .card a:hover {
  color: #a47b20;
  text-decoration: underline;
}

.write-page .label {
  color: #8a681e;
  font-size: .75rem;
  font-weight: 800;
  letter-spacing: 1px;
  text-transform: uppercase;
}

.write-page .tag {
  display: inline-block;
  background: #e8f2e9;
  color: #024115;
  border: 1px solid #c9dfcc;
  padding: 4px 10px;
  border-radius: 30px;
  font-size: .75rem;
  font-weight: 700;
  margin: 3px 3px 0 0;
}

.write-page .badge {
  display: inline-block;
  padding: 4px 11px;
  border-radius: 30px;
  font-size: .75rem;
  font-weight: 800;
}

.write-page .badge-easy { background: #e8f2e9; color: #024115; border: 1px solid #c9dfcc; }
.write-page .badge-medium { background: #fffaf0; color: #8a681e; border: 1px solid #ead9ad; }
.write-page .badge-hard { background: #fdecea; color: #8b1e1e; border: 1px solid #f0c2c2; }
.write-page .badge-progress { background: #fffaf0; color: #8a681e; border: 1px solid #ead9ad; }

.write-page .intro {
  background: var(--light);
  border-left: 5px solid var(--green);
  border-radius: 9px;
  padding: 22px;
}

.write-page .featured {
  background: var(--light);
  border: 1px solid #d9e7dc;
  border-left: 5px solid var(--gold);
  border-radius: 12px;
  padding: 28px;
}

.write-page .featured h3 { color: var(--green); border: 0; margin-top: 0; }
.write-page .featured p { color: #4a5a4f; }

.write-page .cta {
  background: linear-gradient(135deg, #062b18, #07552b);
  color: white;
  padding: 42px 25px;
  text-align: center;
  border-radius: 16px;
  margin: 40px 0 15px;
}

.write-page .cta h2 { color: white; border: 0; margin-top: 0; }
.write-page .cta p { color: #e8f2e9; }

.write-page .cta a {
  display: inline-block;
  background: var(--gold);
  color: #102316 !important;
  padding: 13px 25px;
  border-radius: 8px;
  font-weight: 800;
  text-decoration: none;
  margin: 8px 5px 0;
}

.write-page .cta a:hover { background: #e3c16b; text-decoration: none; }

.write-page .footer-note {
  text-align: center;
  color: #66736a;
  font-size: .85rem;
  margin-top: 25px;
}

@media(max-width:600px) {
  .write-page .hero { padding: 35px 18px; }
  .write-page .card { padding: 22px 15px; }
  .write-page .cta { padding: 30px 18px; }
}
</style>

<div class="write-page">

<div class="hero">

<p class="eyebrow">Cybersecurity • Labs • Learning Notes</p>

<h1>Write-ups</h1>

<p>
Step-by-step notes from my cybersecurity labs, CTF practice and Cyber Shujaa training. I write to learn, to document, and to help others understand the why behind every command.
</p>

</div>

<div class="intro">

All write-ups here are from <strong>authorized training environments</strong> — TryHackMe, Hack The Box Academy, Cyber Shujaa labs and my own lab setups. No real systems were tested without permission.
<br><br>
<strong>How I write:</strong> Objective → Recon → Enumeration → Exploitation → Fix / Mitigation → Lesson Learned.
</div>

<!-- FEATURED -->

<h2 class="section-title">Featured Write-up</h2>

<div class="featured">
<p class="label">Featured | SQL Injection | TryHackMe Lab</p>
<h3>SQL Injection: From Parameter Discovery to Database Extraction</h3>
<p>
How I found a vulnerable parameter, confirmed SQL injection, enumerated the database, and extracted data — then fixed it with prepared statements. A complete beginner-friendly breakdown of one of the most common web vulnerabilities.
</p>
<span class="tag">SQLi</span><span class="tag">Web Security</span><span class="tag">Burp Suite</span><span class="tag">MySQL</span><br><br>
<strong>Difficulty:</strong> <span class="badge badge-medium">Medium</span> &nbsp; <strong>Time:</strong> 15 min read<br><br>
<a href="#all-writeups">Read the Write-up ↓</a>
</div>

<!-- CATEGORIES -->

<h2 class="section-title">Browse by Topic</h2>

<div class="grid">

<div class="card">
<p class="label">01</p>
<h3>Web Application Security</h3>
<p>SQLi, XSS, authentication flaws, parameter discovery and fuzzing.</p>
<span class="tag">SQL Injection</span><span class="tag">Fuzzing</span><span class="tag">Burp Suite</span>
</div>

<div class="card">
<p class="label">02</p>
<h3>Linux & Enumeration</h3>
<p>Linux command-line, file enumeration, privilege checks and system recon.</p>
<span class="tag">Linux</span><span class="tag">Enumeration</span><span class="tag">Bash</span>
</div>

<div class="card">
<p class="label">03</p>
<h3>Networking & Security</h3>
<p>Network scanning, service enumeration and secure configuration.</p>
<span class="tag">Nmap</span><span class="tag">Networking</span><span class="tag">Hardening</span>
</div>

<div class="card">
<p class="label">04</p>
<h3>Cyber Shujaa Journey</h3>
<p>Notes, labs and lessons from my Security Analyst Track training.</p>
<span class="tag">Cyber Shujaa</span><span class="tag">Security Analyst</span><span class="tag">In Progress</span>
</div>

</div>

<!-- ALL WRITE-UPS -->

<h2 class="section-title" id="all-writeups">All Write-ups</h2>

<div class="grid">

<div class="card">
<p class="label">TryHackMe | Web Security</p>
<h3>01. SQL Injection – Finding and Exploiting a Vulnerable Parameter</h3>
<p><strong>What I did:</strong> Discovered a vulnerable URL parameter, tested for SQLi, enumerated tables and extracted data in an authorized lab.</p>
<p><strong>Key lesson:</strong> Never trust user input. Use prepared statements and least-privilege DB users.</p>
<span class="tag">SQLi</span><span class="tag">MySQL</span><span class="tag">Web</span><br><br>
<span class="badge badge-medium">Medium</span> &nbsp; 15 min read
</div>

<div class="card">
<p class="label">TryHackMe | Enumeration</p>
<h3>02. Web Parameter Discovery & Fuzzing</h3>
<p><strong>What I did:</strong> Used wordlists and fuzzing to discover hidden parameters, directories and endpoints.</p>
<p><strong>Key lesson:</strong> What you don't see in the UI can still be exposed. Always map the attack surface.</p>
<span class="tag">Fuzzing</span><span class="tag">Gobuster</span><span class="tag">FFUF</span><br><br>
<span class="badge badge-easy">Easy</span> &nbsp; 10 min read
</div>

<div class="card">
<p class="label">Hack The Box Academy | Linux</p>
<h3>03. Linux Command-Line Enumeration for Beginners</h3>
<p><strong>What I did:</strong> Practised file permissions, users, processes, cron jobs and SUID binaries for privilege escalation checks.</p>
<p><strong>Key lesson:</strong> Enumeration is 80% of the work. Exploitation is the easy part.</p>
<span class="tag">Linux</span><span class="tag">Enumeration</span><span class="tag">Privilege Escalation</span><br><br>
<span class="badge badge-easy">Easy</span> &nbsp; 12 min read
</div>

<div class="card">
<p class="label">Cyber Shujaa | Security Analyst</p>
<h3>04. My Cyber Shujaa Journey – Security Analyst Track <span class="badge badge-progress">In Progress</span></h3>
<p><strong>What I'm learning:</strong> Security analysis, risk management, vulnerability assessment and practical security testing.</p>
<p><strong>Key lesson:</strong> A good analyst documents everything — findings without evidence are just opinions.</p>
<span class="tag">Cyber Shujaa</span><span class="tag">USIU-Africa</span><span class="tag">Security Analyst</span><br><br>
<span class="badge badge-progress">In Progress</span> &nbsp; Ongoing series
</div>

<div class="card">
<p class="label">Web Security | Vulnerability Assessment</p>
<h3>05. How I Do a Basic Web Vulnerability Assessment</h3>
<p><strong>What I did:</strong> A simple checklist — recon, mapping, testing inputs, checking headers, cookies and auth, then reporting.</p>
<p><strong>Key lesson:</strong> A structured process beats random testing every time.</p>
<span class="tag">Vulnerability Assessment</span><span class="tag">Checklist</span><span class="tag">Reporting</span><br><br>
<span class="badge badge-easy">Easy</span> &nbsp; 8 min read
</div>

<div class="card">
<p class="label">Defensive Security | Hardening</p>
<h3>06. How to Fix SQL Injection – A Developer's Guide</h3>
<p><strong>What I did:</strong> Rebuilt a vulnerable PHP + MySQL login using prepared statements, input validation and least-privilege users.</p>
<p><strong>Key lesson:</strong> Offensive skills make you a better defender.</p>
<span class="tag">PHP</span><span class="tag">MySQL</span><span class="tag">Secure Coding</span><br><br>
<span class="badge badge-medium">Medium</span> &nbsp; 12 min read
</div>

</div>

<!-- TOOLS -->

<h2 class="section-title">Tools I Use in Write-ups</h2>

<div class="intro">
<span class="tag">Burp Suite</span> <span class="tag">Nmap</span> <span class="tag">FFUF</span> <span class="tag">Gobuster</span> <span class="tag">SQLmap (Lab Only)</span> <span class="tag">Linux Terminal</span> <span class="tag">Wireshark</span> <span class="tag">TryHackMe</span> <span class="tag">Hack The Box Academy</span>
</div>

<!-- CTA -->

<div class="cta">

<h2>Follow My Lab Journey</h2>

<p>
New write-ups are added as I complete new labs and Cyber Shujaa modules. Follow me on TryHackMe and Hack The Box, or reach out if you want to collaborate on a lab.
</p>

<a href="https://tryhackme.com/p/januariesmuli87" target="_blank" rel="noopener">🛡️ TryHackMe</a>
<a href="https://academy.hackthebox.com/" target="_blank" rel="noopener">📦 Hack The Box</a>
<a href="/contact/">✉ Contact Me</a>

<p style="margin-top:22px;">
<strong>JANUARIES MULI</strong><br>
Diocesan ICT Technician | Web Developer | Systems Developer | Cybersecurity Enthusiast
</p>

</div>

<p class="footer-note">
<strong>JANUARIES MULI</strong><br>
Cybersecurity Write-ups • Labs • Learning Notes
</p>

</div>
