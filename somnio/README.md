<div align="center">

# Somnio

**Dream Journal & Network Platform**

![Next.js](https://img.shields.io/badge/Next.js-4C1D95?style=flat-square)
![React](https://img.shields.io/badge/React-4C1D95?style=flat-square)
![Node.js](https://img.shields.io/badge/Node.js-4C1D95?style=flat-square)
![Express](https://img.shields.io/badge/Express-4C1D95?style=flat-square)
![Neo4j](https://img.shields.io/badge/Neo4j-4C1D95?style=flat-square)
![Three.js](https://img.shields.io/badge/Three.js-4C1D95?style=flat-square)
![JWT](https://img.shields.io/badge/JWT-4C1D95?style=flat-square)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-4C1D95?style=flat-square)

[![Source on GitHub](https://img.shields.io/badge/Source-GitHub-181717?style=flat-square&logo=github)](https://github.com/angelshinh1/somnio)
[![Live site](https://img.shields.io/badge/Live-somnio-4C1D95?style=flat-square)](https://somnio-r9ro.vercel.app/)

</div>

| Year | Role | Team | Category |
| --- | --- | --- | --- |
| 2026 | Solo Developer | Personal project | Full-Stack · Graph Database |

---

> Somnio lets people log their dreams and then discover who else, anywhere, has dreamt something similar — surfaced not as a search box but as a living 3D network of glowing, connected orbs.

## The matching problem

Real semantic similarity between two dream descriptions is an NLP-embeddings problem, and that gets expensive fast at any real scale. Instead, the matching engine weighs three cheaper, tag-driven signals: tag overlap (50%), extracted-keyword overlap (35%), and emotional-state similarity (15%). Two dreams connect once they cross a 20% similarity score, with anything past 70% flagged as a strong match.

---

## Why a graph database

Dream connections are inherently graph-shaped — a dream can relate to dozens of others, each relationship carrying its own similarity weight. Modeling that in a relational schema means either a sprawling join table or giving up on querying it efficiently. Neo4j makes "find everything connected to this dream, ranked by strength" a native, fast query instead of a workaround.

---

## Rendering the network

The frontend renders each dream as a glowing orb in 3D space via Three.js and React Three Fiber, with connecting lines drawn between related dreams. Lucid and recurring dreams get their own visual markers — sparkles and rings — so patterns are visible before you read a single word. Users can rotate and zoom through their own personal dream network, or the public one.

---

## Privacy by default

Every dream is private unless the author opts it into the public network, and JWT-backed auth keeps that boundary enforced end to end — private dreams never enter the similarity index other users can query against.

| similarity for a strong match | weighted signals, no embeddings API | minimum threshold to connect two dreams |
| :---: | :---: | :---: |
| **70%+** | **3** | **20%** |

---

<div align="center">

[← All case studies](../README.md)

</div>
