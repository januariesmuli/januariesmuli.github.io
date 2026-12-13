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
  overflow-x: hidden;
}
/* HERO - ANIMATED */
.write-page .hero {
  background: linear-gradient(120deg, #062b18, #07552b, #0a7a3a, #062b18);
  background-size: 300% 300%;
  animation: heroGlow 10s ease infinite;
  color: white;
  padding: 78px 30px 65px;
  border-radius: 24px;
  border-bottom: 6px solid var(--gold);
  text-align: center;
  margin: 20px 0 35px;
  position: relative;
  overflow: hidden;
  box-shadow: 0 20px 50px rgba(2,65,21,.25);
}
@keyframes heroGlow {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}
.write-page .hero:before {
  content: "✦ ✦ ✦";
  position: absolute;
  top: 20px; right: 24px;
  color: rgba(255,255,255,.35);
  font-size: 1rem;
  letter-spacing: 6px;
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
  font-size: clamp(2.6rem, 7vw, 4.6rem);
  line-height: 1.02;
  margin: 16px 0;
  text-shadow: 0 4px 20px rgba(0,0,0,.3);
}
.write-page .hero h1 em {
  color: #e3c16b;
  font-style: normal;
  background: linear-gradient(90deg, #e3c16b, #fff2b8, #e3c16b);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
.write-page .hero p { color: #e8f2e9; max-width: 720px; margin: 0 auto; font-size: 1.08rem; }
.write-page .hero-badges { margin-top: 26px; }
.write-page .hero-badges span {
  display: inline-block;
  background: rgba(255,255,255,.13);
  border: 1px solid rgba(255,255,255,.35);
  backdrop-filter: blur(4px);
  color: white;
  padding: 8px 16px;
  border-radius: 30px;
  font-size: .84rem;
  margin: 4px;
  transition: transform .25s ease, background .25s ease;
}
.write-page .hero-badges span:hover { transform: translateY(-3px) scale(1.03); background: rgba(255,255,255,.22); }
.write-page .hero-scroll {
  margin-top: 30px;
  display: inline-block;
  color: #e3c16b;
  font-weight: 800;
  font-size: .85rem;
  letter-spacing: 2px;
  animation: bounce 2s infinite;
}
@keyframes bounce { 0%,100%{transform:translateY(0)} 50%{transform:translateY(6px)} }

/* STATS STRIP */
.write-page .stats {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  gap: 14px;
  margin: 28px 0;
}
.write-page .stat {
  background: white;
  border: 1px solid #dce8df;
  border-radius: 14px;
  padding: 20px 12px;
  text-align: center;
  box-shadow: 0 5px 15px rgba(0,0,0,.04);
}
.write-page .stat b { display: block; color: var(--green); font-size: 1.9rem; line-height: 1; }
.write-page .stat span { font-size: .8rem; color: #66736a; font-weight: 700; letter-spacing: .5px; text-transform: uppercase; }

.write-page h2 {
  color: var(--green);
  border-bottom: 2px solid var(--gold);
  padding-bottom: 12px;
  margin: 52px 0 22px;
  font-size: 1.8rem;
}
.write-page h3 { color: var(--green); }
.write-page .quote {
  background: linear-gradient(135deg, #fffaf0, #ffffff);
  border-left: 6px solid var(--gold);
  padding: 26px 26px;
  border-radius: 12px;
  font-size: 1.22rem;
  font-style: italic;
  color: #3a4a3e;
  margin: 30px 0;
  box-shadow: 0 8px 20px rgba(0,0,0,.04);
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
  border-radius: 18px;
  padding: 28px 22px;
  box-shadow: 0 5px 18px rgba(0,0,0,.05);
  transition: transform .3s ease, box-shadow .3s ease;
  position: relative;
  overflow: hidden;
}
.write-page .story-card:hover { transform: translateY(-7px); box-shadow: 0 18px 35px rgba(2,65,21,.14); }
.write-page .story-card:nth-child(2) { border-top-color: var(--gold); }
.write-page .story-card:nth-child(3) { border-top-color: #0a7a3a; }
.write-page .story-card h3 { margin: 8px 0; border: 0; }
.write-page .story-card p { font-size: .93rem; color: #66736a; }
.write-page .number {
  font-size: 2.6rem;
  font-weight: 900;
  color: #e8f2e9;
  line-height: 1;
}
.write-page .chapter {
  background: var(--light);
  border-radius: 18px;
  padding: 32px;
  margin: 30px 0;
  border: 1px solid #d9e7dc;
  position: relative;
}
.write-page .chapter:before {
  content: "";
  position: absolute;
  left: 0; top: 24px; bottom: 24px;
  width: 5px;
  background: var(--gold);
  border-radius: 10px;
}
.write-page .chapter-label {
  color: #8a681e;
  font-size: .75rem;
  font-weight: 800;
  letter-spacing: 2px;
  text-transform: uppercase;
}
.write-page .chapter h3 { margin: 8px 0; border: 0; font-size: 1.55rem; }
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
  transition: transform .2s ease;
}
.write-page .pill:hover { transform: scale(1.06); background: #d6ebd8; }
.write-page code {
  background: #e8f2e9;
  color: #024115;
  padding: 3px 8px;
  border-radius: 5px;
  font-size: .85rem;
}
.write-page table { width: 100%; border-collapse: collapse; margin: 20px 0; overflow: hidden; border-radius: 12px; }
.write-page th { background: var(--green); color: white; padding: 13px; text-align: left; }
.write-page td { border: 1px solid #dce8df; padding: 13px; }
.write-page tr:nth-child(even) td { background: #f7faf7; }
.write-page a { color: var(--green); font-weight: 700; }
.write-page .timeline { border-left: 3px solid var(--gold); margin-left: 9px; padding-left: 24px; }
.write-page .timeline-item { position: relative; margin-bottom: 30px; background: white; border: 1px solid #e6efe8; border-radius: 12px; padding: 18px 18px 18px 20px; margin-left: 8px; }
.write-page .timeline-item:before {
  content: "";
  position: absolute; left: -40px; top: 22px;
  width: 15px; height: 15px; border-radius: 50%;
  background: var(--green); border: 3px solid var(--gold);
  box-shadow: 0 0 0 4px #f0f6f1;
}
/* PROGRESS BAR - CREATIVE */
.write-page .progress-wrap { background: white; border: 1px solid #dce8df; border-radius: 14px; padding: 20px; margin: 20px 0; }
.write-page .progress-bar { height: 12px; background: #e8f2e9; border-radius: 30px; overflow: hidden; margin-top: 10px; }
.write-page .progress-fill { height: 100%; width: 72%; background: linear-gradient(90deg, #024115, #0a7a3a, #c69b35); border-radius: 30px; animation: fill 1.8s ease forwards; }
@keyframes fill { from { width: 0; } to { width: 72%; } }
/* NEXT CHAPTER TEASER */
.write-page .next-chapter {
  background: linear-gradient(135deg, #062b18, #0a7a3a);
  color: white;
  border-radius: 18px;
  padding: 32px;
  margin: 36px 0;
  text-align: center;
  border: 1px solid #c69b35;
}
.write-page .next-chapter h3 { color: #e3c16b; border: 0; margin: 0 0 8px; font-size: 1.6rem; }
.write-page .next-chapter p { color: #e8f2e9; }
.write-page .cta {
  background: linear-gradient(135deg, #062b18, #07552b);
  color: white;
  padding: 52px 25px;
  text-align: center;
  border-radius: 20px;
  margin: 48px 0 15px;
  box-shadow: 0 20px 40px rgba(2,65,21,.22);
}
.write-page .cta h2 { color: white; border: 0; }
.write-page .cta p { color: #e8f2e9; }
.write-page .cta a {
  display: inline-block;
  background: var(--gold);
  color: #102316 !important;
  padding: 14px 28px;
  border-radius: 10px;
  font-weight: 800;
  text-decoration: none;
  margin: 8px 5px 0;
  transition: transform .2s ease;
}
.write-page .cta a:hover { transform: translateY(-2px); background: #e3c16b; }
.write-page .footer-note { text-align: center; color: #66736a; font-size: .85rem; margin-top: 25px; }
@media(max-width:600px) {
  .write-page .hero { padding: 48px 18px; }
  .write-page .chapter { padding: 22px 16px; }
  .write-page .cta { padding: 34px 18px; }
  .write-page .timeline-item { margin-left: 0; }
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
<div><span class="hero-scroll">↓ SCROLL MY STORY ↓</span></div>
</div>

<div class="stats">
<div class="stat"><b>2025 —</b><span>ICT Director</span></div>
<div class="stat"><b>03</b><span>Live Platforms Built</span></div>
<div class="stat"><b>01</b><span>ERP System Live</span></div>
<div class="stat"><b>∞</b><span>Learning Mode: ON</span></div>
</div>

<div class="quote">
"Technology should be <b>practical, secure, reliable and accessible.</b> If it doesn't solve a real problem for real people, it's just code."
<br>— My working philosophy
</div>

<!-- CHAPTER 1 -->

## Chapter 01 — The Director Who Still Codes

<div class="chapter">
<p class="chapter-label">Catholic Diocese of Maralal • 2025 — Present • Chapter 01</p>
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
<p class="chapter-label">Case Study • Software & Systems Development • Chapter 02</p>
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
<p class="chapter-label">ICT Infrastructure & Digital Transformation • Chapter 03</p>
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
<p class="chapter-label">Cyber Shujaa • USIU-Africa • Security Analyst Track • Chapter 04</p>
<h3>Learn Attack To Build Defence</h3>
<p>
Cybersecurity isn't theory for me. I learn by doing — in authorised labs only. I break it, understand it, then fix it.
</p>
<p>
<strong>My rule:</strong> If I can exploit it in the lab, I can defend it in real life.
</p>
</div>

<div class="progress-wrap">
<strong>🛡️ Cyber Shujaa Journey — In Progress</strong><br>
<span style="font-size:.85rem; color:#66736a;">Security Analyst Track • USIU-Africa • Aug – Dec 2026</span>
<div class="progress-bar"><div class="progress-fill"></div></div>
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
<p class="chapter-label">Web Development & Digital Communication • Chapter 05</p>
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

<div class="next-chapter">
<h3>⏭️ Next Chapter: Coming Soon</h3>
<p>New labs. New builds. New lessons from Cyber Shujaa. This story is still being written — check back, or follow my labs on TryHackMe & Hack The Box.</p>
</div>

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

</div>
