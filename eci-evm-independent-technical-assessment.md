# Independent Technical Assessment: Election Commission of India Electronic Voting Machine (EVM) System

## Preliminary Independent Technical Review

Version: 0.1 (Working Draft)

Prepared as an independent engineering assessment based upon publicly available documentation.

---

## Document Control

### Document Status

This document is a technical assessment.

It is **not** an Election Commission publication.

It is **not** a legal opinion.

It is **not** an allegation of wrongdoing.

Its objective is to evaluate whether publicly available evidence adequately supports the technical security claims made regarding the Electronic Voting Machine (EVM) system used by the Election Commission of India.

---

### Revision History

**Table FM-1: Revision History**

| Version | Date | Description |
|----------|------|-------------|
| 0.1 | Working Draft | Initial assessment |

---

### Distribution

This document is intended for:

- Computer Security Professionals
- Digital Forensic Examiners
- Embedded Systems Engineers
- Election Technology Researchers
- Auditors
- Legal Review Teams
- Public Policy Analysts

---

## Table of Contents

TODO(TOC): Generate after final section numbering is locked.

---

## List of Figures

TODO(LIST-OF-FIGURES): Populate after all diagrams are numbered and captioned.

---

## List of Tables

TODO(LIST-OF-TABLES): Populate after all tables are numbered and captioned.

---

## Glossary

TODO(GLOSSARY): Define report-specific terms, including operational assurance, technical assurance, independent verifiability, Root of Trust, dynamic coding, and digital forensic recoverability.

---

## Acronyms

TODO(ACRONYMS): Define all acronyms used in the report, including ECI, EVM, BU, CU, VVPAT, BEL, ECIL, IIIDEM, SLU, EMS, FLC, OTP, PCB, RTC, RoT, HSM, TPM, CRC, BoM, and CCTV.

---

## Executive Summary

The Election Commission of India (ECI) has developed one of the largest electronic voting infrastructures in the world. The current ecosystem comprises Electronic Voting Machines (EVMs), Voter Verifiable Paper Audit Trail (VVPAT) units, operational procedures, administrative safeguards, legal frameworks, manufacturing controls, and election-specific protocols.

Publicly available documentation published by the Election Commission, Bharat Electronics Limited (BEL), Electronics Corporation of India Limited (ECIL), and associated training institutions provides substantial information regarding operational procedures, logistics, storage, transportation, commissioning, polling operations, counting procedures, and administrative controls.

The documentation demonstrates that significant emphasis has been placed upon:

- Physical security
- Chain of custody
- Administrative supervision
- Multi-stage testing
- Randomization procedures
- Observer participation
- Procedural documentation
- VVPAT integration

These controls constitute an extensive operational security framework.

However, the publicly available documentation provides substantially less technical detail concerning the internal operation of the embedded system itself.

Specifically, the reviewed documentation provides limited publicly verifiable information regarding:

- Firmware architecture
- Internal software design
- Memory organization
- Cryptographic mechanisms
- Vote recording format
- Integrity verification mechanisms
- Hardware trust model
- Secure boot architecture
- Digital forensic acquisition
- Independent reproducibility

Consequently, this assessment distinguishes between:

1. Operational assurance; and

2. Technical assurance.

Operational assurance is extensively documented.

Technical assurance is considerably less transparent.

This distinction forms the primary focus of the present assessment.

---

## Volume I: Assessment Basis

### 1.1 Objectives

The objectives of this assessment are:

1. Identify every explicit technical security claim published by the Election Commission of India.

2. Identify supporting evidence presented by the Election Commission.

3. Compare official claims against publicly available engineering evidence.

4. Evaluate whether the published evidence is independently reproducible.

5. Identify areas where technical assurance depends primarily upon institutional trust rather than publicly verifiable implementation evidence.

6. Identify evidence gaps requiring additional disclosure before independent technical verification can be considered complete.

---

### 1.2 Scope

The assessment considers the following publicly available material.

#### 1.2.1 Official Documentation

- Election Commission of India Manuals
- EVM–VVPAT Manuals
- IIIDEM Training Material
- BEL User Manuals
- BEL Technical Documentation
- ECIL Technical Documentation
- Status Papers published by the Election Commission

#### 1.2.2 Independent Technical Literature

- Peer-reviewed academic publications
- Reverse engineering studies
- Public engineering analysis
- Embedded systems security literature
- Digital forensic methodology

TODO(CITATION): Replace source-category bullets with exact source titles, publication dates, URLs or repository locations, access dates, and page numbers where applicable.

---

### 1.3 Out of Scope

This assessment does not include:

- Inspection of production EVM hardware
- Source code review
- Firmware extraction
- Hardware penetration testing
- Supply chain inspection
- Factory inspection
- Chip decapsulation
- Electrical signal analysis
- Laboratory validation

Accordingly, conclusions are necessarily limited to information presently available within the public domain.

---

### 1.4 Assessment Philosophy

Throughout this document, no assumption shall be made regarding either:

- the correctness of official claims; or
- the existence of compromise.

