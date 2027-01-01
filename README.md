<p align="center">
  <img src="assets/banner.svg" alt="Awesome AI Artifact Security Scanning Banner" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# Awesome AI Artifact Security Scanning

## 🛡️ Best AI Model Security Scanning, MLSecOps & AI-BOM Tools (2027)

**Curated List of SaaS Platforms & Open-Source GitHub Projects for AI Supply-Chain Integrity**  
*Focused on AI Model Serialization Scanning, Pickle Deserialization Defense, AI-BOMs & Cryptographic Artifact Verification*  
**Last updated: January 2027**

This repository tracks the leading **enterprise SaaS platforms** and **open-source GitHub projects** for **AI Artifact Security Scanning** and **MLSecOps**. These tools inspect machine learning model weights, serialized files (Pickle, PyTorch, TensorFlow, Keras, ONNX, GGUF, SafeTensors), training datasets, MCP servers, and agent skills for embedded malware, arbitrary code execution payloads, backdoors, and AI supply-chain vulnerabilities before production deployment.



**Examples** include JFrog AI Asset Scanning, Protect AI Guardian, HiddenLayer, Lakera, Snyk AI, Robust Intelligence, Wiz AI-SPM, Cranium, Mindgard, and Virtue AI (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, offline static model scanning, pickle bytecode decompilation, cryptographic model signing, and AI Bill of Materials (AI-BOM) generation — ideal for MLSecOps engineers, AppSec teams, and AI developers securing model registries and CI/CD pipelines.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)



## 📊 Sector Overview & Market Dynamics

The global AI security and artifact supply-chain scanning market is estimated at **$4B–$6B+** and is expanding rapidly as enterprises deploy serialized ML models, MCP servers, and agentic workflows into production. The sector is **moderately fragmented with accelerating consolidation**, as major cloud and cybersecurity incumbents (Cisco, Google, Palo Alto Networks, Check Point, and Fortinet) acquire specialized startups while independent vendors compete on format coverage, AI-BOM compliance, and runtime integration.

