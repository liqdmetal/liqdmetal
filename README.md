<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=220&section=header&text=liqdmetal&fontSize=64&fontColor=fff&animation=fadeIn&fontAlignY=40&desc=I%20like%20stuff%20that%20works%20well.&descAlignY=62&descSize=20" width="100%" />

<a href="https://github.com/liqdmetal">
  <img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&size=20&pause=1000&color=9333EA&center=true&vCenter=true&width=680&lines=No-relay%2C+multi-chain+private+messaging;Clean-room+Rust+DERO+core%2C+diff-tested+byte-for-byte;Local+LLM+serving+on+consumer+GPUs;Post-quantum+crypto+research+%E2%80%94+limits+stated;Measure+first%2C+claim+second" alt="Typing SVG" />
</a>

[![Website](https://img.shields.io/badge/liqdmetal.dev-111111?style=for-the-badge&logo=vercel&logoColor=white)](https://liqdmetal.dev/index.html)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/liqdmetal)
[![X](https://img.shields.io/badge/X-@liqdmetal__369-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/liqdmetal_369)
[![Buy Me a Coffee](https://img.shields.io/badge/Support-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/liqdmetal)

<br>

![Privacy](https://img.shields.io/badge/🔐_Privacy_First-Active-9333EA?style=for-the-badge&labelColor=4B0082)
![Rust](https://img.shields.io/badge/🦀_Rust_Systems-Shipping-B7410E?style=for-the-badge&labelColor=6B2509)
![Research](https://img.shields.io/badge/🧪_Research-Honest_Limits-0E7490?style=for-the-badge&labelColor=083344)
![Local AI](https://img.shields.io/badge/🤖_Local_AI-Consumer_GPUs-16A34A?style=for-the-badge&labelColor=14532D)

</div>

---

<div align="center">

### 🧭 Quick Navigation

[👋 About](#-about-me) · [📊 Stats](#-github-stats) · [🚀 Projects](#-featured-projects) · [🛠️ Stack](#️-tech-stack) · [🔬 Research](#-research--write-ups) · [🗺️ Now](#️-what-im-building)

</div>

---

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=soft&color=gradient&customColorList=11,20,24&height=70&section=header&text=About%20Me&fontSize=28&fontColor=fff&fontAlignY=65&animation=fadeIn" width="100%" />
</div>

## 👋 About Me

```rust
const LIQDMETAL: Builder = Builder {
    handle:   "liqdmetal",
    tagline:  "I like stuff that works well.",
    focus: [
        "No-relay, multi-chain private messaging (Spore)",
        "Clean-room Rust implementations of difficult protocols",
        "Local LLM serving + long-context tuning on consumer GPUs",
        "Post-quantum cryptography research — labeled research, never oversold",
        "Measurement harnesses with raw results attached",
    ],
    stack: Stack {
        languages: ["Rust", "Go", "Python", "C", "C++", "Bash"],
        systems:   ["Linux", "Docker", "GitHub Actions", "CUDA-class GPU rigs"],
        crypto:    ["ElGamal", "Pedersen commitments", "Bulletproofs", "ML-DSA-65", "Lattice commitments"],
    },
    method: "Measure first, claim second. If it's research, say so on the tin.",
};
```

<div align="center">

```bash
git clone https://github.com/liqdmetal/<repo>   # everything public, read the README first
```

</div>

---

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=soft&color=gradient&customColorList=6,11,20&height=70&section=header&text=GitHub%20Stats&fontSize=28&fontColor=fff&fontAlignY=65&animation=fadeIn" width="100%" />
</div>

## 📊 GitHub Stats

<div align="center">

<img src="https://github-stats-extended.vercel.app/api?username=liqdmetal&show_icons=true&theme=tokyonight&hide_border=true" width="48%" />
<img src="https://streak-stats.demolab.com/?user=liqdmetal&theme=tokyonight&hide_border=true" width="48%" />

<br>

<img src="https://github-stats-extended.vercel.app/api/top-langs/?username=liqdmetal&layout=compact&theme=tokyonight&hide_border=true" width="48%" />

</div>

---

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=soft&color=gradient&customColorList=24,25,6&height=70&section=header&text=Featured%20Projects&fontSize=28&fontColor=fff&fontAlignY=65&animation=fadeIn" width="100%" />
</div>

## 🚀 Featured Projects

### 🍄 Flagship: Spore — a no-relay, multi-chain private messenger

**Spore (m³)** — *wallet-to-wallet, money and message in the same atomic transaction.*

An end-to-end-encrypted, forward-private, "compostable" messenger that rides eight chains. No central server, no VC, no token. Short whispers ride the transaction payload; longer bodies use a direct peer transport with no relay.

- 🔐 **E2E encryption with forward privacy** — keys and ciphertext rot on your schedule
- 🌐 **Multi-chain by design** — one messenger across any supported chain, not a single-chain bot
- 🧵 **Two implementations, one wire contract** — the Go messenger ships a drop-in Rust peer (`spore-peer`), and spore's `scripts/gates.sh` exercises them against each other in both directions
- 🚫 **No relay, no server, no token** — the chain is the mailbox
- 🧪 **Try it without a wallet** — `spore demo` runs with no chain and no wallet

![Go](https://img.shields.io/badge/-Go-00ADD8?style=flat-square&logo=go&logoColor=white) ![Rust](https://img.shields.io/badge/-Rust-000000?style=flat-square&logo=rust&logoColor=white) ![E2E](https://img.shields.io/badge/-End--to--End_Encrypted-9333EA?style=flat-square) ![No Token](https://img.shields.io/badge/-No_Token-4B0082?style=flat-square)

> 🔗 [`spore`](https://github.com/liqdmetal/spore) · [`spore-peer`](https://github.com/liqdmetal/spore-peer)

### 🔐 Privacy, Cryptography & Chain Tech

| Project | Description | Tech | Source |
|---|---|---|---|
| 🦀 **derohe-rs** | Clean-room Rust DERO node, wallet, and consensus core — verified byte-for-byte against the Go reference with differential testing (2,500+ vectors). BSD-3-Clause. | ![Rust](https://img.shields.io/badge/-Rust-000000?style=flat-square&logo=rust&logoColor=white) | [Repo](https://github.com/liqdmetal/derohe-rs) |
| 🧰 **dero-dev-tooling** | DERO developer-tooling platform on `derohe-rs` — parse addresses, commit amounts confidentially, run contracts, scaffold dApps without touching group arithmetic. | ![Rust](https://img.shields.io/badge/-Rust-000000?style=flat-square&logo=rust&logoColor=white) | [Repo](https://github.com/liqdmetal/dero-dev-tooling) |
| 🧬 **chitin-pqct** | Post-quantum confidential-transactions research lab — lattice commitments + ML-DSA-65. Research, not a security claim. | ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white) | [Repo](https://github.com/liqdmetal/chitin-pqct) |
| ⛏️ **pq-mining** | Research-only code-based proof-of-work experiments (bounded-weight syndrome decoding, golden vectors, attack audits). Not deployed. | ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white) | [Repo](https://github.com/liqdmetal/pq-mining) |

### 🤖 Local AI & GPU

| Project | Description | Tech | Source |
|---|---|---|---|
| 📏 **strata-3090-bench** | Measurement harness and raw results for serving Qwen4-35B-A3B (MoE) on a single RTX 3090 (24 GB) at 262,144-token context. All numbers reproducible from attached JSON. | ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white) ![CUDA](https://img.shields.io/badge/-CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white) | [Repo](https://github.com/liqdmetal/strata-3090-bench) |
| 🧰 **llm-toolkit** | Local model-serving lab (RTX 5090 / 3090 tuning, KV-cache experiments) plus a client that falls back to free remote portals. | ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white) | [Repo](https://github.com/liqdmetal/llm-toolkit) |
| 🩺 **ollama-shim** | Single-file, self-healing Ollama proxy with watchdog, secure auto-revive, and alerting for the local AI stack. | ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white) | [Repo](https://github.com/liqdmetal/ollama-shim) |
| 💎 **cutlass-miner-release** | Binary releases for a closed-source Pearl (pearlhash) miner for RTX 30/40/50 series. 2% dev fee, checksum-verified downloads. | ![CUDA](https://img.shields.io/badge/-CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white) | [Repo](https://github.com/liqdmetal/cutlass-miner-release) |

### 🧪 Compilers, Languages & Verification

| Project | Description | Tech | Source |
|---|---|---|---|
| 🔬 **language-lab** | Reproducible compiler checks across Linux, Windows, and Android. Reduced a firelang miscompile (returned 8 instead of 2 on a Pixel 9 Pro), reported it upstream, and verified the fix. | ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white) | [Repo](https://github.com/liqdmetal/language-lab) |
| 🧫 **blood-probe** | Differential probes, upstream issue reports, and verified patches for the Blood language compiler. | ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white) | [Repo](https://github.com/liqdmetal/blood-probe) |

<div align="center">

<a href="https://github.com/liqdmetal/spore">
  <img src="https://github-stats-extended.vercel.app/api/pin/?username=liqdmetal&repo=spore&theme=tokyonight&hide_border=true" width="48%" />
</a>
<a href="https://github.com/liqdmetal/derohe-rs">
  <img src="https://github-stats-extended.vercel.app/api/pin/?username=liqdmetal&repo=derohe-rs&theme=tokyonight&hide_border=true" width="48%" />
</a>
<a href="https://github.com/liqdmetal/language-lab">
  <img src="https://github-stats-extended.vercel.app/api/pin/?username=liqdmetal&repo=language-lab&theme=tokyonight&hide_border=true" width="48%" />
</a>
<a href="https://github.com/liqdmetal/strata-3090-bench">
  <img src="https://github-stats-extended.vercel.app/api/pin/?username=liqdmetal&repo=strata-3090-bench&theme=tokyonight&hide_border=true" width="48%" />
</a>

</div>

---

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=soft&color=gradient&customColorList=20,24,25&height=70&section=header&text=Tech%20Stack&fontSize=28&fontColor=fff&fontAlignY=65&animation=fadeIn" width="100%" />
</div>

## 🛠️ Tech Stack

<div align="center">

<a href="https://skillicons.dev">
  <img src="https://skillicons.dev/icons?i=rust,go,python,c,cpp,bash,linux,docker,git,github,githubactions,postgres,sqlite&theme=dark&perline=7" />
</a>

<br><br>

**Languages**

![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)

**Systems & Tooling**

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

**Crypto & Privacy**

![Cryptography](https://img.shields.io/badge/Applied_Cryptography-9333EA?style=for-the-badge&logo=letsencrypt&logoColor=white)
![Post-Quantum](https://img.shields.io/badge/Post--Quantum_Research-0E7490?style=for-the-badge)
![DERO](https://img.shields.io/badge/DERO-111111?style=for-the-badge)

</div>

---

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=soft&color=gradient&customColorList=6,20,25&height=70&section=header&text=Research%20%26%20Write-ups&fontSize=28&fontColor=fff&fontAlignY=65&animation=fadeIn" width="100%" />
</div>

## 🔬 Research & Write-ups

<table>
<tr>
<td width="50%" valign="top">

### 🧬 Chitin — the PQ research family
**Two tracks, both labeled research.**
- **PQ-CT** — post-quantum confidential transactions (lattice commitments + ML-DSA-65) → [`chitin-pqct`](https://github.com/liqdmetal/chitin-pqct)
- **PQ-PoW** — code-based proof-of-work (bounded-weight syndrome decoding, golden vectors, attack audits) → [`pq-mining`](https://github.com/liqdmetal/pq-mining)

![Status](https://img.shields.io/badge/Status-Research-orange?style=flat-square)
![Deployed](https://img.shields.io/badge/Deployed-No-red?style=flat-square)

</td>
<td width="50%" valign="top">

### 📡 DERO incident & network notes
- **[dero-hf3-writeup](https://github.com/liqdmetal/dero-hf3-writeup)** — HF3 exploit incident analysis: double-execution, silent supply inflation, offline-verification gaps.
- **[DERO.STARGATE.DIAGRAMS](https://github.com/liqdmetal/DERO.STARGATE.DIAGRAMS)** — Stargate network diagrams, marked as a community draft until verified against primary sources.

![Draft](https://img.shields.io/badge/Diagrams-Draft-yellow?style=flat-square)

</td>
</tr>
</table>

---

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=soft&color=gradient&customColorList=11,24,20&height=70&section=header&text=What%20I%27m%20Building&fontSize=28&fontColor=fff&fontAlignY=65&animation=fadeIn" width="100%" />
</div>

## 🗺️ What I'm Building

```mermaid
graph TB
    A[🛠️ Current Work] --> B[🍄 Spore]
    A --> C[🦀 DERO Rust stack]
    A --> D[🔐 PQ research]
    A --> E[🤖 Local AI]

    B --> B1[Multi-chain private messaging]
    B --> B2[Rust peer transport]
    B --> B3[Atomic money + message]

    C --> C1[derohe-rs consensus core]
    C --> C2[Developer tooling]

    D --> D1[PQ confidential transactions]
    D --> D2[PQ proof-of-work labs]

    E --> E1[Consumer-GPU long context]
    E --> E2[Local serving toolkits]

    style A fill:#9333EA,color:#fff
    style B fill:#FF6B6B,color:#fff
    style C fill:#4ECDC4,color:#fff
    style D fill:#FFD93D,color:#000
    style E fill:#1A1B27,color:#fff
```

---

<details>
<summary><h2 style="display:inline;">📖 Forks & Upstream Study</h2></summary>

> Repositories forked to study, benchmark, or contribute upstream — not claimed as original work.

| Repo | Upstream | Why it's here |
|---|---|---|
| [Strata](https://github.com/liqdmetal/Strata) | [Niko1221/Strata](https://github.com/Niko1221/Strata) | Big models on consumer hardware — benchmarked in [`strata-3090-bench`](https://github.com/liqdmetal/strata-3090-bench) |
| [monerousd](https://github.com/liqdmetal/monerousd) | [casdevmonero/monerousd](https://github.com/casdevmonero/monerousd) | Post-quantum, private block-DAG payment network |
| [DMZ](https://github.com/liqdmetal/DMZ) | [NoahMoney/DMZ](https://github.com/NoahMoney/DMZ) | On-chain DEX / launchpad for DERO |
| [octavo](https://github.com/liqdmetal/octavo) | [Kromatikus/octavo](https://github.com/Kromatikus/octavo) | Experimental 1024-bit block cipher shaped like music |
| [blood](https://github.com/liqdmetal/blood) | [anomalyco/blood](https://github.com/anomalyco/blood) | Fast language — probed in [`blood-probe`](https://github.com/liqdmetal/blood-probe) |
| [derohe-improvements-by-liqdmetal](https://github.com/liqdmetal/derohe-improvements-by-liqdmetal) | [DEROFDN/derohe](https://github.com/DEROFDN/derohe) | Reference node used as oracle for `derohe-rs` |

</details>

---

<div align="center">

<img src="https://quotes-github-readme.vercel.app/api?type=horizontal&theme=tokyonight&border=true" alt="Dev Quote" width="70%" />

<br>

### 🌟 *"I like stuff that works well."*

<br>

### 🤝 Find me around

[![Website](https://img.shields.io/badge/liqdmetal.dev-111111?style=for-the-badge&logo=vercel&logoColor=white)](https://liqdmetal.dev/index.html)
[![GitHub](https://img.shields.io/badge/Follow-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/liqdmetal)
[![X](https://img.shields.io/badge/X-@liqdmetal__369-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/liqdmetal_369)
[![Buy Me a Coffee](https://img.shields.io/badge/Support-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/liqdmetal)

<br>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20,24,25&height=150&section=footer&text=Thanks%20for%20visiting!&fontSize=35&fontColor=fff&fontAlignY=75" />

**⭐️ From [liqdmetal](https://github.com/liqdmetal)**

<img src="https://komarev.com/ghpvc/?username=liqdmetal&label=Profile%20Views&color=9333EA&style=flat-square" />

</div>
