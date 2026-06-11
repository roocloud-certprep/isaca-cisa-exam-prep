---
layout: default
title: "Database Management | ISACA CISA Ep. 46"
description: "Master database management for the CISA exam: DBMS structure, relational model, normalization, NoSQL types, and database audit controls. ISACA CISA exam prep, Episode 46."
keywords: "database management, DBMS, relational database, normalization, referential integrity, data dictionary, NoSQL, object-oriented database, database controls, CISA exam prep, database schemas, database security"
author: "RooCloud"
image: "https://img.youtube.com/vi/QDtnuVBIx-8/maxresdefault.jpg"
permalink: /domain-4-information-systems-operations-resilience/ep46-database-management.html
---

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "VideoObject",
  "name": "Database Management",
  "description": "Master database management for the CISA exam: DBMS structure, relational model, normalization, NoSQL types, and database audit controls. ISACA CISA exam prep, Episode 46.",
  "thumbnailUrl": "https://img.youtube.com/vi/QDtnuVBIx-8/maxresdefault.jpg",
  "uploadDate": "2026-06-11",
  "contentUrl": "https://www.youtube.com/watch?v=QDtnuVBIx-8",
  "embedUrl": "https://www.youtube.com/embed/QDtnuVBIx-8",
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
      "name": "What does a database management system do and how is it structured?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "A database management system organises, controls, and provides access to the data that applications need, reducing duplication, cutting access time, and providing basic security over sensitive information. Underneath, it rests on metadata described by three schemas: the conceptual schema, which is the overall logical view; the external schema, which is each user's tailored view; and the internal schema, which is how data physically sits on disk. A data dictionary and directory system manages that metadata, indexing and describing every item, blocking unauthorised changes, and answering queries about data definitions."
      }
    },
    {
      "@type": "Question",
      "name": "What makes the relational database model so widely used?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "The relational model organises data into simple tables of rows and columns, where each row carries its own unique identity and column values are all of the same type. Relationships between tables are defined only at retrieval time using joins that match key values, making the model dynamic and independent of physical storage, which makes it far easier to understand, modify, and secure. Most enterprise systems run on relational databases, and the model dominates because of its flexibility and the ability to query data using a high-level query language."
      }
    },
    {
      "@type": "Question",
      "name": "How does normalization keep relational data clean?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Normalization applies rules that store the minimum data needed to answer queries without redundancy. Each attribute holds just one value for a given record, every record has a primary key that uniquely identifies it, and the other attributes depend fully on that key. Referential integrity then requires that any foreign key must either be empty or point to a real row in another table, forbidding links to records that do not exist."
      }
    },
    {
      "@type": "Question",
      "name": "What should an auditor review when examining a database?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "An auditor should check the logical schema to confirm entities and relationships are properly defined, and the physical schema to confirm storage and indexes match requirements. Security controls including roles, passwords, and encryption should be examined, and it should be confirmed that production data copies are authorised and masked when sensitive. Backup and disaster recovery procedures should be reviewed for availability, interfaces with other programs should be checked for integrity during import and export, and the auditor should confirm the database has an identified owner and a valid licence."
      }
    }
  ]
}
</script>

**[🏠 Back to Exam Syllabus](../README.md)** | **[📺 RooCloud on YouTube](https://youtube.com/@roocloud)** | **[🌐 RooCloud Practice Exams](https://roocloud.com)**

---

# Database Management

This episode of the **ISACA Certified Information Systems Auditor (CISA) exam prep series** covers database management. It explains what a database management system does, how it is structured through its schemas and data dictionary, surveys the four classic database models including the dominant relational model and the growing NoSQL family, and describes the controls and auditor review areas that determine whether organisational data can be trusted.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/QDtnuVBIx-8" title="Database Management" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
</div>

<div class="takeaways" markdown="1">

## What this episode covers

* **DBMS role and structure** — how it reduces duplication, cuts access time, and provides security, built on three schemas and a data dictionary.
* **Data dictionary types** — active dictionaries that enforce rules automatically versus passive dictionaries used as reference only.
* **Granular access control** — controlling access between users, programs, transactions, and individual data fields.
* **Four classic database models** — hierarchical, network, relational, and object-oriented, with their respective strengths and limitations.
* **Relational model and normalization** — tables, primary keys, joins, normalization rules, and referential integrity.
* **NoSQL and modern databases** — key-value stores, column-oriented, graph, document, time-series, and spatial stores, plus sharding and dynamic schemas.
* **Database controls and auditor checklist** — definition standards, access controls, concurrency, checkpoints, performance monitoring, and the fields an IS auditor reviews.

Watch the full episode above for the worked examples and detailed explanations of each concept.

</div>

## Frequently Asked Questions

### What does a database management system do and how is it structured?
A database management system organises, controls, and provides access to the data that applications need, reducing duplication, cutting access time, and providing basic security over sensitive information. Underneath, it rests on metadata described by three schemas: the conceptual schema, which is the overall logical view; the external schema, which is each user's tailored view; and the internal schema, which is how data physically sits on disk. A data dictionary and directory system manages that metadata, indexing and describing every item, blocking unauthorised changes, and answering queries about data definitions.

### What makes the relational database model so widely used?
The relational model organises data into simple tables of rows and columns, where each row carries its own unique identity and column values are all of the same type. Relationships between tables are defined only at retrieval time using joins that match key values, making the model dynamic and independent of physical storage, which makes it far easier to understand, modify, and secure. Most enterprise systems run on relational databases, and the model dominates because of its flexibility and the ability to query data using a high-level query language.

### How does normalization keep relational data clean?
Normalization applies rules that store the minimum data needed to answer queries without redundancy. Each attribute holds just one value for a given record, every record has a primary key that uniquely identifies it, and the other attributes depend fully on that key. Referential integrity then requires that any foreign key must either be empty or point to a real row in another table, forbidding links to records that do not exist.

### What should an auditor review when examining a database?
An auditor should check the logical schema to confirm entities and relationships are properly defined, and the physical schema to confirm storage and indexes match requirements. Security controls including roles, passwords, and encryption should be examined, and it should be confirmed that production data copies are authorised and masked when sensitive. Backup and disaster recovery procedures should be reviewed for availability, interfaces with other programs should be checked for integrity during import and export, and the auditor should confirm the database has an identified owner and a valid licence.

<div class="cta" markdown="1">

### 📚 Master the ISACA CISA Exam!

Ready to test your knowledge? Access chapter-specific **Multiple Choice Questions (MCQs)** and full-length practice exams for the ISACA CISA certification at **[RooCloud.com](https://roocloud.com)**. Solve the chapter-wise questions to reinforce this lesson before moving to the next episode.

</div>

---

*Reference: This article is based on concepts discussed in [Database Management](https://www.youtube.com/watch?v=QDtnuVBIx-8).*
