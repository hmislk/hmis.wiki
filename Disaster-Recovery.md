## # <html>
<body>
<!--StartFragment--><pre class="overflow-visible! px-0!" data-start="0" data-end="3061"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="relative h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class=""><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼl ͼz"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0 PDq2pG_selectionAnchorContainer"><code><span># Disaster Recovery (DR)

**Document Type:** Technical Wiki  
**Audience:** All Employees, Engineering Teams, IT Teams, and Business Stakeholders  
**Purpose:** Provide a clear and practical understanding of Disaster Recovery and how an organization prepares to recover critical systems, applications, and data after a disruption.

---

## 1. What Is Disaster Recovery?

**Disaster Recovery (DR)** is the process an organization uses to prepare for, respond to, and recover from events that disrupt IT systems, applications, infrastructure, or data.

Think of DR like having a **spare tire for a car**. You hope you never need it, but if something goes wrong, having a prepared replacement helps you get back on the road quickly.

&gt; **Key Idea:** Disaster Recovery is not just about keeping backups. It is about having a **planned, documented, and tested way to restore critical business services after a disruption.**

---

## 2. Why Do We Need Disaster Recovery?

Organizations depend on technology for everyday business operations. If a critical system becomes unavailable, the impact can affect employees, customers, revenue, and business operations.

A **disaster** does not necessarily mean a large natural catastrophe. Any event that significantly disrupts an organization's critical IT services can require disaster recovery.

### Common Disaster Scenarios

- **Power Outages** — Extended loss of electrical power can make systems unavailable.
- **Hardware Failures** — Servers, storage devices, or network equipment can fail.
- **Cyberattacks** — Ransomware, malware, or other attacks can make systems or data unavailable.
- **Human Error** — Accidental deletion or incorrect configuration can cause service or data loss.
- **Software Failures** — Application failures or faulty deployments can interrupt business services.
- **Data Corruption** — Data can become damaged or unusable.
- **Natural Disasters** — Floods, fires, earthquakes, storms, and similar events can affect facilities and infrastructure.
- **Third-Party Failures** — A critical cloud provider, vendor, or external service may become unavailable.

---

## 3. The Two Most Important DR Metrics

When creating a Disaster Recovery plan, two questions are especially important:

1. **How long can we afford to be without the service?**
2. **How much data can we afford to lose?**

These questions are answered using **RTO** and **RPO**.

---

## 3.1 Recovery Time Objective (RTO)

**RTO = How long can we afford to be down?**

The **Recovery Time Objective (RTO)** is the target amount of time within which a system or service should be restored after a disruption.

### Example

Imagine an application has an **RTO of 2 hours**.

If the application stops working at **10:00 AM**, the target is to restore it by approximately **12:00 PM**.