Instead, every claim will be evaluated using the following question:

> Does sufficient publicly available technical evidence exist to allow an independent engineering team to reproduce, verify, or falsify the claim?

Where sufficient evidence exists, the claim may be considered independently verifiable.

Where evidence is incomplete, the assessment will identify the specific technical artifacts necessary to permit verification.

The absence of publicly available evidence shall **not** be interpreted as evidence of insecurity.

Similarly, the existence of procedural safeguards shall **not** automatically establish technical assurance.

---

### 1.5 Evaluation Framework

Each technical claim will be evaluated against the following criteria.

#### 1.5.1 Criterion 1: Technical Completeness

Does the documentation sufficiently explain the implementation?

Examples include:

- hardware architecture
- software architecture
- communication protocols
- storage mechanisms

---

#### 1.5.2 Criterion 2: Independent Verifiability

Can an independent laboratory reproduce the claim without privileged access?

---

#### 1.5.3 Criterion 3: Transparency

Has sufficient implementation detail been disclosed for independent evaluation?

---

#### 1.5.4 Criterion 4: Cryptographic Assurance

Where cryptographic protection is claimed:

- algorithm
- key management
- authentication
- integrity mechanisms
- protocol specification

must be available for evaluation.

---

#### 1.5.5 Criterion 5: Digital Forensic Recoverability

Can an independent forensic examiner determine:

- what data changed,
- when it changed,
- how it changed,
- whether it changed legitimately,
- and whether the changes remain verifiable after the election?

---

#### 1.5.6 Criterion 6: Threat Model Coverage

Which attacker capabilities does the claim actually address?

Examples include:

- Remote attacker
- Polling official
- Warehouse insider
- Manufacturer
- Supply chain compromise
- Maintenance personnel
- Hardware replacement
- Physical access

---

#### 1.5.7 Criterion 7: Residual Risk

After accepting the official claim as technically accurate, what attack surfaces remain?

Residual risk is not evidence of compromise.

Residual risk identifies security assumptions that continue to exist.

---

### 1.6 Rating Scale

Throughout this assessment, findings will use the following terminology.

**Table 1-1: Rating Scale**

| Rating | Definition |
|----------|------------|
| Supported | Public technical evidence adequately supports the claim within its stated scope. |
| Partially Supported | The claim is technically accurate but incomplete, conditional, or narrower than implied. |
| Not Independently Verifiable | Public documentation does not provide sufficient information for independent evaluation. |
| Unsupported | The conclusion asserted is stronger than the available technical evidence. |

---

### 1.7 Important Distinction

One of the recurring themes throughout this assessment is the distinction between **implementation** and **assurance**.

An implementation may be entirely correct.

However, if the implementation cannot be independently evaluated, assurance depends primarily upon institutional trust.

The purpose of this assessment is therefore not to determine whether the implementation is correct.

Rather, it is to determine whether sufficient evidence has been published to permit an independent evaluator to reach the same conclusion.

---

### 1.8 Methodological Conclusion

This assessment is limited to public evidence and evaluates whether claims can be independently verified from that evidence. It does not infer insecurity from unavailable evidence and does not treat procedural safeguards as substitutes for implementation-level technical assurance.

## Volume II: System Architecture and Trust Model

---

### 2. Introduction

A security assessment cannot begin by asking whether a system is secure.

It must first determine **what the system actually is**.

Much of the public debate surrounding Indian Electronic Voting Machines (EVMs) focuses on isolated components or individual security claims without first establishing the overall system architecture. Security, however, is a property of the entire system rather than any single device.

Accordingly, this chapter establishes the architectural baseline upon which subsequent assessments are based.

---

### 2.1 System Overview

The Election Commission of India (ECI) defines the electronic voting system as an integrated election platform comprising multiple hardware devices, administrative procedures, legal controls, logistics, personnel, and verification mechanisms.

The primary hardware components are:

- Ballot Unit (BU)
- Control Unit (CU)
- Voter Verifiable Paper Audit Trail (VVPAT)

These components operate together throughout the election lifecycle.

The EVM should therefore not be considered a single machine.

It is more accurately described as a distributed embedded system consisting of multiple trusted devices operating under administrative control.

---

### 2.2 High-Level Architecture

**Figure 2-1: High-Level EVM System Architecture**

```
                    Election Commission

                            │

              Technical Expert Committee

                            │

                 BEL / ECIL Manufacturing

                            │

               First Level Checking (FLC)

                            │

                    Randomization Stage I

                            │

                 Candidate Configuration

                            │

                    Randomization Stage II

                            │

                   Distribution to Polling Stations

                            │

                ┌────────────────────────────┐
                │                            │
                │      Polling Station       │
                │                            │
                │   Ballot Unit (BU)         │
                │          │                 │
                │          │                 │
                │      VVPAT Unit            │
                │          │                 │
                │          │                 │
                │    Control Unit (CU)       │
                │                            │
                └────────────────────────────┘

                            │

                     Sealed Transport

                            │

                       Strong Room

                            │

                    Counting Centre

                            │

                    Result Declaration
```

