---
layout: single
title: "Professional Write-ups"
permalink: /writeups/
author_profile: false
classes: wide
toc: true
toc_label: "My Story"
toc_icon: "book-open"
---

<style>
.write-page {
  --green: #024115;
  --dark: #062b18;
  --gold: #c69b35;
  --light: #f0f6f1;
  color: #26352b;
  line-height: 1.8;
}
.write-page .hero {
  background: linear-gradient(135deg, #062b18 0%, #07552b 55%, #0a7a3a 100%);
  color: white;
  padding: 70px 30px 60px;
  border-radius: 22px;
  border-bottom: 6px solid var(--gold);
  text-align: center;
  margin: 20px 0 35px;
  position: relative;
  overflow: hidden;
}
.write-page .hero:before {
  content: "01 // 10 // 11";
  position: absolute;
  top: 18px; right: 22px;
  color: rgba(255,255,255,.25);
  font-weight: 800;
  letter-spacing: 2px;
  font-size: .8rem;
}
.write-page .hero .eyebrow {
  color: #e3c16b;
  text-transform: uppercase;
  letter-spacing: 4px;
  font-size: .8rem;
  font-weight: 800;
}
.write-page .hero h1 {
  color: white;
  font-size: clamp(2.4rem, 6vw, 4rem);
  line-height: 1.05;
  margin: 14px 0;
}
.write-page .hero h1 em { color: #e3c16b; font-style: normal; }
.write-page .hero p { color: #e8f2e9; max-width: 700px; margin: 0 auto; font-size: 1.05rem; }
.write-page .hero-badges { margin-top: 22px; }
.write-page .hero-badges span {
  display: inline-block;
  background: rgba(255,255,255,.12);
  border: 1px solid rgba(255,255,255,.3);
  color: white;
  padding: 6px 14px;
  border-radius: 30px;
  font-size: .82rem;
  margin: 4px;
}
.write-page h2 {
  color: var(--green);
  border-bottom: 2px solid var(--gold);
  padding-bottom: 12px;
  margin: 48px 0 22px;
  font-size: 1.7rem;
}
.write-page h3 { color: var(--green); }
.write-page .quote {
  background: #fffaf0;
  border-left: 5px solid var(--gold);
  padding: 22px 24px;
  border-radius: 10px;
  font-size: 1.15rem;
  font-style: italic;
  color: #3a4a3e;
  margin: 28px 0;
}
.write-page .quote b { color: var(--green); font-style: normal; }
.write-page .story-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 20px;
  margin: 25px 0;
}
.write-page .story-card {
  background: white;
  border: 1px solid #dce8df;
  border-top: 4px solid var(--green);
  border-radius: 16px;
  padding: 26px 22px;
  box-shadow: 0 5px 18px rgba(0,0,0,.05);
}
.write-page .story-card:nth-child(2) { border-top-color: var(--gold); }
.write-page .story-card:nth-child(3) { border-top-color: #0a7a3a; }
.write-page .story-card h3 { margin: 8px 0; border: 0; }
.write-page .story-card p { font-size: .92rem; color: #66736a; }
.write-page .number {
  font-size: 2.4rem;
  font-weight: 900;
  color: #e8f2e9;
  line-height: 1;
}
.write-page .chapter {
  background: var(--light);
  border-radius: 16px;
  padding: 30px;
  margin: 28px 0;
  border: 1px solid #d9e7dc;
}
.write-page .chapter-label {
  color: #8a681e;
  font-size: .75rem;
  font-weight: 800;
  letter-spacing: 2px;
  text-transform: uppercase;
}
.write-page .chapter h3 { margin: 8px 0; border: 0; font-size: 1.5rem; }
.write-page .pill {
  display: inline-block;
  background: #e8f2e9;
  color: #024115;
  border: 1px solid #c9dfcc;
  padding: 5px 12px;
  border-radius: 30px;
  font-size: .8rem;
  font-weight: 700;
  margin: 3px 3px 0 0;
}
.write-page code {
  background: #e8f2e9;
  color: #024115;
  padding: 3px 8px;
  border-radius: 5px;
  font-size: .85rem;
}
.write-page table { width: 100%; border-collapse: collapse; margin: 20px 0; }
.write-page th { background: var(--green); color: white; padding: 12px; text-align: left; }
.write-page td { border: 1px solid #dce8df; padding: 12px; }
.write-page a { color: var(--green); font-weight: 700; }
.write-page .timeline { border-left: 3px solid var(--gold); margin-left: 9px; padding-left: 24px; }
.write-page .timeline-item { position: relative; margin-bottom: 28px; }
.write-page .timeline-item:before {
  content: "";
  position: absolute; left: -32px; top: 8px;
  width: 13px; height: 13px; border-radius: 50%;
  background: var(--green); border: 2px solid var(--gold);
}
.write-page .cta {
  background: linear-gradient(135deg, #062b18, #07552b);
  color: white;
  padding: 48px 25px;
  text-align: center;
  border-radius: 18px;
  margin: 48px 0 15px;
}
.write-page .cta h2 { color: white; border: 0; }
.write-page .cta p { color: #e8f2e9; }
.write-page .cta a {
  display: inline-block;
  background: var(--gold);
  color: #102316 !important;
  padding: 14px 28px;
  border-radius: 9px;
  font-weight: 800;
  text-decoration: none;
  margin: 8px 5px 0;
}
.write-page .footer-note { text-align: center; color: #66736a; font-size: .85rem; margin-top: 25px; }
@media(max-width:600px) {
  .write-page .hero { padding: 42px 18px; }
  .write-page .chapter { padding: 20px 16px; }
  .write-page .cta { padding: 32px 18px; }
}
</style>

<div class="write-page">

<div class="hero">
<p class="eyebrow">The Story Behind The Systems • Maralal → The World</p>
<h1>Built. Broken.<br><em>Secured.</em> Repeated.</h1>
<p>
I'm Januaries Muli. I don't just manage ICT — I build the systems, break them in the lab to understand them, then rebuild them stronger. This is my professional story in chapters.
</p>
<div class="hero-badges">
<span>🌐 Web Developer</span>
<span>⚙️ Systems Developer</span>
<span>🛡️ Cyber Shujaa — Security Analyst</span>
<span>🏛️ ICT Director, Catholic Diocese of Maralal</span>
</div>
</div>

<div class="quote">
"Technology should be <b>practical, secure, reliable and accessible.</b> If it doesn't solve a real problem for real people, it's just code."
<br>— My working philosophy
</div>

<!-- CHAPTER 1 -->

## Chapter 01 — The Director Who Still Codes

<div class="chapter">
<p class="chapter-label">Catholic Diocese of Maralal • 2025 — Present</p>
<h3>ICT Director, But Hands-On</h3>
<p>
Most directors stop touching keyboards. I didn't. As <strong>ICT Director</strong>, I plan, coordinate and manage ICT infrastructure, digital platforms and technology services — and I still build, fix, and secure them myself.
</p>
<p>
From parish offices to hospitals, from CCTV to servers, my job is to make technology disappear into the background — so people can just do their work.
</p>

**What I actually do every week:**
- Manage ICT infrastructure, systems & digital services
- Run technical support & systems administration
- Manage diocesan websites & online platforms
- Support parish & institutional ICT infrastructure
- Coordinate networking, internet & server maintenance
- Support CCTV, biometric & access-control systems
- Lead ICT planning, budgeting & procurement
- Teach cybersecurity awareness — in plain language

<br>
<span class="pill">Leadership</span><span class="pill">Infrastructure</span><span class="pill">Service Delivery</span><span class="pill">Accountability</span>
</div>

<!-- CHAPTER 2 -->

## Chapter 02 — The System That Changed Everything

<div class="chapter">
<p class="chapter-label">Case Study • Software & Systems Development</p>
<h3>CDM ERP — Contributions Management System</h3>
<p>
<strong>The problem:</strong> Contribution records were scattered, hard to track, hard to audit.
</p>
<p>
<strong>The build:</strong> A web-based ERP that digitises the whole flow — recording, monitoring, reporting. Built with <code>PHP</code> <code>MySQL</code> <code>HTML</code> <code>CSS</code> <code>JavaScript</code>.
</p>
</div>

<div class="story-grid">
<div class="story-card"><div class="number">01</div><h3>Digitise</h3><p>Move contribution management from paper to a central, searchable system.</p></div>
<div class="story-card"><div class="number">02</div><h3>Secure</h3><p>Authentication, access control, audit logs, login protection. No shortcuts.</p></div>
<div class="story-card"><div class="number">03</div><h3>Empower</h3><p>Parish-level management, dashboards, analytics, Excel export — data people can use.</p></div>
</div>

**My role:** System analysis → PHP development → MySQL design → UI → Security → Testing → Maintenance.

**Live:** [Visit CDM ERP →](https://cdmerp.kesug.com/)

---

## Chapter 03 — The Invisible Infrastructure

<div class="chapter">
<p class="chapter-label">ICT Infrastructure & Digital Transformation</p>
<h3>Good Infrastructure Is Invisible. Bad Infrastructure Is All You Notice.</h3>
<p>
My work here is the unglamorous work that keeps everything running: networks, connectivity, servers, labs, hospitals, cameras, biometrics.
</p>
</div>

<div class="timeline">
<div class="timeline-item"><h3>📹 CCTV & Surveillance</h3>Installation coordination, configuration, maintenance — eyes that protect institutions.</div>
<div class="timeline-item"><h3>👆 Biometric Systems</h3>Access-control & attendance — security + accountability in one touch.</div>
<div class="timeline-item"><h3>🌐 Networking & Connectivity</h3>Connecting offices & institutions, troubleshooting, keeping people online.</div>
<div class="timeline-item"><h3>💻 Computer Labs</h3>Building lab infrastructure where students actually learn.</div>
<div class="timeline-item"><h3>🏥 Wamba Hospital</h3>Supporting ICT systems implementation & technical services for healthcare.</div>
</div>

---

## Chapter 04 — The Lab Where I Break Things (On Purpose)

<div class="chapter">
<p class="chapter-label">Cyber Shujaa • USIU-Africa • Security Analyst Track</p>
<h3>Learn Attack To Build Defence</h3>
<p>
Cybersecurity isn't theory for me. I learn by doing — in authorised labs only. I break it, understand it, then fix it.
</p>
<p>
<strong>My rule:</strong> If I can exploit it in the lab, I can defend it in real life.
</p>
</div>

<div class="story-grid">
<div class="story-card"><h3>🕸️ Web App Security</h3><p>SQL injection, insecure behaviour, auth weaknesses, secure coding & remediation.</p><span class="pill">SQLi</span><span class="pill">Burp Suite</span></div>
<div class="story-card"><h3>📡 Network Security</h3><p>Scanning, service enumeration, exposed services, monitoring principles.</p><span class="pill">Nmap</span><span class="pill">Recon</span></div>
<div class="story-card"><h3>🐧 Linux & System Security</h3><p>CLI, permissions, enumeration, hardening. The OS is the battlefield.</p><span class="pill">Linux</span><span class="pill">Hardening</span></div>
<div class="story-card"><h3>🔍 Digital Forensics</h3><p>Artefacts, logs, evidence collection, incident investigation.</p><span class="pill">Logs</span><span class="pill">Forensics</span></div>
</div>

**My training grounds:**
- [TryHackMe →](https://tryhackme.com/p/januariesmuli87?utm_campaign=social_share&utm_medium=social&utm_content=profile&cardVersion=5e68833cbcd4&utm_source=copy&share_date=2026-12-13&sharerId=6a7c15b1864480167c025e7d)
- [Hack The Box Academy →](https://academy.hackthebox.com/app/library/modules?tab=all)
- [PortSwigger Web Security Academy →](https://portswigger.net/web-security)

*Note: All practical exercises are from authorised training environments.*

---

## Chapter 05 — The Websites People Actually Use

<div class="chapter">
<p class="chapter-label">Web Development & Digital Communication</p>
<h3>Websites Are Not Brochures. They Are Services.</h3>
<p>
I build platforms that communicate, broadcast, and serve — not just sit online.
</p>
</div>

<div class="story-grid">
<div class="story-card">
<h3>⛪ Catholic Diocese of Maralal</h3>
<p>News, announcements, pastoral activities, institutional information — kept fresh and secure.</p>
<a href="https://maralalcatholicdiocese.org/" target="_blank" rel="noopener">maralalcatholicdiocese.org →</a>
</div>
<div class="story-card">
<h3>📻 Radio Mchungaji</h3>
<p>Online radio streaming + digital media presence. Faith, on air and online.</p>
<a href="https://radiomchungaji.co.ke/" target="_blank" rel="noopener">radiomchungaji.co.ke →</a>
</div>
</div>

**Stack:** `HTML` `CSS` `JavaScript` `PHP` `WordPress` `MySQL` `Bootstrap` `Jekyll`

---

## Chapter 06 — My Toolkit

| Area | What I Use |
|---|---|
| Programming | PHP, JavaScript, HTML, CSS |
| Databases | MySQL |
| Web Development | WordPress, Jekyll, Bootstrap |
| Networking | Network configuration and troubleshooting |
| Cybersecurity | Security analysis, vulnerability assessment |
| Operating Systems | Windows and Linux |
| Infrastructure | CCTV, biometrics, servers and networking |
| Administration | System maintenance, backups and user management |

---

## Chapter 07 — Why I Do This

<div class="quote">
"I value continuous learning, professional integrity, teamwork and responsible management of digital resources. My goal is meaningful digital transformation — through innovative systems, effective ICT management and stronger cybersecurity."
</div>

<p>
If you are building something that needs to be <strong>secure, reliable and useful</strong> — let's talk.
</p>

<div class="cta">
<h2>Want To Build Something That Lasts?</h2>
<p>ICT projects • Systems development • Cybersecurity learning • Collaboration</p>
<a href="/contact/">✉ Let's Talk</a>
<a href="/certifications/">🏆 See My Certifications</a>
<a href="https://github.com/januariesmuli" target="_blank" rel="noopener">💻 GitHub</a>
<p style="margin-top:22px;">
<strong>JANUARIES MULI</strong><br>
ICT Director | Web Developer | Systems Developer | Cyber Shujaa Security Analyst
</p>
</div>

<p class="footer-note">
<strong>JANUARIES MULI</strong><br>
Built. Broken. Secured. Repeated. • Professional Write-ups
</p>

</div> only remove minutes and easy don't change or remove anything else