```text
10:00 AM                                      12:00 PM
   │                                               │
   ▼                                               ▼
Incident occurs ─────────── 2 hours ────────► Recovery target</span></code><span aria-hidden="true" class="PDq2pG_selectionAnchor"></span></pre></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></div></div></pre>
<h3 data-section-id="1oyzzv" dir="auto" data-start="3063" data-end="3081">Simple Analogy</h3>
<p dir="auto" data-start="3083" data-end="3121">Think of RTO like a restaurant saying:</p>
<blockquote data-start="3123" data-end="3210">
<p dir="auto" data-start="3125" data-end="3210">"If our kitchen stops working, we need to be serving customers again within 2 hours."</p>
</blockquote>
<p dir="auto" data-start="3212" data-end="3256">The <strong data-start="3216" data-end="3227">2 hours</strong> is the recovery time target.</p>
<blockquote data-start="3258" data-end="3405">
<p dir="auto" data-start="3260" data-end="3405"><strong data-start="3260" data-end="3274">Important:</strong> RTO is a target. Actual recovery time can vary depending on the incident, recovery method, available resources, and other factors.</p>
</blockquote>
<hr data-start="3407" data-end="3410">
<h2 data-section-id="17rom12" dir="auto" data-start="3412" data-end="3449">3.2 Recovery Point Objective (RPO)</h2>
<p dir="auto" data-start="3451" data-end="3497"><strong data-start="3451" data-end="3497">RPO = How much data can we afford to lose?</strong></p>
<p dir="auto" data-start="3499" data-end="3607">The <strong data-start="3503" data-end="3537">Recovery Point Objective (RPO)</strong> defines the maximum acceptable amount of data loss, measured in time.</p>
<h3 data-section-id="16zgw4u" dir="auto" data-start="3609" data-end="3620">Example</h3>
<p dir="auto" data-start="3622" data-end="3668">Imagine a system has an <strong data-start="3646" data-end="3667">RPO of 30 minutes</strong>.</p>
<p dir="auto" data-start="3670" data-end="3793">If the system fails at <strong data-start="3693" data-end="3705">10:00 AM</strong>, the organization should have a recovery point from approximately <strong data-start="3772" data-end="3792">9:30 AM or later</strong>.</p>
<pre class="overflow-visible! px-0!" data-start="3795" data-end="4136"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼl ͼz"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>9:30 AM                                      10:00 AM
   │                                             │
   ▼                                             ▼
Last acceptable recovery point ─────────────► System failure
             │
             │
             └── Up to 30 minutes of data
                 may potentially be lost</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<h3 data-section-id="1oyzzv" dir="auto" data-start="4138" data-end="4156">Simple Analogy</h3>
<p dir="auto" data-start="4158" data-end="4234">Imagine you are writing a document and your computer suddenly stops working.</p>
<ul data-start="4236" data-end="4384">
<li data-section-id="1f5gcfz" data-start="4236" data-end="4320">
If you save your work every <strong data-start="4266" data-end="4280">30 minutes</strong>, you may lose up to 30 minutes of work.
</li>
<li data-section-id="1xj1nbe" data-start="4321" data-end="4384">
If you save every <strong data-start="4341" data-end="4354">5 minutes</strong>, you may lose much less work.
</li>
</ul>
<p dir="auto" data-start="4386" data-end="4443">This saving frequency relates to the idea behind <strong data-start="4435" data-end="4442">RPO</strong>.</p>
<blockquote data-start="4445" data-end="4551">
<p dir="auto" data-start="4447" data-end="4551"><strong data-start="4447" data-end="4460">Key Idea:</strong> A smaller RPO means the organization needs to recover from a more recent copy of the data.</p>
</blockquote>
<hr data-start="4553" data-end="4556">
<h2 data-section-id="tcxqmi" dir="auto" data-start="4558" data-end="4575">3.3 RTO vs RPO</h2>
<div dir="auto" class="group TyagGW_tableContainer TyagGW_tableContainerWithTableOfContents"><div tabindex="-1" class="TyagGW_tableWrapper flex flex-col-reverse w-fit">
Metric | Simple Question | Focus
-- | -- | --
RTO | How long can we afford to be down? | Downtime
RPO | How much data can we afford to lose? | Data loss

</div></div>
<hr data-start="14649" data-end="14652">
<h2 data-section-id="1rlbbw3" dir="auto" data-start="14654" data-end="14675">10. Final Takeaway</h2>
<p dir="auto" data-start="14677" data-end="14751"><strong data-start="14677" data-end="14751">Disaster Recovery is about being prepared before a disruption happens.</strong></p>
<p dir="auto" data-start="14753" data-end="14796">An effective DR capability brings together:</p>
<ol data-start="14798" data-end="15037">
<li data-section-id="xxskvf" data-start="14798" data-end="14834">
<strong data-start="14801" data-end="14834">Critical Asset Identification</strong>
</li>
<li data-section-id="1xd6uja" data-start="14835" data-end="14863">
<strong data-start="14838" data-end="14863">Recovery Requirements</strong>
</li>
<li data-section-id="1aqrxiv" data-start="14864" data-end="14882">
<strong data-start="14867" data-end="14882">RTO and RPO</strong>
</li>
<li data-section-id="pgq7q2" data-start="14883" data-end="14917">
<strong data-start="14886" data-end="14917">Data Protection and Backups</strong>
</li>
<li data-section-id="w325lm" data-start="14918" data-end="14948">
<strong data-start="14921" data-end="14948">Recovery Infrastructure</strong>
</li>
<li data-section-id="1puzf1p" data-start="14949" data-end="14977">
<strong data-start="14952" data-end="14977">Documented Procedures</strong>
</li>
<li data-section-id="1vol99m" data-start="14978" data-end="15007">
<strong data-start="14981" data-end="15007">Testing and Validation</strong>
</li>
<li data-section-id="17okkra" data-start="15008" data-end="15037">
<strong data-start="15011" data-end="15037">Continuous Improvement</strong>
</li>
</ol>
<p dir="auto" data-start="15039" data-end="15084">The goal is not simply to recover technology.</p>
<blockquote data-start="15086" data-end="15234">
<p dir="auto" data-start="15088" data-end="15234"><strong data-start="15088" data-end="15234">The goal of Disaster Recovery is to help the organization restore critical services and continue business operations after a major disruption.</strong></p>
</blockquote>
<hr data-start="15236" data-end="15239">
<h2 data-section-id="13hjq2b" dir="auto" data-start="15241" data-end="15255">At a Glance</h2>
<pre class="overflow-visible! px-0!" data-start="15257" data-end="15987"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼl ͼz"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>                 DISASTER RECOVERY
                         │
        ┌────────────────┼────────────────┐
        │                │                │
        ▼                ▼                ▼
     PREPARE          PROTECT          RECOVER
        │                │                │
        ▼                ▼                ▼
   Identify         Backups          Restore
   Critical         Data             Systems
   Systems          Protection       Services
        │                │                │
        └────────────────┼────────────────┘
                         │
                         ▼
                       TEST
                         │
                         ▼
                      IMPROVE</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<blockquote data-start="15989" data-end="16070">
<p dir="auto" data-start="15991" data-end="16070"><strong data-start="15991" data-end="16004">Remember:</strong> The best time to prepare for a disaster is <strong data-start="16048" data-end="16069">before it happens</strong>.</p></blockquote><!--EndFragment-->
</body>
</html>## 