---

### 2.3 Primary System Components

#### Ballot Unit (BU)

The Ballot Unit is the interface through which the voter records their choice.

Its primary responsibilities include:

- displaying candidate names
- displaying party symbols
- receiving button input
- transmitting the selected candidate information to downstream components

The Ballot Unit performs no vote counting.

It does not declare results.

It acts solely as the voter-facing input device.

---

#### Control Unit (CU)

The Control Unit represents the operational core of the EVM.

Official documentation assigns the following responsibilities to the CU:

- enabling voting
- controlling polling
- accepting vote information
- storing votes
- closing the poll
- producing vote totals
- displaying results

The Control Unit therefore becomes the principal trusted computing element within the architecture.

Any assessment of election integrity must therefore evaluate:

- how votes enter the CU
- how votes are represented internally
- how votes are stored
- how votes are retrieved
- how votes are authenticated

The reviewed public documentation provides only limited technical information concerning these internal processes.

---

#### VVPAT

The Voter Verifiable Paper Audit Trail provides a physical paper representation of the selected candidate.

After a vote is cast:

1. the selected candidate information is received,
2. a paper slip is printed,
3. the voter observes the slip,
4. the slip is deposited into a sealed compartment.

The VVPAT provides an observable physical record.

However, the documentation reviewed does not publicly establish the precise relationship between:

- the electronic state stored within the Control Unit; and
- the printed paper record.

This distinction is examined later in this report.

---

### 2.4 Supporting Components

The EVM ecosystem includes several additional elements beyond the three principal hardware devices.

These include:

- Symbol Loading Units (SLU)
- Candidate setting procedures
- Ballot paper generation
- Randomization software
- Election Management System (EMS)
- Strong room storage
- Transportation procedures
- Counting infrastructure

These components introduce additional trust relationships into the overall system.

---

### 2.5 Election Lifecycle

The reviewed documentation describes the election process as a sequence of operational phases.

These phases are summarised below.

#### Phase 1: Manufacturing

Hardware is manufactured by authorized public-sector manufacturers.

Key assumptions introduced:

- hardware authenticity
- firmware authenticity
- manufacturing integrity

These assumptions cannot be independently verified from publicly available documentation.

---

#### Phase 2: First Level Checking (FLC)

Machines undergo inspection.

Official objectives include:

- hardware inspection
- functionality verification
- replacement of defective units
- sealing
- observer participation

FLC primarily verifies operational readiness.

It is not described as a forensic hardware validation process.

---

#### Phase 3: Candidate Configuration

Candidate names and symbols are configured.

This introduces election-specific information into the system.

Trust assumptions include:

- configuration correctness
- procedural compliance
- authorized access

---

#### Phase 4: Randomization

Machines are randomly allocated.

The stated objective is to prevent prior knowledge of machine assignment.

Randomization increases operational uncertainty for a potential attacker.

However, it does not independently validate machine integrity.

---

#### Phase 5: Polling

The polling process consists of repeated cycles:

Polling Officer authorises vote

↓

Control Unit enables voting

↓

Voter presses button

↓

Ballot Unit transmits selection

↓

Control Unit records vote

↓

VVPAT prints paper slip

↓

Paper deposited

↓

Ready for next voter

Each stage represents a separate trust boundary.

---

#### Phase 6: Storage

Following polling:

- machines are sealed
- transported
- stored
- guarded

Administrative controls dominate this phase.

---

#### Phase 7: Counting

During counting:

Control Unit displays stored totals.

Selected VVPAT slips may also be counted according to applicable procedures.

---

### 2.6 Trust Boundaries

One of the most important observations from a security perspective is that trust is transferred repeatedly throughout the election lifecycle.

Examples include:

Manufacturer

↓

Election Commission

↓

District Administration

↓

Returning Officer

↓

Polling Staff

↓

Counting Officials

↓

Final Result

Every transfer introduces assumptions.

A secure system seeks to minimize assumptions or independently verify them.

---

### 2.7 Trust Assumptions

The reviewed documentation implicitly depends upon several trust topics.

These include:

- Manufacturers produce authentic hardware.
- Firmware programmed into One-Time Programmable (OTP) devices is correct.
- Hardware remains unchanged after manufacture.
- Transportation procedures are correctly followed.
- Storage procedures prevent unauthorized access.
- Election officials follow prescribed procedures.
- Observers detect procedural irregularities.
- The Control Unit correctly records every authorized vote.
- The Control Unit reports stored votes accurately.
- The VVPAT correctly represents the electronically recorded vote.

These topics vary in the degree to which they are independently verifiable. The formal trust-assumption register begins in Volume IV.

---

### 2.8 Initial Observations

Several characteristics emerge from the reviewed documentation.

1. The overall election system relies heavily upon administrative controls.

2. Physical security receives substantially greater documentation than software assurance.

3. Operational procedures are extensively documented.

4. Internal embedded-system behavior is comparatively opaque.

5. Independent verification becomes progressively more difficult once analysis moves beyond externally observable behavior.

