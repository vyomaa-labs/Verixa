# Verixa 🔧
> An open-source LLM built for hardware engineers — 
> generates production-ready RTL, UVM testbenches, 
> and SystemC models for any protocol.

**By [Vyomaa Labs](https://github.com/vyomaa-labs)**

[![Status](https://img.shields.io/badge/Status-Active%20Development-green)]()
[![License](https://img.shields.io/badge/License-Apache%202.0-blue)]()
[![HuggingFace](https://img.shields.io/badge/HuggingFace-vyomaa--labs-FFD21E)](https://huggingface.co/vyomaa-labs)

---

## What is Verixa?

Verixa is an open-source large language model fine-tuned 
specifically for hardware description languages. It is 
designed to assist chip design engineers in writing 
production-grade RTL and verification code — the kind 
that can go into real fabrication flows.

Commercial AI tools for EDA cost hundreds of thousands 
of dollars. Verixa is built to change that.

---

## Capabilities

- ✅ Verilog / SystemVerilog RTL generation
- ✅ UVM testbench architecture (agents, sequencers,
     drivers, monitors, scoreboards, coverage)
- ✅ SystemC TLM modeling
- ✅ Protocol implementations (AXI4, APB, PCIe, USB, Ethernet)
- ✅ Lint-clean, synthesis-ready code output
- ✅ Verification IP generation for production flows

---

## Supported Protocols

| Protocol | RTL | UVM TB |
|---|---|---|
| AXI4 | ✅ | ✅ |
| APB | ✅ | ✅ |
| PCIe Gen4 | ✅ | ✅ |
| USB 3.0 | ✅ | ✅ |
| Ethernet | ✅ | ✅ |

---

## Model Stack

| Component | Detail |
|---|---|
| Base Model | Qwen2.5-Coder-32B |
| Training | SFT → GRPO |
| Framework | Hugging Face + ml-intern |
| Evaluation | VerilogEval + Verixa-Eval (custom) |

---

## Roadmap

| Phase | Goal | Status |
|---|---|---|
| Phase 0 | Dataset collection and curation | 🔄 In Progress |
| Phase 1 | 7B baseline fine-tuning (SFT) | ⏳ Pending |
| Phase 2 | GRPO alignment | ⏳ Pending |
| Phase 3 | 30B scale-up | ⏳ Pending |
| Phase 4 | Public release on HF Hub | ⏳ Pending |
| Phase 5 | arXiv paper + benchmark release | ⏳ Pending |

---

## Repository Structure
verixa/
├── dataset/          # Data collection and curation scripts
├── training/         # Fine-tuning configs and scripts
├── evaluation/       # Benchmark and eval scripts
├── examples/         # Sample RTL and UVM outputs
└── docs/             # Technical documentation

---

## Why Verixa?

India produces over 20% of the world's chip design 
engineers. Open-source AI tooling for RTL and 
verification is completely missing for this community.

Verixa is built to fix that — free, open, and 
production-grade from day one.

---

## Contributing

Contributions are welcome — especially:
- RTL and UVM dataset contributions
- Domain expert validation (RTL/verification engineers)
- Evaluation benchmark design
- Protocol-specific test cases

---

## License

Apache 2.0 — fully open source, free to use commercially

---

## Part of Vyomaa Labs

Verixa is the first project under 
[Vyomaa Labs](https://github.com/vyomaa-labs) — 
an open-source AI research studio building tools 
for engineers, students, and researchers.

---

*Built with ❤️ in India 🇮🇳*