## ☁️ SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Robust Intelligence (Cisco)](https://robustintelligence.com)** | Automated AI validation and security testing platform that scans models and datasets for integrity flaws, backdoors, and adversarial vulnerabilities prior to production release. | ~$1,800/mo est. (Cisco AI Defense) | Explorer Edition / sales-led PoC | $530B+ market cap / $63.3B rev (Cisco; $400M acq.) |
| **[Wiz AI-SPM](https://wiz.io)** | Cloud-native AI Security Posture Management discovering model artifacts, training datasets, and shadow AI pipelines across cloud environments while mapping toxic permission paths. | $2,000+/mo est. ($24,000+/yr for ~100 workloads) | Sales-led PoC / demo only (no public free tier) | $32B acquisition (Google) / $1B+ ARR |
| **[JFrog AI Asset Scanning](https://jfrog.com/ai-security/)** | Enterprise software and AI supply-chain scanner combining deterministic Xray inspection and semantic scanning to vet ML models, MCP servers, agent skills, and plugins inside Artifactory. | $150/mo (Pro) / $950+/mo (Enterprise X) | Free OSS/CE self-hosted (Xray excluded); 14-day cloud trial | $13B+ market cap / $530M+ TTM rev |
| **[Snyk AI (Snyk Studio & AI-SPM)](https://snyk.io)** | Developer-first security platform providing AI Bill of Materials (AI-BOM), dependency vulnerability scanning, and automated remediation across AI codebases and model workflows. | $25/dev/mo (Team, 5-dev min) | Free forever: up to 5 projects, 100 SAST & 200 SCA tests/mo | $7.4B valuation / $326M est. ARR |
| **[HiddenLayer Model Scanner](https://www.hiddenlayer.com/)** | AI supply-chain security module that statically inspects third-party and proprietary model files across 30+ frameworks for embedded malware, serialization exploits, and backdoors without executing them. | ~$2,000/mo est. (Enterprise) | Sales-led PoC / introductory evaluation | $500M–$1B est. valuation / ~$34.9M est. rev |
| **[Protect AI Guardian](https://protectai.com)** | Enterprise model scanning and AI supply-chain security product supporting 35+ model formats, behavioral backdoor detection, AI-BOM generation, and registry gating across SageMaker, Databricks, and Hugging Face. | ~$1,500/mo est. (Prisma AIRS credits) | Free open-source ModelScan CLI; enterprise via sales-led PoC | $400M valuation (acq. by Palo Alto Networks) |
| **[Lakera](https://lakera.ai)** | Real-time AI security platform protecting AI applications and model pipelines against adversarial inputs, prompt injections, and data leakage. | ~$500/mo est. (Enterprise) | Community Plan: 10,000 requests/mo, API & dashboard access | $100M–$250M est. valuation / ~$7.6M est. ARR (acq. by Check Point) |
| **[Cranium AI](https://cranium.ai/)** | AI security and governance platform that scans code and repositories to generate CycloneDX/SPDX AI-BOMs, inspects model artifacts, and maps compliance to the EU AI Act and NIST AI RMF. | ~$1,500/mo est. (Enterprise) | Sales-led demo / PoC (no self-serve free tier) | $100M–$250M est. valuation / $7.3M est. ARR |
| **[Mindgard](https://mindgard.ai/)** | Continuous attack-led AI security platform combining artifact/surface reconnaissance with automated red teaming across Hugging Face models, containers, and agentic pipelines. | $1,000+/mo (Enterprise) | Free open-source CLI for single-model testing | $100M–$250M est. valuation / ~$2.4M est. rev |
| **[Virtue AI](https://virtueai.com)** | Enterprise AI safety and security suite delivering automated vulnerability scanning, adversarial stress-testing, and compliance verification for foundation models and AI deployments. | ~$1,500/mo est. (Fortinet Enterprise) | Sales-led enterprise PoC (no self-serve free tier) | $30M+ funding (acq. by Fortinet) / ~$2.6M est. rev |





## 🔓 Open-Source GitHub Projects

- **[Trivy (Aqua Security)](https://github.com/aquasecurity/trivy)** [![GitHub stars](https://img.shields.io/github/stars/aquasecurity/trivy?style=social&color=white)](https://github.com/aquasecurity/trivy/stargazers)  
  Comprehensive open-source security scanner for ML container images, Python dependencies, and CycloneDX/SPDX AI-BOM manifests in CI/CD pipelines.

- **[NVIDIA garak](https://github.com/NVIDIA/garak)** [![GitHub stars](https://img.shields.io/github/stars/NVIDIA/garak?style=social&color=white)](https://github.com/NVIDIA/garak/stargazers)  
  Open-source LLM vulnerability scanner and probing framework used to test model artifacts for jailbreaks, data extraction, and safety regressions before deployment.

- **[Syft (Anchore)](https://github.com/anchore/syft)** [![GitHub stars](https://img.shields.io/github/stars/anchore/syft?style=social&color=white)](https://github.com/anchore/syft/stargazers)  
  Open-source CLI and library for generating Software and AI Bills of Materials (SBOM/AI-BOM) from container images, filesystems, and ML dependency manifests.

- **[Tencent AI-Infra-Guard](https://github.com/Tencent/AI-Infra-Guard)** [![GitHub stars](https://img.shields.io/github/stars/Tencent/AI-Infra-Guard?style=social&color=white)](https://github.com/Tencent/AI-Infra-Guard/stargazers)  
  Full-stack open-source AI security scanner covering model artifact red-teaming, MCP server auditing, and AI infrastructure misconfiguration checks.

- **[Adversarial Robustness Toolbox (ART)](https://github.com/Trusted-AI/adversarial-robustness-toolbox)** [![GitHub stars](https://img.shields.io/github/stars/Trusted-AI/adversarial-robustness-toolbox?style=social&color=white)](https://github.com/Trusted-AI/adversarial-robustness-toolbox/stargazers)  
  Python library for evaluating ML model artifacts against poisoning, evasion, extraction, and inference attacks.

- **[Giskard](https://github.com/Giskard-AI/giskard)** [![GitHub stars](https://img.shields.io/github/stars/Giskard-AI/giskard?style=social&color=white)](https://github.com/Giskard-AI/giskard/stargazers)  
  Open-source testing and vulnerability scanning framework that audits ML and LLM artifacts for backdoors, data leakage, hallucinations, and robustness flaws.

- **[Hugging Face SafeTensors](https://github.com/huggingface/safetensors)** [![GitHub stars](https://img.shields.io/github/stars/huggingface/safetensors?style=social&color=white)](https://github.com/huggingface/safetensors/stargazers)  
  Zero-copy, memory-mapped tensor storage format designed to eliminate arbitrary code execution risks inherent in pickle-based model serialization.

- **[Counterfit (Microsoft)](https://github.com/Azure/counterfit)** [![GitHub stars](https://img.shields.io/github/stars/Azure/counterfit?style=social&color=white)](https://github.com/Azure/counterfit/stargazers)  
  Command-line tool and automation framework for assessing the adversarial security of ML model endpoints and artifacts.

- **[Protect AI ModelScan](https://github.com/protectai/modelscan)** [![GitHub stars](https://img.shields.io/github/stars/protectai/modelscan?style=social&color=white)](https://github.com/protectai/modelscan/stargazers)  
  Open-source model serialization scanner that statically inspects PyTorch, TensorFlow, Keras, and Pickle files for unsafe operations and arbitrary code execution exploits.

- **[Trail of Bits Fickling](https://github.com/trailofbits/fickling)** [![GitHub stars](https://img.shields.io/github/stars/trailofbits/fickling?style=social&color=white)](https://github.com/trailofbits/fickling/stargazers)  
  Python pickle bytecode decompiler, static analyzer, and runtime hook utility built to detect malicious payloads and enforce safe allowlists when loading ML models.

- **[Picklescan](https://github.com/mmaitre314/picklescan)** [![GitHub stars](https://img.shields.io/github/stars/mmaitre314/picklescan?style=social&color=white)](https://github.com/mmaitre314/picklescan/stargazers)  
  Lightweight open-source security scanner used on Hugging Face Hub to inspect Python pickle archives and PyTorch checkpoints for dangerous imports and globals.

- **[Sigstore Model Transparency](https://github.com/sigstore/model-transparency)** [![GitHub stars](https://img.shields.io/github/stars/sigstore/model-transparency?style=social&color=white)](https://github.com/sigstore/model-transparency/stargazers)  
  Open-source cryptographic signing and verification toolkit for AI/ML models ensuring artifact provenance, integrity, and tamper detection across registries.

- **[Promptfoo ModelAudit](https://github.com/promptfoo/modelaudit)** [![GitHub stars](https://img.shields.io/github/stars/promptfoo/modelaudit?style=social&color=white)](https://github.com/promptfoo/modelaudit/stargazers)  
  Offline static security scanner supporting 40+ AI/ML formats—including Pickle, PyTorch, SafeTensors, ONNX, TensorFlow, Keras, and GGUF—with SARIF/JSON output for CI/CD gating.



**Frameworks for building custom systems**: Combine **SafeTensors** (format policy) with **Promptfoo ModelAudit** + **Protect AI ModelScan** (multi-scanner static inspection), **Sigstore Model Transparency** (cryptographic signing), and **Syft** (AI-BOM generation) for defense-in-depth AI artifact security.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- Static artifact scanners detect known deserialization exploits and unsafe opcodes, but organizations should still prefer safe formats like **SafeTensors**, verify cryptographic signatures, and load untrusted models inside isolated sandboxes.

- Self-hosted open-source solutions require continuous rule updates and CI/CD policy enforcement.



---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-AI-Artifact-Security-Scanning&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-AI-Artifact-Security-Scanning&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome AI Artifact Security Scanning**! If you found this curated list helpful, please consider **starring, forking, and sharing** the repository with your MLSecOps and AppSec peers.

[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-pink?style=for-the-badge&logo=github)](https://github.com/sponsors/ishandutta2007) — [Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)

---

**Made for MLSecOps engineers, AppSec teams, AI architects, and open-source builders.**  

Let's make AI model supply chains and artifacts more transparent, verifiable, and secure.