These observations do not indicate insecurity.

Rather, they identify the areas requiring the greatest technical scrutiny.

---

### 2.9 Auditor's Opinion

The architectural design presented in official documentation demonstrates careful consideration of operational security, administrative oversight, and election logistics.

The system is intentionally structured to reduce exposure to conventional network-based attacks through physical isolation and procedural controls.

However, the architecture also centralizes critical trust within a relatively small number of embedded components—particularly the Control Unit—whose internal operation is not fully described in publicly available technical documentation.

Consequently, the security of the overall system depends not only on the documented operational procedures but also on assumptions regarding the correctness and integrity of hardware and firmware that cannot presently be independently evaluated using public information alone.

This architectural trust concentration will be examined in subsequent sections concerning firmware assurance, vote recording, communication protocols, and digital forensic verifiability.

## Volume III: Hardware Architecture Assessment

---

### 3. Introduction

The hardware architecture constitutes the Root of Trust (RoT) for the Electronic Voting Machine (EVM) system. Every subsequent security property—including vote recording, vote storage, vote counting, and result generation—depends upon the correctness and integrity of the underlying hardware.

Accordingly, this chapter evaluates the publicly documented hardware architecture of the EVM and identifies the extent to which its security properties can be independently verified.

This chapter intentionally excludes firmware and software analysis, which are addressed in subsequent sections.

---

### 3.1 Audit Objective

This chapter seeks to answer the following questions:

- What hardware components comprise the EVM system?
- Which components are security-critical?
- Which hardware trust assumptions are explicitly documented?
- Which assumptions require institutional trust?
- Which assumptions are independently verifiable?
- What attack surface remains after all documented controls are applied?

---

### 3.2 Hardware Inventory

Based upon the reviewed documentation, the EVM ecosystem consists primarily of the following hardware components.

**Table 3-1: Hardware Inventory**

| Component | Function | Security Critical |
|------------|----------|------------------|
| Ballot Unit (BU) | Voter interface | Yes |
| Control Unit (CU) | Vote recording and counting | Critical |
| VVPAT | Paper verification | Critical |
| Interconnecting Cable | Data transmission | Yes |
| Symbol Loading Unit (SLU) | Symbol programming | Yes |
| Battery Pack | Power | No |
| Printer Assembly | Paper generation | Yes |
| RTC Module | Time functions | Moderate |
| Memory Devices | Vote storage | Critical |
| Microcontroller(s) | System execution | Critical |

Observation

The Control Unit remains the single most security-sensitive component within the entire architecture.

Any successful compromise of the Control Unit could potentially affect:

- vote recording
- vote storage
- vote counting
- result presentation

---

### 3.3 Root of Trust

Every secure embedded system begins with a Root of Trust.

The reviewed documentation implicitly defines the following hardware Root of Trust:

Manufacturer

↓

PCB Assembly

↓

Microcontroller

↓

OTP Firmware

↓

Operational Logic

↓

Vote Recording

↓

Election Result

The integrity of every subsequent operation depends upon the integrity of the earlier stages.

This dependency chain is not unique to EVMs; it is common to secure embedded systems, smart cards, payment terminals, and hardware security modules (HSMs).

---

### 3.4 Hardware Trust Model

The public documentation assumes that the following statements are true.

HT-01

The PCB installed inside every EVM is authentic.

HT-02

Every integrated circuit installed during manufacture is genuine.

HT-03

No unauthorized hardware has been introduced.

HT-04

No component substitution has occurred.

HT-05

The PCB routing has not been altered.

HT-06

Electrical signalling remains identical to the approved design.

HT-07

No undocumented functionality exists within the electronics.

These assumptions are fundamental to the security model.

---

### 3.5 Independent Verification

The reviewed documentation provides no publicly available procedure enabling an independent engineer to verify:

- PCB authenticity
- component authenticity
- solder joint authenticity
- trace integrity
- hidden circuitry
- substituted components
- undocumented daughter boards

Without physical inspection and laboratory analysis, these properties remain assumptions.

---

### 3.6 Tamper Resistance

Official documentation places considerable emphasis upon:

- seals
- serial numbers
- physical inspection
- observer participation
- secure storage
- chain of custody

These measures are designed to detect unauthorized physical access.

However, tamper resistance differs fundamentally from tamper evidence.

Tamper resistance seeks to prevent modification.

Tamper evidence seeks to reveal modification after it has occurred.

The reviewed documentation primarily documents tamper-evident controls rather than tamper-resistant hardware architecture.

---

### 3.7 Hardware Authentication

Modern secure embedded devices frequently include mechanisms such as:

- secure elements
- hardware root of trust
- device certificates
- cryptographic identity
- secure boot
- measured boot
- hardware attestation

The reviewed documentation does not publicly describe comparable hardware authentication mechanisms for the EVM architecture.

Accordingly, the following questions remain unanswered within the public documentation:

