---
layout: default
title: "Data Encryption (Part 1 of 2) | ISACA CISA Ep. 59"
description: "Covers encryption fundamentals including symmetric vs. asymmetric encryption, hashing, elliptic curve cryptography, and digital signatures. ISACA CISA exam prep, Episode 59."
keywords: "data encryption, symmetric encryption, asymmetric encryption, hash function, digital signature, elliptic curve cryptography, quantum cryptography, homomorphic encryption, key length, CISA exam prep, cryptography fundamentals"
author: "RooCloud"
image: "https://img.youtube.com/vi/ox-beoWuMLM/maxresdefault.jpg"
permalink: /domain-5-protection-of-information-assets/ep59-data-encryption-part-1.html
---

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "VideoObject",
  "name": "Data Encryption (Part 1 of 2)",
  "description": "Covers encryption fundamentals including symmetric vs. asymmetric encryption, hashing, elliptic curve cryptography, and digital signatures. ISACA CISA exam prep, Episode 59.",
  "thumbnailUrl": "https://img.youtube.com/vi/ox-beoWuMLM/maxresdefault.jpg",
  "uploadDate": "2026-06-11",
  "contentUrl": "https://www.youtube.com/watch?v=ox-beoWuMLM",
  "embedUrl": "https://www.youtube.com/embed/ox-beoWuMLM",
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
      "name": "What is the difference between symmetric and asymmetric encryption?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Symmetric encryption uses one shared secret key for both locking and unlocking; it is fast and efficient and ideal for bulk data, but the key must be shared securely which is the hard part. Asymmetric encryption uses two keys that work as a pair, with a public key for encryption and a private key for decryption, which solves the key distribution problem because the public key can be shared openly. The trade-off is that asymmetric encryption is slower and more computationally complex."
      }
    },
    {
      "@type": "Question",
      "name": "How does a hash function differ from encryption?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Encryption is two-way and protects confidentiality by scrambling data that can be unscrambled with the right key. A hash function is one-way and turns any input into a fixed-length digest that cannot be reversed to the original, making it useful for verifying integrity rather than protecting secrecy. Altering even a single bit in the original input produces a completely different hash, so comparing the computed digest with a received digest confirms whether content has changed."
      }
    },
    {
      "@type": "Question",
      "name": "What is a digital signature and what three guarantees does it provide?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "A digital signature runs the public-key idea in reverse: the sender signs with their private key and anyone can verify with the matching public key. In practice the document is hashed first and then the digest is signed. A digital signature delivers three guarantees: integrity because any change breaks the hash, authentication because only the sender holds the private key, and nonrepudiation because the sender cannot deny signing later."
      }
    },
    {
      "@type": "Question",
      "name": "What are elliptic curve cryptography, quantum cryptography, and homomorphic encryption?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Elliptic curve cryptography is a public-key system based on the math of elliptic curves that reaches the same security as traditional asymmetric systems with much smaller keys, delivering faster operations and less bandwidth. Quantum cryptography uses the laws of physics, sending data as individual particles of light where any eavesdropping attempt changes the data and is caught instantly, though it is costly and works only over limited distances. Homomorphic encryption lets computation happen on data while it stays encrypted so it never needs to be decrypted to be processed, which is powerful for cloud and supply chain security but currently slow and resource-hungry."
      }
    }
  ]
}
</script>

**[🏠 Back to Exam Syllabus](../README.md)** | **[📺 RooCloud on YouTube](https://youtube.com/@roocloud)** | **[🌐 RooCloud Practice Exams](https://roocloud.com)**

---

# Data Encryption (Part 1 of 2)

This episode of the **ISACA Certified Information Systems Auditor (CISA) exam prep series** introduces the foundational concepts of data encryption. The session covers at a topic level what encryption is, how symmetric and asymmetric systems work and differ, what hash functions do and how they differ from encryption, where encryption is applied on networks, and the emerging cryptographic approaches that extend security further.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/ox-beoWuMLM" title="Data Encryption (Part 1 of 2)" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
</div>

<div class="takeaways" markdown="1">

## What this episode covers

* **Encryption building blocks** — algorithm, key, and key length, and why a longer key grows the difficulty of brute-force attacks exponentially.
* **Attack methods** — brute force, cryptanalysis targeting algorithm weaknesses, and the importance of truly random keys.
* **Symmetric versus asymmetric encryption** — one shared key versus a public-private key pair, and the trade-offs in speed, distribution, and capability.
* **Hash functions** — one-way digest generation, integrity verification, and the critical distinction from encryption.
* **Network encryption placement** — link encryption versus end-to-end encryption and the exposure points each approach creates.
* **Symmetric and asymmetric strengths and weaknesses** — why symmetric is preferred for bulk data and why asymmetric was invented primarily to solve the key distribution problem.
* **Emerging cryptography and digital signatures** — elliptic curve, quantum, and homomorphic encryption, plus how digital signatures deliver integrity, authentication, and nonrepudiation.

Watch the full episode above for the worked examples and detailed explanations of each concept.

</div>

## Frequently Asked Questions

### What is the difference between symmetric and asymmetric encryption?
Symmetric encryption uses one shared secret key for both locking and unlocking; it is fast and efficient and ideal for bulk data, but the key must be shared securely which is the hard part. Asymmetric encryption uses two keys that work as a pair, with a public key for encryption and a private key for decryption, which solves the key distribution problem because the public key can be shared openly. The trade-off is that asymmetric encryption is slower and more computationally complex.

### How does a hash function differ from encryption?
Encryption is two-way and protects confidentiality by scrambling data that can be unscrambled with the right key. A hash function is one-way and turns any input into a fixed-length digest that cannot be reversed to the original, making it useful for verifying integrity rather than protecting secrecy. Altering even a single bit in the original input produces a completely different hash, so comparing the computed digest with a received digest confirms whether content has changed.

### What is a digital signature and what three guarantees does it provide?
A digital signature runs the public-key idea in reverse: the sender signs with their private key and anyone can verify with the matching public key. In practice the document is hashed first and then the digest is signed. A digital signature delivers three guarantees: integrity because any change breaks the hash, authentication because only the sender holds the private key, and nonrepudiation because the sender cannot deny signing later.

### What are elliptic curve cryptography, quantum cryptography, and homomorphic encryption?
Elliptic curve cryptography is a public-key system based on the math of elliptic curves that reaches the same security as traditional asymmetric systems with much smaller keys, delivering faster operations and less bandwidth. Quantum cryptography uses the laws of physics, sending data as individual particles of light where any eavesdropping attempt changes the data and is caught instantly, though it is costly and works only over limited distances. Homomorphic encryption lets computation happen on data while it stays encrypted so it never needs to be decrypted to be processed, which is powerful for cloud and supply chain security but currently slow and resource-hungry.

<div class="cta" markdown="1">

### 📚 Master the ISACA CISA Exam!

Ready to test your knowledge? Access chapter-specific **Multiple Choice Questions (MCQs)** and full-length practice exams for the ISACA CISA certification at **[RooCloud.com](https://roocloud.com)**. Solve the chapter-wise questions to reinforce this lesson before moving to the next episode.

</div>

---

*Reference: This article is based on concepts discussed in [Data Encryption (Part 1 of 2)](https://www.youtube.com/watch?v=ox-beoWuMLM).*
