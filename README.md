<h1 align="center">🔐 Cryptography CTF Roadmap</h1>

<p align="center">
  <b>A step-by-step path to go from zero to boss at CTF cryptography.</b><br>
  Rooms, tools, attacks & resources — all organized, all in one place.
</p>

<p align="center">
  <a href="https://github.com/thisisshamim/Cryptography-CTF-Roadmap/stargazers"><img src="https://img.shields.io/github/stars/thisisshamim/Cryptography-CTF-Roadmap?style=flat&color=3fb950" alt="Stars"></a>
  <a href="https://github.com/thisisshamim/Cryptography-CTF-Roadmap/pulls"><img src="https://img.shields.io/github/issues-pr/thisisshamim/Cryptography-CTF-Roadmap?style=flat&color=58a6ff" alt="Pull Requests"></a>
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat" alt="License">
  <img src="https://img.shields.io/badge/Made%20with-Markdown-1f425f?style=flat" alt="Made with Markdown">
  <a href="https://github.com/thisisshamim/Cryptography-CTF-Roadmap/commits"><img src="https://img.shields.io/github/last-commit/thisisshamim/Cryptography-CTF-Roadmap?style=flat&color=orange" alt="Last Commit"></a>
  <img src="https://img.shields.io/badge/Topic-Cryptography-e4deff?style=flat" alt="Topic">
</p>

> ⚠️ **Rename note:** the badges point to `thisisshamim/Cryptography-CTF-Roadmap`. Change that to your real owner/repo and the star/PR/commit badges will show live counts.

* * *

## 🚀 Welcome, Hackers!

This is my personal roadmap to mastering the **crypto** category in CTFs — the one everyone scrolls past. The plan: learn the theory, drill the attacks, then grind challenges until pattern-recognition kicks in.

> 🔐 **How to track progress:** these `- [ ]` boxes render as checkboxes on GitHub. In this README they're read-only — edit the file (`[ ]` → `[x]`) to mark a room done. Want *clickable* ticking? Put this list in a **GitHub Issue** or use the live HTML tracker (see [Progress Tracker](#-progress-tracker)).

* * *

## 📜 Table of Contents