- How is hardware authenticity established?
- How is counterfeit hardware detected?
- How is unauthorized replacement prevented?
- Can one Control Unit cryptographically prove its identity?
- Can a Ballot Unit authenticate itself to the Control Unit?
- Can the VVPAT verify the authenticity of connected devices?

No publicly available answers were identified.

---

### 3.8 Hardware Attack Surface

From a hardware perspective, the principal attack surfaces include:

1. Manufacturing
2. PCB fabrication
3. Component sourcing
4. Firmware programming
5. Assembly
6. Transportation
7. Storage
8. Maintenance
9. Polling station deployment
10. Counting centre handling

The majority of these attack surfaces are addressed through procedural controls rather than technical controls.

---

### 3.9 Component Substitution

One of the principal concerns identified in embedded system security literature is component substitution.

Examples include:

- replacement microcontroller
- replacement display controller
- replacement memory
- replacement communication interface
- replacement PCB

The official documentation relies primarily upon:

- seals
- inspections
- administrative supervision

to mitigate this risk.

The documentation reviewed does not describe technical methods for electronically authenticating installed hardware.

---

### 3.10 Lessons from the 2010 ACM Security Analysis

TODO(CITATION): Add exact citation, URL/DOI if available, publication date, and page numbers for the 2010 ACM study.

The 2010 ACM study demonstrated attacks against an older-generation ECIL EVM using modified hardware. These included replacement of internal display electronics, intermediary devices placed between legitimate components, and manipulation of externally stored vote data. Those demonstrations were intended to show that hardware substitution could be a viable attack class if an attacker obtained sufficient physical access to a machine.

It is important to distinguish the scope of those findings:

- The study examined a second-generation ECIL machine, not the current M3 EVM with VVPAT.
- The demonstrations did not establish that such attacks occurred in actual Indian elections.
- The study did establish that physical access combined with hardware replacement was technically feasible on the examined generation.

Therefore, the study should be interpreted as identifying an attack class rather than proving compromise of current deployments.

This distinction is essential for an accurate technical assessment.

---

### 3.11 Evidence Gap Analysis

The following hardware artifacts were not identified within the reviewed public documentation.

**Table 3-2: Hardware Evidence Gap Analysis**

| Artifact | Public Availability | Audit Impact |
|----------|---------------------|--------------|
| Complete PCB schematics | Not identified | High |
| PCB layout files | Not identified | High |
| Bill of Materials (BoM) | Not identified | High |
| Component authentication procedures | Limited | Medium |
| Hardware security architecture specification | Limited | High |
| Hardware design review reports | Not identified | High |
| Independent laboratory hardware audit | Not identified | High |
| Formal hardware threat model | Not identified | Medium |

The absence of these artifacts does not imply insecurity. It does, however, limit the scope of independent technical evaluation.

---

### 3.12 Auditor's Opinion

The hardware architecture described in the reviewed documentation reflects a purpose-built embedded system intended to minimize unnecessary complexity and eliminate conventional network interfaces. This design choice reduces exposure to many categories of remote attack and is consistent with established principles of embedded system security.

However, the architecture places substantial trust in the authenticity and integrity of hardware components installed during manufacture. Publicly available documentation provides extensive procedural safeguards for handling, storage, and inspection, but comparatively limited technical detail regarding hardware authentication, anti-counterfeit measures, or cryptographic attestation of components.

Consequently, the assurance of hardware integrity relies primarily on manufacturing controls and operational procedures rather than publicly documented technical mechanisms capable of independent verification.

This finding should not be interpreted as evidence of hardware compromise. Rather, it identifies an area where independent assurance is constrained by the level of publicly available technical disclosure.

---

### 3.13 Finding HWA-001

**Finding:** The documented hardware architecture is intentionally simple and operationally robust; however, its security model depends significantly on assumptions concerning hardware authenticity that cannot be independently validated using the publicly available documentation reviewed during this assessment.

**Risk Level:** Moderate

**Confidence:** High

### 3.14 Chapter Conclusion

This chapter concludes with the auditor's opinion in Section 3.12 and the consolidated hardware finding HWA-001 in Section 3.13.

## Volume IV: Trust Model and Security Assumptions

---

### 4. Introduction

No secure system exists without assumptions.

Every security architecture is built upon a collection of explicit and implicit trust assumptions. Some assumptions can be independently verified through technical means, while others depend upon organizational controls, procedural safeguards, or institutional confidence.

A fundamental objective of this assessment is to distinguish between **verified security properties** and **assumed security properties**.

This chapter identifies the trust assumptions underlying the Election Commission of India's Electronic Voting Machine (EVM) ecosystem and evaluates the extent to which each assumption is supported by publicly available evidence.

Importantly, the identification of a trust assumption should not be interpreted as a system weakness. Every secure system—including banking infrastructure, aviation systems, smart cards, Hardware Security Modules (HSMs), Trusted Platform Modules (TPMs), and modern operating systems—depends upon trust assumptions.

The engineering question is not whether assumptions exist.

The engineering question is whether those assumptions are technically justified and independently verifiable.

---

### 4.1 Definition of Trust

