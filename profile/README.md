<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./logo-dark-mode.png">
  <source media="(prefers-color-scheme: light)" srcset="./logo-light-mode.png">
  <img alt="Syntactic" src="./logo-light-mode.png" width="600">
</picture>

**Artificial intelligence without borders or hardware barriers.**

Open-weight coding models built to run locally on consumer hardware via llama.cpp and Ollama.

[Hugging Face](https://huggingface.co/syntactic-ai) &nbsp;·&nbsp; [X](https://x.com/syntactic_ai) &nbsp;·&nbsp; [TikTok](https://www.tiktok.com/@syntactic_ai)

</div>

---

### Focus

Code that does not compile costs time before it can even be tested. We work on one narrow, measurable problem: **first-try compilation** in C, C++20 and Go, for models small enough to run on your own computer.

### How we work

- **We test what people run.** Models are evaluated as 4-bit GGUF files in llama.cpp, the same format we intend to release.
- **We set the bar first.** Release criteria are fixed before training. If a model does not meet them, we do not publish it.
- **We check for regressions.** Compiling more often is not enough: a release must also hold up on Aider Polyglot and on CWEval for code security.

### In development

| | **Rigel Kaon** |
| :--- | :--- |
| **Base** | 35B mixture-of-experts, 3B active |
| **Format** | GGUF, 4-bit (`UD-IQ4_XS`) |
| **Languages** | C, C++20, Go |
| **License** | Apache 2.0 |
| **Target** | January 2027, only if it meets the release criteria |

No weights or results have been published yet. When they are, they will appear on [Hugging Face](https://huggingface.co/syntactic-ai).
