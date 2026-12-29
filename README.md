Computer Science Engineering student specializing in Cybersecurity, focused on defensive security and security operations.
I build security tools in Python:
- SIEM/SOAR engine: detects insider threats with a Random Forest model, explains each alert, and automates tiered responses with rollback.
- SSH log analyzer: parses auth logs and flags brute-force attempts and logins that follow repeated failures.
- Sentinel-Purge: secure file deletion following NIST SP 800-88, with a verifiable audit certificate.

I also build smaller side projects, such as a Java audio synthesizer and a Python ASCII art app.

---

## Projects

### [Hybrid Governed SIEM Platform](https://github.com/ibrasehr/hybrid-governed-siem)

An end-to-end security event pipeline pairing deterministic correlation rules with ML-assisted triage and reversible response actions.

<img src="assets/siem-platform.svg" width="100%" alt="Hybrid Governed SIEM Platform pipeline" />

**How it works:** Normalizes incoming host and network logs into a streaming correlation engine, scores anomalous sequences with a trained Random Forest classifier, routes high-confidence alerts to an analyst approval queue, and records every containment action in an immutable rollback ledger.

### [Sentinel Purge](https://github.com/ibrasehr/sentinel-purge)

A deterministic file and sector sanitization utility designed for verifiable multi-pass data destruction.

<img src="assets/sentinel-purge.svg" width="100%" alt="Sentinel Purge overwrite sweep" />

**How it works:** Streams fixed-size block buffers directly to disk with unbuffered I/O, executing alternating bit-pattern and cryptographic random overwrites before a final `0x00` verification pass and metadata unlink.

### [Visual Synth Sequencer](https://github.com/ibrasehr/visual-synth-sequencer)

A browser-based 16-step, 4-voice polyphonic step sequencer built with zero external audio libraries.

<img src="assets/synth-sequencer.svg" width="100%" alt="Visual Synth Sequencer 16-step grid" />

**How it works:** Schedules sine and square oscillators against the Web Audio API hardware clock using a lookahead timer, keeping step triggers sample-accurate at 120 BPM while decoupling UI playhead rendering onto `requestAnimationFrame`.

### [ASCII Art Studio](https://github.com/ibrasehr/ascii-art-studio)

A real-time image-to-ASCII converter rendered on a true-black canvas with live contrast, density, and character-ramp controls.

<img src="assets/ascii-studio.svg" width="100%" alt="ASCII Art Studio luminance canvas" />

**How it works:** Samples pixel luminance from an offscreen HTML5 Canvas buffer, maps normalized brightness values to a configurable monospace character ramp (`#`, `@`, `+`, `.`, `:`), and re-renders only changed cells when slider parameters update.

---

## What I work with

| Category | Stack |
| --- | --- |
| **Languages** | Python, TypeScript, C, Rust, Bash, SQL |
| **Security & Networking** | SIEM pipelines, log correlation, disk forensics, TLS/TCP, firewalling |
| **Data & ML** | scikit-learn, Random Forest, NumPy, pandas, feature engineering |
| **Tools** | Linux, Git, Docker, Web Audio API, HTML5 Canvas, SVG/CSS |

---

<sub>Every animation is hand-written SVG with CSS keyframes. They stop when reduce motion is on in your system settings.</sub>