For the purposes of this assessment:

> Trust is defined as acceptance of a security property without independent technical verification by the relying party.

A system requiring fewer assumptions generally provides stronger assurance than one requiring many assumptions.

Likewise, assumptions supported by cryptographic verification provide stronger assurance than assumptions supported solely by procedure.

---

### 4.2 Trust Domains

The EVM ecosystem spans multiple independent trust domains.

These include:

**Table 4-1: Trust Domains**

| Domain | Primary Responsibility |
|---------|------------------------|
| Election Commission of India | Election administration |
| Technical Expert Committee | Design review |
| BEL / ECIL | Manufacturing |
| State Election Authorities | Distribution |
| District Election Officers | Storage and logistics |
| Returning Officers | Poll administration |
| Polling Personnel | Election execution |
| Counting Personnel | Result generation |
| Political Party Representatives | Procedural observation |
| Judiciary | Legal oversight |

Each domain exercises control over different portions of the election lifecycle.

Consequently, election integrity depends upon the collective integrity of multiple organizations rather than a single technical system.

---

### 4.3 Security Philosophy Expressed in Official Documentation

The official documentation consistently emphasises the following principles:

- Physical isolation

- Administrative controls

- Multi-stage inspection

- Randomization

- Sealing procedures

- Observer participation

- VVPAT verification

- Legal accountability

These collectively form what may be described as a **procedural trust model**.

Unlike modern cryptographic systems, the EVM documentation relies comparatively less upon mathematically verifiable trust mechanisms and more upon controlled operational processes.

This observation is descriptive rather than evaluative.

---

### 4.4 Trust Assumption TA-01: Manufacturer Integrity

#### Assumption

BEL and ECIL manufacture authentic hardware exactly as approved by the Election Commission.

#### Official Basis

The documentation identifies BEL and ECIL as the authorized manufacturers.

#### Evidence Reviewed

The reviewed documentation establishes:

- authorized manufacturing responsibility

- procedural oversight

- Technical Expert Committee involvement

The documentation does not publicly include:

- manufacturing audit reports

- production quality assurance records

- independent factory inspections

- secure manufacturing certifications

#### Assessment

The assumption is reasonable within the documented governance framework.

However, independent verification is not possible using publicly available material.

#### Auditor's Opinion

Manufacturer integrity presently depends primarily upon institutional trust rather than publicly reproducible technical evidence.

---

### 4.5 Trust Assumption TA-02: Firmware Authenticity

#### Assumption

Every OTP microcontroller contains the intended firmware.

#### Official Basis

TODO(CITATION): Add exact ECI source and page number for the OTP firmware statement.

The ECI states that firmware is programmed into One-Time Programmable (OTP) devices before deployment.

#### Evidence Reviewed

Public documentation confirms:

- OTP programming

- inability to rewrite firmware after programming

Public documentation does not establish:

- firmware generation process

- compiler integrity

- binary verification

- firmware hash publication

- reproducible builds

#### Assessment

OTP prevents subsequent modification.

OTP does not independently establish that the original firmware is correct.

#### Auditor's Opinion

Firmware authenticity remains an assumed property.

---

### 4.6 Trust Assumption TA-03: Hardware Authenticity

#### Assumption

All installed electronic components are genuine.

#### Evidence

No public component authentication procedure was identified.

#### Questions Remaining

Can:

- the Control Unit identify counterfeit hardware?

- the Ballot Unit authenticate connected devices?

- the VVPAT authenticate the Control Unit?

- replacement electronics be detected electronically?

No publicly available documentation reviewed during this assessment answers these questions.

#### Auditor's Opinion

Hardware authenticity is assumed.

---

### 4.7 Trust Assumption TA-04: Vote Recording Integrity

#### Assumption

Every authorized button press results in exactly one correctly recorded vote.

#### Official Basis

Official manuals describe the operational sequence leading from voter input to vote recording.

#### Evidence Gap

The reviewed documentation does not publicly describe:

- internal data structures

- memory writes

- transaction semantics

- integrity validation

- atomicity guarantees

- rollback protection

#### Auditor's Opinion

Operational behavior is documented.

Internal electronic implementation remains insufficiently documented for independent verification.

---

### 4.8 Trust Assumption TA-05: Communication Integrity

#### Assumption

Signals exchanged between hardware components cannot be manipulated.

#### Official Basis

TODO(CITATION): Add exact official source and page number for the dynamic coding / secure communication claim.

Official material refers to dynamic coding and secure communication between devices.

#### Public Evidence

No protocol specification was identified.

No message format was identified.

No cryptographic specification was identified.

No authentication protocol was identified.

#### Auditor's Opinion

The implementation cannot presently be evaluated independently.

---

### 4.9 Trust Assumption TA-06: Chain of Custody

#### Assumption

Machines remain under authorized control throughout the election lifecycle.

#### Evidence

Official documentation contains extensive procedures concerning:

- transport

- strong rooms

- seals

- observer access

- CCTV

- logs

The documentation therefore provides substantial operational evidence supporting this assumption.

