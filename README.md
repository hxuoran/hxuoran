# Hao Xu (徐浩)

**Assistant Professor** · Department of Communication Engineering, College of Electronic and Information Engineering, **Tongji University**  
Ph.D. in Electronics & Electrical Engineering, **University of Glasgow** · Member, IEEE

[![Lab Portal](https://img.shields.io/badge/Research%20Portal-tongji708a.github.io-003366)](https://tongji708a.github.io/)
[![6G OpenLab](https://img.shields.io/badge/O--RAN%20nGRG-6G%20OpenLab-0f766e)](https://lab.stdopen.com/)
[![ORCID](https://img.shields.io/badge/ORCID-0000--0001--7237--7905-a6ce39)](https://orcid.org/0000-0001-7237-7905)
[![Lab Org](https://img.shields.io/badge/GitHub%20Lab-%40Tongji708A-181717)](https://github.com/Tongji708A)

---

### Research & Engineering Focus

- **AI-Native 6G & Disaggregated O-RAN Systems**  
  Hardware-in-the-loop wireless and edge-AI experimentation on heterogeneous silicon (Intel Xeon 6 SoC Granite Rapids-D with AMX & vRAN Boost v2, NVIDIA Blackwell RTX 5090 `sm_120` Aerial cuPHY L1, and RISC-V RVV 1.0 SpacemiT K3), co-building the open **[nGRG 6G OpenLab](https://lab.stdopen.com/)** and **Agent Functional Splits (AFS)** for multi-agent RAN intelligence.
- **Mechanized Proof Engineering (`Lean 4` + `mathlib`)**  
  Machine-checked formalizations spanning high-dimensional convex geometry (*Weak Simplex Conjecture* equality cases and quantitative stability), hyper-simplex fractal network topology, jamming-resilient wireless consensus, and lattice / zero-knowledge cryptographic reductions.
- **Wireless Distributed Consensus & International Standardization**  
  Active Rapporteur, Co-Leader, and contributor across **O-RAN Alliance** (nGRG RS-02, WG11) and **ETSI** (ISG PDL GR 020 / GS 025 / GR 034, TC DATA).

---

### Flagship Open-Source Repositories

| Repository | Domain | Highlights |
|---|---|---|
| [**Tongji708A/profiling-ai-massive-multi-agent-systems-in-6g-oran**](https://github.com/Tongji708A/profiling-ai-massive-multi-agent-systems-in-6g-oran) | 6G O-RAN & Edge AI | Reference Python framework, trace replay, and 5G/vLLM testbed archive for **Agent Functional Splits (AFS)** |
| [**Tongji708A/aerial-cuphy-rtx5090**](https://github.com/Tongji708A/aerial-cuphy-rtx5090) | CUDA 5G NR L1 | Patches, scripts, and 208/208 L1 test-vector validation running **NVIDIA Aerial cuPHY** on consumer RTX 5090 (`sm_120`) |
| [**ab8266339/spacemit-k3-oai-l1**](https://github.com/ab8266339/spacemit-k3-oai-l1) | RISC-V 5G NR L1 | **OpenAirInterface 5G NR L1** on SpacemiT K3 (`RVV 1.0` VLEN-256 / VLEN-1024): DFT, front-end, `Zbc` CRC, and `libk3rt` |
| [**ab8266339/spacemit-k3-llama-enhancements**](https://github.com/ab8266339/spacemit-k3-llama-enhancements) | RISC-V Edge LLM | Reproducible `Qwen3.6-35B-A3B` MoE launch profiles and `SPACEMIT0` accelerator benchmarks (`2.4x` prefill throughput) |
| [**ab8266339/simplex-stability-lean**](https://github.com/ab8266339/simplex-stability-lean) | Convex Geometry · Lean 4 | Formal verification of explicit global Gaussian orthant bounds, spherical mean-width stability, and $O(\rho^6)$ shell expansion |
| [**Tongji708A/simplex-uniqueness-lean**](https://github.com/Tongji708A/simplex-uniqueness-lean) | Convex Geometry · Lean 4 | Machine-checked resolution of the equality cases of the Weak Simplex Conjecture (Mulgund Open Problem 8.1) |
| [**Tongji708A/hsfn-lean**](https://github.com/Tongji708A/hsfn-lean) | Network Theory · Lean 4 | Lean 4 + `mathlib` formalization of the combinatorial core of **Hyper-Simplex Fractal Networks (HSFN)** |
| [**ab8266339/Multijammer-raft**](https://github.com/ab8266339/Multijammer-raft) | Wireless Consensus · Lean 4 | Machine-checked proof supplement for *Raft-Based Wireless Blockchain Networks in the Presence of Multiple Malicious Jammers* (*IEEE WCL*) |

Full laboratory index (including our 23-repository Lean 4 cryptographic formalization corpus `verified-*`): **[github.com/Tongji708A](https://github.com/Tongji708A)** · **[tongji708a.github.io](https://tongji708a.github.io/)**

---

### Selected Upstream Contributions

- **[`duranta-project/openairinterface5g#1443`](https://github.com/duranta-project/openairinterface5g/pull/1443)** - *NR PHY*: Fixed a `40,272`-byte per-occasion `prach_buf` heap leak across expired, queue-full, and teardown PRACH queue paths; validated with zero steady-state heap drift on an Intel Xeon 6 SoC + vRAN Boost v2 live 5G NR O-DU.
- **[`duranta-project/openairinterface5g#1444`](https://github.com/duranta-project/openairinterface5g/pull/1444)** - *RFsimulator*: Eliminated `allocCirBuf()` circular-slot overwrite and orphaned level-triggered `epoll` spin across >16 client/probe cycles while preserving 0% live 5G NR packet loss.

---

### Contact

- **Email**: `hxu@tongji.edu.cn` · `Hao.Xu@ieee.org`
- **Lab & Testbed**: [Tongji708A Open Research Portal](https://tongji708a.github.io/) · [O-RAN nGRG OpenLab](https://lab.stdopen.com/)
