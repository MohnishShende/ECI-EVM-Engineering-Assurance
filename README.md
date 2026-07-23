# Engineering Assurance Assessment of the Election Commission of India Electronic Voting Machine Ecosystem

[![Version](https://img.shields.io/badge/version-v1.0.0-blue.svg)](../../releases)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-Published-success.svg)](.)

---

## Overview

This repository contains an independent engineering assurance assessment of the Election Commission of India (ECI) Electronic Voting Machine (EVM) ecosystem.

Rather than attempting to determine whether any election was compromised, this project evaluates the extent to which publicly available evidence supports official technical and procedural claims about the EVM ecosystem.

The assessment applies a structured engineering assurance methodology based on evidence extraction, claim normalization, traceability, and claim-level technical evaluation.

---

## Publication

**Paper**

**Engineering Assurance Assessment of the Election Commission of India Electronic Voting Machine Ecosystem**

**Author**

Mohnish Shende

**SSRN**

Submitted to the Social Science Research Network (SSRN).

Current Status: **Under Editorial Review**

Abstract Page:

https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7165059

The latest PDF is available in this repository until the SSRN publication process is complete.

---

## Repository Contents

This repository contains:

- Complete evidence register (~900 evidence entries)
- Claim Traceability Matrix
- Reviewer evaluations for all 33 claims
- Individual claim review packages
- Validation reports
- Reference register
- Supporting documentation
- SSRN paper

---

## Methodology

The assessment follows a structured engineering assurance workflow.

1. Official documents were reviewed.
2. Technical and procedural evidence was extracted.
3. Evidence was normalized into a structured evidence register.
4. Related evidence was consolidated into official claims.
5. Each claim underwent independent engineering evaluation.
6. Findings were validated using a controlled assurance framework.

The framework distinguishes:

- Official Claims
- Official Evidence
- Independent Technical Evidence
- Technical Analysis
- Assurance Findings

---

## Assurance Ratings

The repository uses four controlled ratings.

| Rating | Meaning |
|---------|---------|
| Supported | Public evidence supports the claim within its stated scope. |
| Partially Supported | Evidence supports only part of the claim or a narrower interpretation. |
| Not Independently Verifiable | Officially asserted but cannot be independently verified from public evidence. |
| Unsupported | Available evidence does not support the claim. |

---

## Final Results

Total evaluated claims:

**33**

| Rating | Count |
|---------|------:|
| Supported | 31 |
| Partially Supported | 1 |
| Editorial Inventory Claim | 1 |

---

## Scope

The assessment includes publicly available documentation concerning:

- EVM architecture
- Ballot Units
- Control Units
- VVPAT
- Operational procedures
- Chain of custody
- Governance
- Administrative controls
- Polling procedures
- Counting procedures
- Strong-room procedures
- Official manuals
- Technical documentation

---

## Out of Scope

This repository does **not** include:

- Source code review
- Firmware extraction
- Hardware teardown
- Manufacturing audit
- Supply-chain audit
- Penetration testing
- Statistical election audit
- Live election audit
- Legal opinion
- Political analysis

---

## Engineering Conclusion

The public record provides strong documentary support for an extensive architectural, procedural, governance, operational, and custody framework surrounding the ECI EVM ecosystem.

However, engineering assurance requires distinguishing documented design from independently verified implementation.

The available public evidence does not independently establish every implementation property relevant to high-assurance election technology, particularly regarding firmware provenance, manufacturing assurance, protocol transparency, EMS security, audit completeness, and statistical adequacy of VVPAT verification.

---

## Reproducibility

Every conclusion presented in the accompanying paper is traceable through:

Claim → Evidence Entry → Source Document → Page Reference → Reviewer Evaluation

The repository is intended to enable independent verification of every engineering conclusion.

---

## Citation

If you reference this work, please cite:

> Mohnish Shende. *Engineering Assurance Assessment of the Election Commission of India Electronic Voting Machine Ecosystem.* SSRN (under editorial review), 2026.

---

## License

This repository is released under the MIT License.

See the LICENSE file for details.

---

## Author

**Mohnish Shende**

Independent Researcher

GitHub:
https://github.com/MohnishShende

---

## Disclaimer

This repository is an independent engineering assurance assessment based exclusively on publicly available information.

It is not affiliated with or endorsed by the Election Commission of India or any governmental organization.

Nothing in this repository should be interpreted as evidence that any specific election was compromised.

The assessment evaluates publicly documented claims and identifies the extent to which those claims are supported by publicly available evidence.