#### Residual Risk

Like all procedural controls, effectiveness depends upon consistent execution.

TODO(CITATION): Add exact IIIDEM source, quotation, and page number for referenced procedure-compliance incidents.

The IIIDEM training material itself references incidents where prescribed procedures were not followed, demonstrating that procedural compliance cannot be assumed automatically and requires continuous oversight.

#### Auditor's Opinion

Strong procedural framework.

Dependent upon human execution.

---

### 4.10 Trust Assumption Matrix

**Table 4-2: Trust Assumption Matrix**

| Assumption | Public Evidence | Independent Verification | Confidence |
|------------|----------------|---------------------------|------------|
| Manufacturer Integrity | Moderate | Limited | Medium |
| Hardware Authenticity | Limited | Limited | Low |
| Firmware Authenticity | Limited | Limited | Medium |
| Vote Recording Integrity | Limited | Limited | Low |
| Communication Integrity | Limited | Limited | Low |
| Chain of Custody | Extensive | Moderate | High |
| Administrative Procedures | Extensive | Moderate | High |
| VVPAT Operation | Extensive | Moderate | High |

---

### 4.11 Auditor's Opinion

The reviewed documentation demonstrates that the EVM ecosystem is founded upon a comprehensive operational trust framework supported by documented procedures, administrative controls, and legal oversight.

However, the technical trust model is comparatively less explicit. Several security-critical properties—including firmware authenticity, hardware authenticity, communication integrity, and internal vote recording mechanisms—cannot presently be evaluated independently using publicly available technical documentation alone.

This finding should not be interpreted as evidence of insecurity or compromise. Rather, it identifies the boundary between operational assurance and independently verifiable technical assurance.

Subsequent chapters will examine whether additional documentation or design characteristics reduce these uncertainties.

## Volume V: Digital Vote Recording Architecture

---

### 5. Introduction

Every electronic voting system performs a single critical operation:

> Convert a voter's physical action into persistent digital information.

This transformation represents the security-critical function of the entire EVM architecture.

Every subsequent process—including result calculation, VVPAT verification, storage, transportation, counting, judicial review, and auditing—depends upon the correctness of this initial transformation.

Accordingly, this chapter reconstructs the complete digital vote recording process using publicly available documentation and identifies the extent to which each stage is independently verifiable.

Where implementation details are absent from official documentation, those absences are explicitly identified.

This chapter does not speculate regarding hidden functionality.

Rather, it documents what can and cannot presently be established using public evidence.

---

### 5.1 Digital Evidence Chain

From a forensic perspective, a vote is not merely a button press.

It is a sequence of digital state transitions.

An independently auditable election requires that every transition either be directly observable or capable of subsequent verification.

The complete evidence chain may be represented as follows.

**Figure 5-1: Digital Vote Recording Evidence Chain**

```
Voter Decision

↓

Button Depression

↓

Electrical Contact Closure

↓

Signal Generation

↓

Signal Encoding

↓

Signal Transmission

↓

Signal Reception

↓

Input Validation

↓

Vote Acceptance

↓

Electronic State Change

↓

Persistent Storage

↓

Confirmation

↓

VVPAT Generation

↓

Ready State

↓

Result Retrieval

↓

Vote Count

```

Every arrow represents a security boundary.

Every boundary introduces assumptions requiring evaluation.

---

### 5.2 Stage One: Physical Button Actuation

#### Official Description

The voter presses the candidate button located on the Ballot Unit.

This action initiates the recording process.

#### Public Evidence

Official manuals clearly document:

- candidate buttons
- candidate lamps
- ballot layout
- operational sequence

#### Assessment

Operational behavior is well documented.

No ambiguity exists concerning user interaction.

#### Independent Verifiability

High.

---

### 5.3 Stage Two: Electrical Signal Generation

The mechanical switch must generate an electrical signal.

Public documentation does not describe:

- voltage levels
- debounce circuitry
- scan frequency
- interrupt handling
- polling frequency

These details are standard engineering information.

Their omission is understandable in an operational manual.

However, their absence limits technical evaluation.

#### Questions

Does firmware use:

- interrupt-driven input?
- periodic polling?
- hardware debounce?
- software debounce?

No public answer identified.

---

### 5.4 Stage Three: Candidate Identification

After signal detection the system must determine:

Which candidate was selected?

Official manuals explain candidate configuration procedurally.

However they do not explain:

- internal candidate numbering
- lookup tables
- software mapping
- memory representation

Questions remaining:

How is Candidate 17 represented?

Binary?

Integer?

Bitfield?

Pointer?

Enumeration?

Unknown.

---

### 5.5 Stage Four: Communication Between Ballot Unit and Control Unit

This represents one of the most critical stages in the architecture.

TODO(CITATION): Add exact official source and page number for the dynamic coding statement.

Official documentation states that communication uses dynamic coding.

However the following information was not identified:

- packet format
- frame structure
- CRC
- checksum
- message authentication
- retransmission
- acknowledgement
- sequence numbering
- timeout handling

