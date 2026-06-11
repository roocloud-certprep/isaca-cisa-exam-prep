---
layout: default
title: "System Migration, Infrastructure Deployment & Data Conversion | ISACA CISA Ep. 32"
description: "Covers data conversion risks, changeover strategies, post-go-live maintenance, and certification versus accreditation for ISACA CISA exam prep, Episode 32."
keywords: "data conversion, system migration, parallel changeover, phased changeover, abrupt changeover, rollback, certification, accreditation, infrastructure deployment, CISA exam prep"
author: "RooCloud"
image: "https://img.youtube.com/vi/2HWmJ-_6vBU/maxresdefault.jpg"
permalink: /domain-3-information-systems-acquisition-development/ep32-system-migration-infrastructure-deployment-data-conversion.html
---

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "VideoObject",
  "name": "System Migration, Infrastructure Deployment & Data Conversion",
  "description": "Covers data conversion risks, changeover strategies, post-go-live maintenance, and certification versus accreditation for ISACA CISA exam prep, Episode 32.",
  "thumbnailUrl": "https://img.youtube.com/vi/2HWmJ-_6vBU/maxresdefault.jpg",
  "uploadDate": "2026-06-11",
  "contentUrl": "https://www.youtube.com/watch?v=2HWmJ-_6vBU",
  "embedUrl": "https://www.youtube.com/embed/2HWmJ-_6vBU",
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
      "name": "Why is data conversion considered especially risky during a system migration?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Data conversion is risky because old and new systems rarely share the same formats, structures, and coding schemes, so moving data while preserving its meaning and integrity requires careful planning. The task is usually a one-time event, and the input validation checks built into the new system are not yet available to catch errors. Audit trails and logs must be used to verify accuracy, and every step in the test environment must be recorded so it can be repeated exactly in production."
      }
    },
    {
      "@type": "Question",
      "name": "What are the three changeover strategies and their key trade-offs?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Parallel changeover runs old and new systems together until users trust the new one; it is the safest but doubles the workload. Phased changeover replaces one module at a time for a controlled transition, but it stretches the project duration and complicates support. Abrupt changeover switches everything on a single cutoff date, which is the fastest approach but carries the greatest risk if problems arise."
      }
    },
    {
      "@type": "Question",
      "name": "What is the difference between certification and accreditation of a system?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Certification is a thorough technical assessment in which an assessor checks how well the system's controls meet security requirements, and its results feed a risk reassessment. Accreditation is the management decision to authorize operation, where a senior official formally accepts the residual risk. By accrediting the system that official takes personal accountability for its security."
      }
    },
    {
      "@type": "Question",
      "name": "What should an auditor check in the ongoing maintenance phase after go-live?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "The auditor should confirm that a method exists to authorize and track change requests and that emergency change procedures are defined. The change log should show every change was resolved, and access restrictions should be tight over production source code and modules. The auditor should also sample changes from the log to confirm they were documented, tested, and properly made, and verify that only one source version matches each production module."
      }
    }
  ]
}
</script>

**[🏠 Back to Exam Syllabus](../README.md)** | **[📺 RooCloud on YouTube](https://youtube.com/@roocloud)** | **[🌐 RooCloud Practice Exams](https://roocloud.com)**

---

# System Migration, Infrastructure Deployment & Data Conversion

This episode of the ISACA Certified Information Systems Auditor (CISA) exam prep series addresses the high-risk transition from a tested system to a live production environment, covering the mechanics and risks of data conversion, the three strategies for switching users to a new system, how maintenance and change control continue after go-live, and the formal certification and accreditation process.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/2HWmJ-_6vBU" title="System Migration, Infrastructure Deployment & Data Conversion" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
</div>

<div class="takeaways" markdown="1">

## What this episode covers

* **Data conversion risks** — why format differences, one-time execution, and missing input validation make conversion uniquely dangerous.
* **Conversion planning steps** — deciding what to convert by program versus by hand, cleansing data, setting success criteria, designing audit trails, and running a full dress rehearsal.
* **Rollback planning** — ensuring reversal tools exist before cutover so the original data can be restored if the new system fails.
* **Three changeover strategies** — parallel, phased, and abrupt, with safety versus speed trade-offs for each.
* **Post-go-live maintenance** — the auditor checks needed on change authorization, emergency procedures, change logs, and production access controls.
* **End-user training** — timing considerations, train-the-trainer sessions, and matching training to job roles.
* **Certification and accreditation** — the technical assessment versus the management authorization decision and who owns accountability.

Watch the full episode above for the worked examples and detailed explanations of each concept.

</div>

## Frequently Asked Questions

### Why is data conversion considered especially risky during a system migration?
Data conversion is risky because old and new systems rarely share the same formats, structures, and coding schemes, so moving data while preserving its meaning and integrity requires careful planning. The task is usually a one-time event, and the input validation checks built into the new system are not yet available to catch errors. Audit trails and logs must be used to verify accuracy, and every step in the test environment must be recorded so it can be repeated exactly in production.

### What are the three changeover strategies and their key trade-offs?
Parallel changeover runs old and new systems together until users trust the new one; it is the safest but doubles the workload. Phased changeover replaces one module at a time for a controlled transition, but it stretches the project duration and complicates support. Abrupt changeover switches everything on a single cutoff date, which is the fastest approach but carries the greatest risk if problems arise.

### What is the difference between certification and accreditation of a system?
Certification is a thorough technical assessment in which an assessor checks how well the system's controls meet security requirements, and its results feed a risk reassessment. Accreditation is the management decision to authorize operation, where a senior official formally accepts the residual risk. By accrediting the system that official takes personal accountability for its security.

### What should an auditor check in the ongoing maintenance phase after go-live?
The auditor should confirm that a method exists to authorize and track change requests and that emergency change procedures are defined. The change log should show every change was resolved, and access restrictions should be tight over production source code and modules. The auditor should also sample changes from the log to confirm they were documented, tested, and properly made, and verify that only one source version matches each production module.

<div class="cta" markdown="1">

### 📚 Master the ISACA CISA Exam!

Ready to test your knowledge? Access chapter-specific **Multiple Choice Questions (MCQs)** and full-length practice exams for the ISACA CISA certification at **[RooCloud.com](https://roocloud.com)**. Solve the chapter-wise questions to reinforce this lesson before moving to the next episode.

</div>

---

*Reference: This article is based on concepts discussed in [System Migration, Infrastructure Deployment & Data Conversion](https://www.youtube.com/watch?v=2HWmJ-_6vBU).*
