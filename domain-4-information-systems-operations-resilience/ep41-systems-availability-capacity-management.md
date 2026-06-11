---
layout: default
title: "Systems Availability & Capacity Management | ISACA CISA Ep. 41"
description: "Learn systems availability and capacity management for the CISA exam: OS layers, software licensing, source code protection, and capacity planning. ISACA CISA exam prep, Episode 41."
keywords: "systems availability, capacity management, operating system, software licensing, source code protection, version control, virtual storage, utility programs, capacity planning, CISA exam prep, software layers, information systems operations"
author: "RooCloud"
image: "https://img.youtube.com/vi/RI-2Gs9AWDA/maxresdefault.jpg"
permalink: /domain-4-information-systems-operations-resilience/ep41-systems-availability-capacity-management.html
---

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "VideoObject",
  "name": "Systems Availability & Capacity Management",
  "description": "Learn systems availability and capacity management for the CISA exam: OS layers, software licensing, source code protection, and capacity planning. ISACA CISA exam prep, Episode 41.",
  "thumbnailUrl": "https://img.youtube.com/vi/RI-2Gs9AWDA/maxresdefault.jpg",
  "uploadDate": "2026-06-11",
  "contentUrl": "https://www.youtube.com/watch?v=RI-2Gs9AWDA",
  "embedUrl": "https://www.youtube.com/embed/RI-2Gs9AWDA",
  "publisher": {
    "@type": "Organization",
    "name": "RooCloud",
    "logo": {
      "@type": "ImageObject",
      "url": "https://roocloud.com/assets/logo.png"
    }
  }
}
</script>
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "How is a computer's software layered and what does the operating system do?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Software is organised as a hierarchy with hardware and firmware at the base, the privileged kernel above it, and system software utilities above that. The operating system sits at the heart of this structure and acts as the interface between the user, the processor, and applications, managing how everything shares the processor, memory, storage, and devices. Reviewing the operating system's configuration parameters is the best way for an auditor to understand how controls actually work in practice."
      }
    },
    {
      "@type": "Question",
      "name": "Why must utility programs be tightly restricted in an operating environment?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Utility programs perform routine maintenance tasks such as testing data quality and analysing application behaviour, but many powerful utilities can bypass security controls and leave no audit trail. Because of this risk, access to the most powerful utilities must be tightly restricted to authorised personnel only. An auditor should confirm that these programs are not freely available to general operators or developers."
      }
    },
    {
      "@type": "Question",
      "name": "How should source code be protected according to CISA exam concepts?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Source code is the human-readable text behind a program and may contain intellectual property, so access must be restricted to authorised individuals. A version control system should manage a central repository where developers check code out and back in, creating a revision history that supports parallel work, rollback, and branching. An auditor should confirm who can read the code, who can push it to production, that it is backed up including offsite copies, and whether an escrow agreement protects access when a vendor will not share the source."
      }
    },
    {
      "@type": "Question",
      "name": "What is capacity management and how is it planned?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Capacity management is the discipline of planning and monitoring computing and network resources so that they are used efficiently and can scale with the business. The plan is built with input from users and management, reviewed at least annually, and based on real experience together with projected growth across processor use, storage, bandwidth, and user numbers. The real aim is to match capacity to what the business needs without overspending, buying expensive resources just before they are actually required."
      }
    }
  ]
}
</script>

**[🏠 Back to Exam Syllabus](../README.md)** | **[📺 RooCloud on YouTube](https://youtube.com/@roocloud)** | **[🌐 RooCloud Practice Exams](https://roocloud.com)**

---

# Systems Availability & Capacity Management

This episode of the **ISACA Certified Information Systems Auditor (CISA) exam prep series** covers systems availability and capacity management. It examines how software is layered, what the operating system and its utilities do, how licensing and source code must be governed, and how organisations plan and monitor computing capacity to keep systems both available and right-sized for the business.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/RI-2Gs9AWDA" title="Systems Availability & Capacity Management" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
</div>

<div class="takeaways" markdown="1">

## What this episode covers

* **Software layering** — the hierarchy from hardware and firmware through the kernel to system utilities, and how the operating system acts as the traffic controller for all of them.
* **Operating system parameters and integrity** — how configuration settings govern control, and why the OS must isolate processes and enforce least privilege to protect itself.
* **Utility programs** — what they do, why powerful ones can bypass security, and why access must be tightly restricted.
* **Software licensing** — licence types, auditor steps for catching violations, and the range of paid models from per-seat to enterprise-wide.
* **Source code protection** — version control systems, distributed repositories, branching, rollback, and escrow agreements.
* **Capacity management** — planning, monitoring, and tuning computing resources to match business growth without overspending.

Watch the full episode above for the worked examples and detailed explanations of each concept.

</div>

## Frequently Asked Questions

### How is a computer's software layered and what does the operating system do?
Software is organised as a hierarchy with hardware and firmware at the base, the privileged kernel above it, and system software utilities above that. The operating system sits at the heart of this structure and acts as the interface between the user, the processor, and applications, managing how everything shares the processor, memory, storage, and devices. Reviewing the operating system's configuration parameters is the best way for an auditor to understand how controls actually work in practice.

### Why must utility programs be tightly restricted in an operating environment?
Utility programs perform routine maintenance tasks such as testing data quality and analysing application behaviour, but many powerful utilities can bypass security controls and leave no audit trail. Because of this risk, access to the most powerful utilities must be tightly restricted to authorised personnel only. An auditor should confirm that these programs are not freely available to general operators or developers.

### How should source code be protected according to CISA exam concepts?
Source code is the human-readable text behind a program and may contain intellectual property, so access must be restricted to authorised individuals. A version control system should manage a central repository where developers check code out and back in, creating a revision history that supports parallel work, rollback, and branching. An auditor should confirm who can read the code, who can push it to production, that it is backed up including offsite copies, and whether an escrow agreement protects access when a vendor will not share the source.

### What is capacity management and how is it planned?
Capacity management is the discipline of planning and monitoring computing and network resources so that they are used efficiently and can scale with the business. The plan is built with input from users and management, reviewed at least annually, and based on real experience together with projected growth across processor use, storage, bandwidth, and user numbers. The real aim is to match capacity to what the business needs without overspending, buying expensive resources just before they are actually required.

<div class="cta" markdown="1">

### 📚 Master the ISACA CISA Exam!

Ready to test your knowledge? Access chapter-specific **Multiple Choice Questions (MCQs)** and full-length practice exams for the ISACA CISA certification at **[RooCloud.com](https://roocloud.com)**. Solve the chapter-wise questions to reinforce this lesson before moving to the next episode.

</div>

---

*Reference: This article is based on concepts discussed in [Systems Availability & Capacity Management](https://www.youtube.com/watch?v=RI-2Gs9AWDA).*