Without protocol documentation, independent communication analysis is not presently possible.

---

#### Finding COM-001

##### Official Claim

Communication is dynamically coded and secure.

##### Evidence Reviewed

TODO(CITATION): Add exact official source and page number for this communication-security claim.

Official documentation states this capability.

##### Technical Evidence

No protocol specification identified.

##### Auditor's Opinion

Claim cannot presently be evaluated independently.

---

### 5.6 Stage Five: Vote Acceptance

Once communication is complete, the Control Unit must determine whether the vote is valid.

Possible validation includes:

- polling open?
- ballot enabled?
- duplicate input?
- timeout?
- invalid signal?
- communication error?

Official documentation describes operational behavior.

Implementation logic is not documented.

Questions remain:

Which software routine validates acceptance?

Which conditions reject a vote?

Which event log records rejection?

No public documentation identified.

---

### 5.7 Stage Six: Persistent Storage

This represents the single most important forensic stage.

A vote has no permanent existence until written into non-volatile storage.

Official documentation confirms that votes are stored.

The following implementation details were not identified:

- storage algorithm
- data structure
- append-only model
- overwrite model
- journaling
- wear leveling
- redundancy
- transaction semantics

Consequently, independent reconstruction of storage behavior is not presently possible.

---

#### Finding MEM-001

##### Observation

The existence of persistent storage is documented.

The storage implementation is not publicly documented.

##### Risk

Independent verification limited.

---

### 5.8 Stage Seven: Atomicity

A secure recording system should ensure:

Either

Vote stored completely

or

Vote not stored.

Intermediate states should not exist.

The reviewed documentation does not identify:

- atomic write guarantees
- interrupted write handling
- rollback protection
- transaction recovery

These questions become particularly relevant under unexpected power loss.

No public explanation was identified.

---

### 5.9 Stage Eight: Vote Confirmation

Following storage the voter receives confirmation through:

- lamp indication
- audible beep
- VVPAT display

These mechanisms confirm that the system accepted input.

They do not independently verify:

the internal electronic state.

This distinction is fundamental.

Confirmation of acceptance is not equivalent to confirmation of storage integrity.

---

### 5.10 Stage Nine: VVPAT Generation

Official documentation describes:

selection

↓

printing

↓

display

↓

sealed storage

Operational behavior is extensively documented.

The documentation does not publicly explain:

how the printed information is generated internally.

Questions include:

Does VVPAT:

receive candidate identity?

receive candidate number?

receive encoded message?

receive memory contents?

receive software command?

No protocol documentation identified.

---

#### Finding VVPAT-001

**Finding:** Operational sequence documented.

**Evidence Gap:** Internal protocol not publicly documented.

---

### 5.11 Stage Ten: Counting

On counting day the Control Unit displays totals.

The reviewed documentation describes:

- operational procedure
- authorized personnel
- counting sequence

The documentation does not identify:

which internal data structure is traversed.

Questions include:

Does counting involve:

candidate counters?

event log replay?

transaction database?

memory scan?

No implementation documentation identified.

---

### 5.12 Digital Forensic Recoverability

An independent forensic examiner would ordinarily seek to determine:

For Vote Number 438

Can the following be independently established?

- timestamp
- memory address
- binary representation
- transaction identifier
- integrity verification
- authentication
- replay capability

Public documentation presently provides no mechanism for answering these questions.

---

### 5.13 Overall Technical Observation

The official documentation provides extensive procedural information regarding election operation.

It provides comparatively limited technical information concerning:

- digital state transitions
- memory representation
- communication protocol
- transaction processing
- internal software architecture

Accordingly, independent forensic reconstruction of vote recording cannot presently be performed using publicly available documentation alone.

This finding concerns transparency and verifiability.

It should not be interpreted as evidence that incorrect recording occurs.

---

### 5.14 Auditor's Opinion

The digital vote recording process is the most security-critical function of the EVM architecture.

Public documentation establishes the operational sequence with reasonable clarity but does not disclose sufficient implementation detail to permit independent verification of each digital state transition from voter input to persistent storage.

Consequently, assurance of correct electronic recording relies primarily upon institutional confidence, operational controls, and system testing rather than publicly reproducible technical evidence.

Future publication of protocol specifications, memory architecture, and authenticated transaction models would materially improve independent technical assurance without necessarily compromising operational security.

---

## References

TODO(REFERENCES): Populate with exact bibliographic entries. Do not add uncited sources.

---

## Evidence Register

TODO(EVIDENCE-REGISTER): Create one row per source or artifact reviewed, including source ID, title, publisher, date, URL/location, access date, relevant sections/pages, and report sections supported.

---

## Claim Traceability Matrix

TODO(CLAIM-TRACEABILITY): Map each official claim, audit observation, trust assumption, and finding ID to supporting evidence, evidence gaps, confidence, and affected report sections.

---

## Appendices

TODO(APPENDICES): Add supporting material only after source evidence and final structure are locked. Candidate appendices include methodology details, source inventory, terminology notes, diagram source text, and finding register.