| 🔖 Category | 🔢 Rooms | ✅ Completed |
| --- | :---: | :---: |
| **[Phase 1 — Foundation](#-phase-1--foundation)** | 3 | 0 |
| **[Phase 2 — Core Theory](#-phase-2--core-theory)** | 4 | 0 |
| **[Phase 3 — Deeper (Crypto 101)](#-phase-3--deeper-crypto-101)** | 2 | 0 |
| **[Phase 4 — Hash Cracking](#-phase-4--hash-cracking)** | 2 | 0 |
| **[Phase 5 — RSA & Applied Attacks](#-phase-5--rsa--applied-attacks)** | 5 | 0 |
| **[Phase 6 — CTF Practice](#-phase-6--ctf-practice)** | 5 | 0 |
| **Total Rooms** | **21** | **0** |

* * *

## 🧩 Phase 1 — Foundation

> Basic ideas, no heavy math. Build the vocabulary first.

- [ ] 🕵️ TryHackMe | [Cryptography Concepts](https://tryhackme.com/room/cryptographyconcepts) — intuition, no math
- [ ] 🕵️ TryHackMe | [Cryptography for Dummies](https://tryhackme.com/room/cryptographyfordummies) — symmetric vs asymmetric
- [ ] 🕵️ TryHackMe | CyberChef: The Basics — the decode/encode Swiss-army knife

## 🔑 Phase 2 — Core Theory

> The main **Cryptography** module. This is the backbone.

- [ ] 🕵️ TryHackMe | [Cryptography Basics](https://tryhackme.com/room/cryptographybasics) — symmetric, Caesar, basic math
- [ ] 🕵️ TryHackMe | [Public Key Cryptography Basics](https://tryhackme.com/room/publickeycrypto) — RSA, Diffie-Hellman, SSH, signatures
- [ ] 🕵️ TryHackMe | Hashing Basics — hashing, password verification, integrity
- [ ] 🕵️ TryHackMe | [John the Ripper: The Basics](https://tryhackme.com/room/johntheripperbasics) — hash-cracking tool *(do after the 3 above)*

## 🧠 Phase 3 — Deeper (Crypto 101)

> Older but excellent deep-dive series.

- [ ] 🕵️ TryHackMe | Hashing - Crypto 101 — hashing in detail
- [ ] 🕵️ TryHackMe | [Encryption - Crypto 101](https://tryhackme.com/room/encryptioncrypto101) — RSA, key exchange, quantum note

## 💥 Phase 4 — Hash Cracking

> Turn theory into practice — crack real hashes.

- [ ] 🕵️ TryHackMe | [Crack the Hash](https://tryhackme.com/room/crackthehash) — crack various hash types
- [ ] 🕵️ TryHackMe | [Crack The Hash Level 2](https://tryhackme.com/room/crackthehashlevel2) — custom wordlists, mutation rules

## 🧮 Phase 5 — RSA & Applied Attacks

> Where it gets fun. RSA breaks are the heart of CTF crypto.

- [ ] 🕵️ TryHackMe | [Brute It](https://tryhackme.com/room/bruteit) — brute-force + RSA key crack + privesc (full box)
- [ ] 🕵️ TryHackMe | [Breaking RSA](https://tryhackme.com/room/breakrsa) — Fermat factorization on weak RSA
- [ ] 🕵️ TryHackMe | [Breaking Crypto the Simple Way](https://tryhackme.com/room/breakingcryptothesimpleway) — common prime / GCD, close primes
- [ ] 🕵️ TryHackMe | [DarkMatter](https://tryhackme.com/room/hfb1darkmatter) — weak RSA → recover key, decrypt ransomware
- [ ] 🕵️ TryHackMe | [Introduction to Cryptography](https://tryhackme.com/room/cryptographyintro) — AES, DH, PKI, TLS *(big room, ~4 hrs)*

## 🏁 Phase 6 — CTF Practice

> Speed and pattern recognition. Treat these like real CTFs.

- [ ] 🕵️ TryHackMe | [c4ptur3-th3-fl4g](https://tryhackme.com/room/c4ptur3th3fl4g) — encoding/cipher flag challenge
- [ ] 🕵️ TryHackMe | [Agent Sudo](https://tryhackme.com/room/agentsudoctf) — enum + brute-force + hash cracking
- [ ] 🕵️ TryHackMe | [CTF Collection Vol 1](https://tryhackme.com/room/ctfcollectionvol1) — stego + crypto + encoding
- [ ] 🕵️ TryHackMe | [CTF Collection Vol 2](https://tryhackme.com/room/ctfcollectionvol2) — web-based CTF, crypto included
- [ ] 🕵️ TryHackMe | [Cicada-3301 Vol 1](https://tryhackme.com/room/cicada3301vol1) — stego + crypto challenge

* * *

## 🛠️ Essential Tools

| Tool | Use |
| --- | --- |
| **CyberChef** | encode / decode anything |
| **PyCryptodome** | AES, RSA, hashing in Python |
| **SageMath** | number theory, ECC, lattices |
| **RsaCtfTool** | 20+ automated RSA attacks |
| **hashcat / John** | GPU & CPU hash cracking |
| **factordb.com** | check if a modulus is already factored |

## 📚 After TryHackMe — Go Pro

- 🔐 **[CryptoHack](https://cryptohack.org)** — the best crypto-only practice platform
- 🧪 **[cryptopals](https://cryptopals.com)** — implement real attacks by hand
- 📖 **[Crypto 101](https://crypto101.io)** (free book) — gentle start
- 🎥 **Christof Paar** lectures (YouTube) — clean theory

## 📈 Progress Tracker

Markdown checkboxes in this README are read-only. For **clickable** progress tracking, use the companion HTML tracker (`index.html`) — host it on GitHub Pages and tick rooms with one click; progress saves in your browser.

* * *

## 🤝 Contributing

Found a great crypto room or a better attack resource? PRs welcome!

1. Fork the repo
2. Add the room/resource in the right phase
3. Open a pull request

* * *

<p align="center">
  <b>⭐ Star this repo if it helps your crypto journey!</b><br>
  <i>Made with ☕ and too many factordb lookups.</i>
</p>