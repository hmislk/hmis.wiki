<html>
<body>
<!--StartFragment--><pre class="overflow-visible! px-0!" data-start="166" data-end="3294"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="relative h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class=""><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼl ͼz"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0 PDq2pG_selectionAnchorContainer"><code><span># Disaster Recovery (DR)

**Document Type:** Technical Wiki  
**Audience:** All Employees, Engineering Teams, IT Teams, and Business Stakeholders  
**Purpose:** Provide a clear understanding of Disaster Recovery and the organization's approach to recovering critical IT services and data following a disruption.

---

## 1. Overview

**Disaster Recovery (DR)** is the process of preparing for, responding to, and recovering from events that disrupt an organization's IT systems, applications, infrastructure, or data.

The primary objective of DR is to **restore critical business services within an acceptable timeframe while minimizing data loss and business impact**.

A Disaster Recovery capability typically includes:

- Recovery strategies
- Data backups
- Recovery environments
- Documented procedures
- Defined responsibilities
- Recovery objectives
- Regular testing and validation

&gt; **Key Principle:** Disaster Recovery is not simply about having backups. It is about having a tested and repeatable process for restoring business operations after a disruption.

---

# 2. Why Disaster Recovery Matters

Modern organizations depend heavily on technology. A failure affecting a critical system can directly impact business operations, customers, employees, and revenue.

A disaster can result from many different causes.

### Common Disaster Scenarios

| Category | Examples |
|---|---|
| **Infrastructure Failure** | Server, storage, network, or hardware failure |
| **Power Failure** | Extended power outage or electrical failure |
| **Cybersecurity Incident** | Ransomware, malware, unauthorized access, or destructive attacks |
| **Human Error** | Accidental deletion, incorrect configuration, or operational mistakes |
| **Software Failure** | Application failure, faulty deployment, or system corruption |
| **Data Loss/Corruption** | Accidental deletion or corrupted databases/files |
| **Natural Disaster** | Flood, fire, earthquake, storm, or other physical events |
| **Third-Party Failure** | Failure of a critical cloud provider, vendor, or external service |

The impact of an incident depends on the affected system and the organization's dependency on that system.

---

# 3. Disaster Recovery Objectives

A DR strategy should answer two fundamental questions:

1. **How quickly must the service be restored?**
2. **How much data can the organization afford to lose?**

These requirements are represented by two key metrics:

- **RTO - Recovery Time Objective**
- **RPO - Recovery Point Objective**

---

## 3.1 Recovery Time Objective (RTO)

**RTO answers: "How long can we afford to be down?"**

RTO is the target amount of time within which a system or service should be restored following a disruption.

### Example

Suppose an application has an **RTO of 2 hours**.

If the application becomes unavailable at **10:00 AM**, the recovery target is:

```text
10:00 AM
   │
   │  Incident occurs
   │
   ├────────────── 2 hours ──────────────┤
                                          
                                      12:00 PM
                                      Recovery target</span></code><span aria-hidden="true" class="PDq2pG_selectionAnchor"></span></pre></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></div></div></pre>
<p dir="auto" data-start="3296" data-end="3377" class="">The organization should aim to restore the service by approximately <strong data-start="3364" data-end="3376">12:00 PM</strong>.</p>
<h3 data-section-id="fh0v9c" dir="auto" data-start="3379" data-end="3392">Important</h3>
<p dir="auto" data-start="3394" data-end="3561">RTO is a <strong data-start="3403" data-end="3413">target</strong>, not necessarily a guarantee. The actual recovery time depends on the recovery strategy, incident severity, available resources, and other factors.</p>
<hr data-start="3563" data-end="3566">
<h1 data-section-id="1mfn028" dir="auto" data-start="3568" data-end="3603">4. Recovery Point Objective (RPO)</h1>
<p dir="auto" data-start="3605" data-end="3660"><strong data-start="3605" data-end="3660">RPO answers: "How much data can we afford to lose?"</strong></p>
<p dir="auto" data-start="3662" data-end="3734">RPO defines the maximum acceptable amount of data loss measured in time.</p>
<p dir="auto" data-start="3736" data-end="3792">It determines how recent the recovered data needs to be.</p>
<h3 data-section-id="16zgw4u" dir="auto" data-start="3794" data-end="3805">Example</h3>
<p dir="auto" data-start="3807" data-end="3852">Assume a system has an <strong data-start="3830" data-end="3851">RPO of 30 minutes</strong>.</p>
<p dir="auto" data-start="3854" data-end="4048">If a failure occurs at <strong data-start="3877" data-end="3889">10:00 AM</strong>, the organization should have a recovery point that allows it to recover data to approximately <strong data-start="3985" data-end="4005">9:30 AM or later</strong>, depending on the recovery implementation.</p>
<pre class="overflow-visible! px-0!" data-start="4050" data-end="4397"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼl ͼz"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>PAST                                             INCIDENT
 │                                                   │
 │                                                   │
 ├─────────────── 30 minutes ────────────────────────┤
                 ↑                                   ↑
            Recovery Point                       10:00 AM</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p dir="auto" data-start="4399" data-end="4477">The smaller the RPO, the less recent data the organization is willing to lose.</p>
<hr data-start="4479" data-end="4482">
<h1 data-section-id="mnjha4" dir="auto" data-start="4484" data-end="4499">5. RTO vs RPO</h1>
<div dir="auto" class="group TyagGW_tableContainer TyagGW_tableContainerWithTableOfContents"><div tabindex="-1" class="TyagGW_tableWrapper flex flex-col-reverse w-fit">
Metric | Definition | Primary Concern
-- | -- | --
RTO | Maximum acceptable time to restore a service | Availability / Downtime
RPO | Maximum acceptable amount of data loss measured in time | Data Loss

</div></div>
<hr data-start="13579" data-end="13582">
<h1 data-section-id="1iokse0" dir="auto" data-start="13584" data-end="13604">18. Final Takeaway</h1>
<p dir="auto" data-start="13606" data-end="13680"><strong data-start="13606" data-end="13680">Disaster Recovery is about being prepared before a disruption happens.</strong></p>
<p dir="auto" data-start="13682" data-end="13718">An effective DR capability combines:</p>
<p dir="auto" data-start="13720" data-end="13965"><strong data-start="13720" data-end="13753">Critical Asset Identification</strong><br data-start="13753" data-end="13756">
↓<br data-start="13757" data-end="13760">
<strong data-start="13760" data-end="13795">Recovery Requirements (RTO/RPO)</strong><br data-start="13795" data-end="13798">
↓<br data-start="13799" data-end="13802">
<strong data-start="13802" data-end="13833">Data Protection and Backups</strong><br data-start="13833" data-end="13836">
↓<br data-start="13837" data-end="13840">
<strong data-start="13840" data-end="13867">Recovery Infrastructure</strong><br data-start="13867" data-end="13870">
↓<br data-start="13871" data-end="13874">
<strong data-start="13874" data-end="13899">Documented Procedures</strong><br data-start="13899" data-end="13902">
↓<br data-start="13903" data-end="13906">
<strong data-start="13906" data-end="13932">Testing and Validation</strong><br data-start="13932" data-end="13935">
↓<br data-start="13936" data-end="13939">
<strong data-start="13939" data-end="13965">Continuous Improvement</strong></p>
<p dir="auto" data-start="13967" data-end="14012">The goal is not simply to recover technology.</p>
<blockquote data-start="14014" data-end="14162">
<p dir="auto" data-start="14016" data-end="14162"><strong data-start="14016" data-end="14162">The goal of Disaster Recovery is to help the organization restore critical services and continue business operations after a major disruption.</strong></p>
</blockquote>
<pre class="overflow-visible! px-0!" data-start="14163" data-end="14228" data-is-last-node=""><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼl ͼz"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>
Available next action: :contentReference[oaicite:0]{index=0}</span></code></pre></div></div></div></div></div></div></div></div></div></div></div></div></div></pre><!--EndFragment-->
</body>
</html>