---
layout: default
title: "Public Key Infrastructure | ISACA CISA Ep. 61"
description: "Covers public key infrastructure (PKI), digital certificates, key management, certificate revocation, and audit risks. ISACA CISA exam prep, Episode 61."
keywords: "public key infrastructure, PKI, digital certificate, certificate authority, key management, certificate revocation, OCSP, revocation list, registration authority, CISA exam prep"
author: "RooCloud"
image: "https://img.youtube.com/vi/aAVTJzQ1slE/maxresdefault.jpg"
permalink: /domain-5-protection-of-information-assets/ep61-public-key-infrastructure.html
---

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "VideoObject",
  "name": "Public Key Infrastructure",
  "description": "Covers public key infrastructure (PKI), digital certificates, key management, certificate revocation, and audit risks. ISACA CISA exam prep, Episode 61.",
  "thumbnailUrl": "https://img.youtube.com/vi/aAVTJzQ1slE/maxresdefault.jpg",
  "uploadDate": "2026-06-11",
  "contentUrl": "https://www.youtube.com/watch?v=aAVTJzQ1slE",
  "embedUrl": "https://www.youtube.com/embed/aAVTJzQ1slE",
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
      "name": "What is public key infrastructure and what are its main components?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Public key infrastructure (PKI) is a system of policies, hardware, software, and people that distributes public keys by wrapping them inside digital certificates. Its core components include the certificate authority that issues and signs certificates, a registration authority that handles identity verification, a certificate practice statement that describes how certificates are issued, and a certificate revocation list of invalidated certificates."
      }
    },
    {
      "@type": "Question",
      "name": "What does a digital certificate contain and who issues it?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "A digital certificate binds a public key to its owner and is issued and digitally signed by a certificate authority. That signature is what proves the key belongs to the right entity. The certificate policy defines the actors, roles, and rules governing how certificates are created and managed."
      }
    },
    {
      "@type": "Question",
      "name": "How are cryptographic keys managed across their life cycle?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Key management follows a defined life cycle covering creation, secure distribution, protected storage (sometimes under dual custody or escrow), rotation to retire old keys, recovery and backup against loss, and finally destruction at end of life. Key management is more complex with symmetric encryption but simpler with asymmetric approaches."
      }
    },
    {
      "@type": "Question",
      "name": "What is certificate revocation and how is it communicated?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Certificate revocation ends a certificate's validity before its expiry date, due to reasons such as a compromised private key, an affiliation change, or a decommissioned server. Revoked certificates are published on a certificate revocation list that browsers check before trusting a certificate. A faster alternative is a status protocol that lets a client query one certificate instantly; OCSP stapling further improves performance by having the web server attach the response itself."
      }
    }
  ]
}
</script>

**[🏠 Back to Exam Syllabus](../README.md)** | **[📺 RooCloud on YouTube](https://youtube.com/@roocloud)** | **[🌐 RooCloud Practice Exams](https://roocloud.com)**

---

# Public Key Infrastructure

This episode of the **ISACA Certified Information Systems Auditor (CISA) exam prep series** introduces public key infrastructure (PKI) — the trust engine that underpins secure digital communication. The episode covers how PKI is structured, how certificates are issued and managed, and what an auditor must examine to verify that this critical trust system is well-founded and well-maintained.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/aAVTJzQ1slE" title="Public Key Infrastructure" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
</div>

<div class="takeaways" markdown="1">

## What this episode covers

* **Public Key Infrastructure (PKI)** — the policies, hardware, software, and people that vouch for who owns which public key.
* **Certificate Authority and supporting roles** — how a certificate authority issues and signs certificates, with the registration authority, certificate policy, and certificate practice statement working alongside it.
* **Digital certificates** — what they contain, how they bind a public key to its owner, and why the CA signature matters.
* **Key management life cycle** — creation, distribution, storage, escrow, rotation, recovery, and destruction of cryptographic keys.
* **Certificate revocation** — reasons for revoking a certificate early, the difference between revoked and hold status, and how revocation lists and status protocols operate.
* **Audit risks in PKI** — outdated protocols, mismanaged certificates, rogue certificates, and the critical danger of a compromised root certificate authority.

Watch the full episode above for the worked examples and detailed explanations of each concept.

</div>

## Frequently Asked Questions

### What is public key infrastructure and what are its main components?
Public key infrastructure (PKI) is a system of policies, hardware, software, and people that distributes public keys by wrapping them inside digital certificates. Its core components include the certificate authority that issues and signs certificates, a registration authority that handles identity verification, a certificate practice statement that describes how certificates are issued, and a certificate revocation list of invalidated certificates.

### What does a digital certificate contain and who issues it?
A digital certificate binds a public key to its owner and is issued and digitally signed by a certificate authority. That signature is what proves the key belongs to the right entity. The certificate policy defines the actors, roles, and rules governing how certificates are created and managed.

### How are cryptographic keys managed across their life cycle?
Key management follows a defined life cycle covering creation, secure distribution, protected storage (sometimes under dual custody or escrow), rotation to retire old keys, recovery and backup against loss, and finally destruction at end of life. Key management is more complex with symmetric encryption but simpler with asymmetric approaches.

### What is certificate revocation and how is it communicated?
Certificate revocation ends a certificate's validity before its expiry date, due to reasons such as a compromised private key, an affiliation change, or a decommissioned server. Revoked certificates are published on a certificate revocation list that browsers check before trusting a certificate. A faster alternative is a status protocol that lets a client query one certificate instantly; OCSP stapling further improves performance by having the web server attach the response itself.

<div class="cta" markdown="1">

### 📚 Master the ISACA CISA Exam!

Ready to test your knowledge? Access chapter-specific **Multiple Choice Questions (MCQs)** and full-length practice exams for the ISACA CISA certification at **[RooCloud.com](https://roocloud.com)**. Solve the chapter-wise questions to reinforce this lesson before moving to the next episode.

</div>

---

*Reference: This article is based on concepts discussed in [Public Key Infrastructure](https://www.youtube.com/watch?v=aAVTJzQ1slE).*
