---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

## Education

- **PhD research in post-quantum cryptography**, Simula UiB, Bergen, Norway — Jun 2024–present. Research on fault injection, error resilience, and secure implementation of PQC algorithms.
- **M.Sc. in Mathematics**, Karlsruhe Institute of Technology, Germany. Industrial master's thesis at Infineon Technologies, Munich: *Countermeasures against Fault Attacks on Lattice-Based PQC Algorithms*; grade 1.0.
- **B.Sc. in Mathematics**, Karlsruhe Institute of Technology, Germany.

## Research and industry experience

- **PhD candidate**, Simula UiB, Bergen, Norway — Jun 2024–present
  - Developed and evaluated error-detection methods for number theoretic transforms in lattice-based PQC, published at [CASCADE 2025](/publication/nttPaper).
  - Studied practical fault injection attacks on post-quantum signature implementations, including [MAYO](/publication/splitting-the-mayo), [MQOM, SDitH, and FAEST](/publication/faulting-the-proof).
  - Contributed to an industry-facing report on international PQC transition strategies, algorithm security, and implementation.
  - Helped organize a [NorPQC workshop](https://simula-uib.no/norpqc/) on transition planning for Norwegian organizations.
- **Industrial master's thesis researcher**, Infineon Technologies, Munich, Germany — Oct 2023–Apr 2024
  - Investigated countermeasures against fault attacks on lattice-based PQC algorithms.
  - Co-invented the published, pending US patent application [*Encryption device and method* (US20260064806A1)](https://patents.google.com/patent/US20260064806A1/en).
- **Research intern**, KDDI Research, Saitama, Japan — Oct 2022–Feb 2023
  - Researched code-based cryptography and optimized information set decoding attacks on the Syndrome Decoding Problem.
  - Implemented and compared modern ISD algorithms in Python; [presented the results at SCIS 2023](/publication/syndrome-decoding-scis).
- **Software development and testing**, PROMATIS
  - Developed manual and automated tests, implemented features in a Java desktop application, and contributed to technical documentation.
- **Student assistant**, Karlsruhe Institute of Technology, Karlsruhe, Germany — Apr 2021–Feb 2022
  - Implemented numerical methods, including Runge–Kutta and Krylov techniques, in Python and taught tutorials for first-year students.

## Patent application

- [*Encryption device and method*, US20260064806A1](https://patents.google.com/patent/US20260064806A1/en) — published 5 Mar 2026; pending. Co-inventors: Lukas Holzbaur, Mohamed Abdelmonem, and Alexander Zeh.

## Talks and academic activities

- Presented at the Norwegian Cryptology Seminar in [2024](https://wiki.math.ntnu.no/nks/nks24), [2025](https://wiki.math.ntnu.no/nks/nks25), and 2026.
- Coordinated speakers, logistics, and on-site support for the three-day ICT Research School 2026 program for approximately 45 PhD students.
- Avicenna Studienwerk scholarship recipient.
- Participated in the [PQC 2024 summer school](https://ideas-ncbr.pl/en/events/pqc2024/), [2025 Real-World Crypto and Privacy Summer School](https://summerschool-croatia.cs.ru.nl/2025/), and [2025 COSIC PQC migration workshop](https://www.esat.kuleuven.be/cosic/events/migration-pqc-roadmap/).

## Skills

**Research:** Post-quantum cryptography, fault injection, fault countermeasures, number theoretic transforms, lattice-based cryptography, multivariate cryptography, code-based cryptography, information set decoding, PQC migration.

**Programming and tools:** Python, Java, MATLAB, LaTeX.

**Languages:** German (native), English (fluent), French (intermediate), Japanese (intermediate).

## Publications

<ul>{% for post in site.publications reversed %}
  {% include archive-single-cv.html %}
{% endfor %}</ul>

