# CLM-001 Review Package

## Claim Information

Claim ID: CLM-001

Claim Title: Official documents define the scope, lifecycle, and procedural coverage of EVM and VVPAT use.

Official Claim: Official documents define the scope, lifecycle, and procedural coverage of EVM and VVPAT use.

Current CTM Status: Not Yet Evaluated

Volumes Referenced: Volume I, Volume II

## Traceability

Evidence IDs:

- `EV-MISC-02-011`
- `EV-MISC-02-015`
- `EV-MISC-02-061`
- `EV-MISC-02-105`

Source IDs:

- `MISC-02`

Related Findings:

- `HWA-001`
- `MEM-001`

Related Trust Assumptions:

- None explicitly identified in repository metadata.

## Official Evidence

### EV-MISC-02-011

- Evidence ID: `EV-MISC-02-011`
- Source ID: `MISC-02`
- Page Number: 8
- Exact extracted text:

```text
|
| ofp «
CHAPTER - 1
INTRODUCTION
PRELIMINARY
| 1. The Electronic Voting Machine (EVM) is a reliable system for conduct of elections in
| which one candidate has to be elected out of many candidates. The EVM is designed for
| single post and single vote.
Electronic Voting Machine - Basic Concept
Electronic Voting Machine (EVM) is a portable instrument for conducting elections to
Parliament, Legislature, Local Bodies like Panchayats and Municipalities. .
The Electronic Voting Machine is a microcontroller-based instrument designed to modernize
the Election process. It is simple to operate and can be installed in a short period.
There is no scope for invalid votes and total secrecy of voting data is maintained. The
```

- Repository notes: Section Title: EVM facilitates quick and accurate counting. It is possible to declare the results on the; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-015

- Evidence ID: `EV-MISC-02-015`
- Source ID: `MISC-02`
- Page Number: 9
- Exact extracted text:

```text
| recorded is retained in its memory even when the power pack is removed.
| 4. The machine, which is according to the design approved by the Election Commission of
| India (EC), is manufactured by Bharat Electronics Limited (BEL) and Electronics Corporation
of India Limited. It is the end product of considerable experience and extensive trials in
| Indian Elections under the guidance of the Election Commission of India.
| | 5. This chapter aims at introducing the machine and familiarising the electoral officials with
| | | its functioning.
{|
1 :
ii HANDLE HANDLE
|| LATCH | tn
pmneepnee! sir Hyer 12 25.0) s eereenetaeeeeeanernteey ili oa :
Rel Sa citerriieths esetisertescietessi tics cereal a a
‘ bt “ae ae g re iene
```

- Repository notes: Section Title: Page 9; Topic: Hardware Description; Memory / Storage; Manufacturing / Firmware; Related Findings: HWA-001, MEM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-061

- Evidence ID: `EV-MISC-02-061`
- Source ID: `MISC-02`
- Page Number: 22
- Exact extracted text:

```text
5. The ‘Clear’ button is required to be pressed before the start of a poll for
clearing the machine and showing that no votes are already recorded in favour
of any candidate. For details, refer Paras 7 and 9 of Chapter-4,
```

- Repository notes: Section Title: i. Against each candidate’s name and symbol, there is a blue button, the access; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-105

- Evidence ID: `EV-MISC-02-105`
- Source ID: `MISC-02`
- Page Number: 38
- Exact extracted text:

```text
LANDI DATE -Ge
FOUTES -~6
CANDIDATE -a9
| FOTES ~-&
(if, only fifty four votes have been polled, six for each candidate)
| (h) Next, press the ‘Clear’ button to clear the account of votes recorded during the
mock voting. On the ‘Clear’ button being so pressed, the account will show ‘0’
as explained in Para 7 of this Chapter.
```

- Repository notes: Section Title: CANDIDATE -a2; Topic: Hardware Description; Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

## Source Inventory

### MISC-02

- Source ID: `MISC-02`
- Repository filename: `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf`
- Reference identifier: `MISC-02`
- Reference row: | MISC-02 | Electronic Voting Machine Mk IV Instruction Manual | `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

## Relevant Source Extracts

- Official evidence excerpts already present in the repository are included above under `Official Evidence`.
- No separate repository source-excerpt file was identified for this claim.
- Original source reference: `MISC-02` -> `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf`

## Cross References

Related claims:

- None explicitly identified in repository metadata.

Related findings:

- `HWA-001`
- `MEM-001`

Related trust assumptions:

- None explicitly identified in repository metadata.

Related appendices:

- None explicitly identified in repository metadata.

Related report sections:

- Volume I: Assessment Basis (line 129)
- Volume II: System Architecture and Trust Model (line 329)

## Repository Validation

Missing evidence:

- None.

Missing source IDs:

- None.

Missing report sections:

- None.

Placeholder references:

- `MISC-02`

OCR verification flags:

- `EV-MISC-02-011`
- `EV-MISC-02-015`
- `EV-MISC-02-061`
- `EV-MISC-02-105`

TODO markers:

- `EV-MISC-02-105`
- `MISC-02`

## Reviewer Workspace

### Official Evidence Summary

The linked official evidence entries document the claim recorded for `CLM-001`.

- Official claim: Official documents define the scope, lifecycle, and procedural coverage of EVM and VVPAT use.
- Evidence IDs: `EV-MISC-02-011`, `EV-MISC-02-015`, `EV-MISC-02-061`, `EV-MISC-02-105`
- Source IDs: `MISC-02`
- Volumes referenced: Volume I, Volume II

### Independent Technical Evidence

No independent technical evidence is integrated in this compact reviewer section for this claim. The evaluation is limited to the cited repository evidence and the completed reviewer finding supplied for integration.

### Technical Analysis

No additional technical analysis is added in this integration pass. The claim is treated within the descriptive or procedural scope stated in the claim traceability matrix.

### Assurance Assessment

Supported within the stated claim scope. The assurance distinction remains limited: the repository records official documentation and procedural descriptions, but this integration does not independently verify implementation effectiveness, deployment completeness, operational compliance, or resistance to all tampering scenarios.

### Evidence Gaps

No claim-specific evidence gaps were supplied for this compact evaluation beyond the repository validation flags already present in this package, including placeholder references, OCR verification flags, and TODO markers where listed.

### Auditor Questions

No claim-specific auditor questions were supplied for this compact evaluation.

### Preliminary Finding

**Status: Supported**

**Rationale:** The repository evidence package contains official-document evidence for the claim as worded in the claim traceability matrix. This finding supports the presence and traceability of the official claim within the cited source material. It does not convert documented procedure into demonstrated implementation, official assertion into independent verification, architecture into deployment assurance, OTP firmware into firmware authenticity, or procedural controls into proof that tampering is impossible.

### References

Repository references used by this review package:

- `MISC-02`

Supporting evidence entries:

- `EV-MISC-02-011`
- `EV-MISC-02-015`
- `EV-MISC-02-061`
- `EV-MISC-02-105`

Related report volumes: Volume I, Volume II

Related findings recorded in repository metadata: `HWA-001`, `MEM-001`

Related trust assumptions recorded in repository metadata: None identified in repository metadata.

### Editorial Notes

Compact reviewer integration form used for this descriptive or procedural claim. No technical reassessment, claim split, or evidence reinterpretation was performed in this integration pass.

---

# CLM-002 Review Package

## Claim Information

Claim ID: CLM-002

Claim Title: The EVM system is described as involving Ballot Unit, Control Unit, and VVPAT components.

Official Claim: The EVM system is described as involving Ballot Unit, Control Unit, and VVPAT components.

Current CTM Status: Not Yet Evaluated

Volumes Referenced: Volume II, Volume III

## Traceability

Evidence IDs:

- `EV-ECI-01-294`

Source IDs:

- `ECI-01`

Related Findings:

- `HWA-001`
- `VVPAT-001`

Related Trust Assumptions:

- None explicitly identified in repository metadata.

## Official Evidence

### EV-ECI-01-294

- Evidence ID: `EV-ECI-01-294`
- Source ID: `ECI-01`
- Page Number: 93
- Exact extracted text:

```text
paper slips, if any, shall not be destroyed except with the previous approval of the Election
Commission;]
(c) all other papers relating to the election shall be retained for such period as the Election
Commission may direct.
95. Power of the Election Commission to issue directions.—
Subject to the other provisions of these rules, the Election Commission may issue such
directions as it may consider necessary to facilitate the proper use and operation of the
voting machines.
[For provisions regarding use of VVPAT system please refer to the Conduct of Elections
(Amendment) Rules, 2013]
```

- Repository notes: Section Title: Page 93; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

## Source Inventory

### ECI-01

- Source ID: `ECI-01`
- Repository filename: `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Reference identifier: `ECI-01`
- Reference row: | ECI-01 | Manual on Electronic Voting Machine and VVPAT | `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf` | ECI, inferred from filename | TODO | TODO | Metadata not yet verified. |

## Relevant Source Extracts

- Official evidence excerpts already present in the repository are included above under `Official Evidence`.
- No separate repository source-excerpt file was identified for this claim.
- Original source reference: `ECI-01` -> `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`

## Cross References

Related claims:

- None explicitly identified in repository metadata.

Related findings:

- `HWA-001`
- `VVPAT-001`

Related trust assumptions:

- None explicitly identified in repository metadata.

Related appendices:

- None explicitly identified in repository metadata.

Related report sections:

- Volume II: System Architecture and Trust Model (line 329)
- Volume III: Hardware Architecture Assessment (line 739)

## Repository Validation

Missing evidence:

- None.

Missing source IDs:

- None.

Missing report sections:

- None.

Placeholder references:

- `ECI-01`

OCR verification flags:

- None.

TODO markers:

- `ECI-01`

## Reviewer Workspace

### Official Evidence Summary

The linked official evidence entries document the claim recorded for `CLM-002`.

- Official claim: The EVM system is described as involving Ballot Unit, Control Unit, and VVPAT components.
- Evidence IDs: `EV-ECI-01-294`
- Source IDs: `ECI-01`
- Volumes referenced: Volume II, Volume III

### Independent Technical Evidence

No independent technical evidence is integrated in this compact reviewer section for this claim. The evaluation is limited to the cited repository evidence and the completed reviewer finding supplied for integration.

### Technical Analysis

No additional technical analysis is added in this integration pass. The claim is treated within the descriptive or procedural scope stated in the claim traceability matrix.

### Assurance Assessment

Supported within the stated claim scope. The assurance distinction remains limited: the repository records official documentation and procedural descriptions, but this integration does not independently verify implementation effectiveness, deployment completeness, operational compliance, or resistance to all tampering scenarios.

### Evidence Gaps

No claim-specific evidence gaps were supplied for this compact evaluation beyond the repository validation flags already present in this package, including placeholder references, OCR verification flags, and TODO markers where listed.

### Auditor Questions

No claim-specific auditor questions were supplied for this compact evaluation.

### Preliminary Finding

**Status: Supported**

**Rationale:** The repository evidence package contains official-document evidence for the claim as worded in the claim traceability matrix. This finding supports the presence and traceability of the official claim within the cited source material. It does not convert documented procedure into demonstrated implementation, official assertion into independent verification, architecture into deployment assurance, OTP firmware into firmware authenticity, or procedural controls into proof that tampering is impossible.

### References

Repository references used by this review package:

- `ECI-01`

Supporting evidence entries:

- `EV-ECI-01-294`

Related report volumes: Volume II, Volume III

Related findings recorded in repository metadata: `HWA-001`, `VVPAT-001`

Related trust assumptions recorded in repository metadata: None identified in repository metadata.

### Editorial Notes

Compact reviewer integration form used for this descriptive or procedural claim. No technical reassessment, claim split, or evidence reinterpretation was performed in this integration pass.

---

# CLM-003 Review Package

## Claim Information

Claim ID: CLM-003

Claim Title: The Ballot Unit is described as the voter-facing candidate-selection interface.

Official Claim: The Ballot Unit is described as the voter-facing candidate-selection interface.

Current CTM Status: Not Yet Evaluated

Volumes Referenced: Volume II, Volume III, Volume V

## Traceability

Evidence IDs:

- `EV-MISC-01-017`
- `EV-MISC-01-018`
- `EV-MISC-01-020`
- `EV-MISC-02-012`
- `EV-MISC-02-042`
- `EV-MISC-02-053`
- `EV-MISC-02-054`
- `EV-MISC-02-058`
- `EV-MISC-02-067`
- `EV-MISC-02-076`
- `EV-MISC-02-077`
- `EV-MISC-02-089`
- `EV-MISC-02-099`
- `EV-MISC-02-138`
- `EV-MISC-02-155`
- `EV-MISC-03-020`
- `EV-MISC-03-022`
- `EV-MISC-03-086`
- `EV-MISC-03-180`

Source IDs:

- `MISC-01`
- `MISC-02`
- `MISC-03`

Related Findings:

- `HWA-001`
- `MEM-001`

Related Trust Assumptions:

- None explicitly identified in repository metadata.

## Official Evidence

### EV-MISC-01-017

- Evidence ID: `EV-MISC-01-017`
- Source ID: `MISC-01`
- Page Number: 12
- Exact extracted text:

```text
CONTROL UNIT- Enables the Ballot
Unit to accept vote from the voter and
stores the vote cast
```

- Repository notes: Section Title: Control Unit; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001, MEM-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-018

- Evidence ID: `EV-MISC-01-018`
- Source ID: `MISC-01`
- Page Number: 13
- Exact extracted text:

```text
BALLOT UNIT- The voter can
franchise his/her vote by pressing
a button against the candidate of
his/her choice
```

- Repository notes: Section Title: Ballot Unit; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-020

- Evidence ID: `EV-MISC-01-020`
- Source ID: `MISC-01`
- Page Number: 15
- Exact extracted text:

```text
EVM – Ballot Unit - Details
Ready Lamp (Green)
```

- Repository notes: Section Title: EVM – Ballot Unit - Details; Topic: Hardware Description; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-02-012

- Evidence ID: `EV-MISC-02-012`
- Source ID: `MISC-02`
- Page Number: 8
- Exact extracted text:

```text
EVM facilitates quick and accurate counting. It is possible to declare the results on the
same day, at the end of the poll. The voting data stored in EVMs can be retained for |
years and can be extracted if necesssary. |
Need for Electronic Voting Machines : |
The Electronic Voting Machine simplifies the Election process for the benefit of both
Election Officials and voters. The huge expenditure involved in printing millions of ballot
papers, storing and transporting them to booths etc. is obviated by the use of EVMs. In | =
the EVM, one ballot paper per unit is used. This is fixed below the transparent acrylic |
sheet of the Ballot Unit and lists the names of the candidates and their symbols as in the
traditional ballot paper. EVMs can be reused in subsequent elections by simply pressing
a button to erase the votes recorded in the earlier poll and changing the ballot paper in
the Ballot Unit. |
The voter has to only press a button against the candidate of his / her choice to cast
a vote. An audio-visual signal confirms to the voter that the vote has been recorded.
```

- Repository notes: Section Title: EVM facilitates quick and accurate counting. It is possible to declare the results on the; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Memory / Storage; Manufacturing / Firmware; Related Findings: HWA-001, MEM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-042

- Evidence ID: `EV-MISC-02-042`
- Source ID: `MISC-02`
- Page Number: 19
- Exact extracted text:

```text
Hi
oe
(d) INVALID Indicates a button on the Control Unit
has been pressed out of sequence
' laa
(e) CU ERROR Indicates the Control Unit is to be
changed
Bu -! ERROR . |
(f) Indicates the Ballot Unit-1 is to be
```

- Repository notes: Section Title: Page 19; Topic: Hardware Description; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-053

- Evidence ID: `EV-MISC-02-053`
- Source ID: `MISC-02`
- Page Number: 22
- Exact extracted text:

```text
{
| BALLOT UNIT
| Candidates’ Button (Fig. 3)
```

- Repository notes: Section Title: i. Against each candidate’s name and symbol, there is a blue button, the access; Topic: Hardware Description; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-054

- Evidence ID: `EV-MISC-02-054`
- Source ID: `MISC-02`
- Page Number: 22
- Exact extracted text:

```text
i. Against each candidate’s name and symbol, there is a blue button, the access
to which is through an opening in the Ballot Unit. A voter has to press the
```

- Repository notes: Section Title: i. Against each candidate’s name and symbol, there is a blue button, the access; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-058

- Evidence ID: `EV-MISC-02-058`
- Source ID: `MISC-02`
- Page Number: 22
- Exact extracted text:

```text
2. The slide switch has markings 1, 2, 3 and 4. The switch should be kept in |
position ‘1’, ‘2’, ‘3’, or ‘4’, as explained in Para 8 of Chapter-3. The position
of the switch can be seen through the window at the right top side of the
Ballot Unit.
```

- Repository notes: Section Title: i. Against each candidate’s name and symbol, there is a blue button, the access; Topic: Hardware Description; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-067

- Evidence ID: `EV-MISC-02-067`
- Source ID: `MISC-02`
- Page Number: 24
- Exact extracted text:

```text
-17- | i 3
; It may be borne in mind that pressing of any button out of proper sequence may not
produce the desired effect or result of the Control Unit or the Ballot Unit.
|
|
j
|
: : |
|
\
(fi q
‘|
| ; {
f
```

- Repository notes: Section Title: Page 24; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-076

- Evidence ID: `EV-MISC-02-076`
- Source ID: `MISC-02`
- Page Number: 28
- Exact extracted text:

```text
i esehesRE i)
[ ef MASKED CANDIDATES’
af Pa BUTTONS
EE Pigitan Conminaon seine :
Ho
FIG. 18 Ballot Unit set for nine candidates
SETTING OF SLIDE SWITCH
8. Inside the Ballot Unit on the top right side, there is a slide switch, which has four
positions 1, 2, 35 and 4. If only one Ballot Unit is to be used, set this switch to the
position marked ‘1’. If two Ballot Units are to be used, set this switch to the position ,
marked ‘1’ in the Ballot Unit in which the names of the candidates at SI. Nos. 1 to 16
. appear, and in the second Ballot Unit set this switch to the position marked ‘2’. If
three Ballot Units are to be used, the slide switch will be set to the position marked
‘Il? in the first Ballot Unit in which the names of candidates at SI. Nos. 1 to 16
```

- Repository notes: Section Title: appear, to the position marked ‘2’ in the second Ballot Unit in which the names of; Topic: Hardware Description; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-077

- Evidence ID: `EV-MISC-02-077`
- Source ID: `MISC-02`
- Page Number: 28
- Exact extracted text:

```text
appear, to the position marked ‘2’ in the second Ballot Unit in which the names of
contesting candidates at SI. Nos. 17 to 52 appear, and to the position marked ‘3’ in
the third Ballot Unit in which the names of the contesting candidates at SI. Nos. 33 to
48 appear. Likewise, if the 4‘ Ballot Unit is also to be used, if the number of
contesting candidates exceeds 48, then the slide switch will be set to the position
marked ‘4’ in the last Ballot Unit (Fig. 19).
ms ; .
[ ay 7
```

- Repository notes: Section Title: appear, to the position marked ‘2’ in the second Ballot Unit in which the names of; Topic: Hardware Description; Testing / Preparation; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-089

- Evidence ID: `EV-MISC-02-089`
- Source ID: `MISC-02`
- Page Number: 32
- Exact extracted text:

```text
-25-
stop flashing the letters ‘SET CANDIDATE — —*. Instead, the full panel will
start displaying the following information :
CANDIDATES
| o
This way the machine is set for nine contesting candidates. |
NOTE : The number of contesting candidates can be set in any number i
; of Control Units by using only one Ballot Unit. In such Ballot Unit,
mask all the Candidates’ buttons except the button of the last
contesting candidate. In the above example, mask the buttons
of candidates 1-8 and 10-16 and leave only the button of
candidate number 9 unmasked. .
(e) Switch OFF the EVM by pushing the power switch downwards to ‘OFF’ position.
Then switch ‘ON’ the EVM and confirm that the number of contesting candidates is |
```

- Repository notes: Section Title: as per the set value. Next, switch ‘OFF’ the EVM and disconnect the interconnecting; Topic: Hardware Description; Testing / Preparation; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-099

- Evidence ID: `EV-MISC-02-099`
- Source ID: `MISC-02`
- Page Number: 36
- Exact extracted text:

```text
- — — : — a SS
| »29«
| . . :
(a) Press the ‘Ballot’ button on the Ballot section of the Control Unit. On pressing
the ‘Ballot’ button, ‘Busy’ lamp in the Display Section will glow RED.
| Simultaneously, the ‘Ready’ lamp on the Ballot Unit will also start glowing GREEN.
(b) Ask any polling agent to press, according to his / her choice, any of the
Candidate’s button on the Ballot Unit.
(c) On the Candidate’s button being so pressed, the ‘Ready’ green lamp will go !
OFF and the Candidate’s lamp near the switch will start glowing RED. Also, a
‘beep’ sound will be heard emitting out from the Control Unit. After a few /
seconds, the red light in the Candidate’s lamp, red light in the ‘Busy’ lamp on
CU and the ‘beep’ sound will go OFF. This will be the indication that the vote for |
the candidate whose button has been pressed, has been recorded in the Control
```

- Repository notes: Section Title: Page 36; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-138

- Evidence ID: `EV-MISC-02-138`
- Source ID: `MISC-02`
- Page Number: 47
- Exact extracted text:

```text
12. All such storage cases containing the Ballot Units and Control Units shall then be ready
for transportation to District Treasury / storage place for safe custody in due course.
```

- Repository notes: Section Title: the ‘Result’ button for the first time the display sequence starts with ‘COMPUTING; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Memory / Storage; Related Findings: HWA-001, MEM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-155

- Evidence ID: `EV-MISC-02-155`
- Source ID: `MISC-02`
- Page Number: 51
- Exact extracted text:

```text
CANDIDATE - -° the candidate’s button date’s button on the Ballot
on the Ballot Unit to Unit.
be pressed for setting
| the number of candidates ,
contesting the election.
il, 6. No response to ‘Total’ ‘Busy’ lamp is ‘ON’ Allow the voter to record his /
button in the Control Unit her vote. Once the vote is
recorded, the ‘Busy’ lamp goes
(OFF.
```

- Repository notes: Section Title: | b) When ‘Clear’ button is Result of the previous EVM accepts ‘Clear’ button; Topic: Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-020

- Evidence ID: `EV-MISC-03-020`
- Source ID: `MISC-03`
- Page Number: 12
- Exact extracted text:

```text
operated to reveal through the window, the number ‘0’ only, When only one Ballot Unit
is to be used, the right thumbwheel is operated to show the number ‘1’ and the left
thumbwheel is operated to show the number ‘0’.
— ——— ————_ = met—“‘_ = 7
```

- Repository notes: Section Title: operated to reveal through the window, the number ‘0’ only, When only one Ballot Unit; Topic: Hardware Description; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-022

- Evidence ID: `EV-MISC-03-022`
- Source ID: `MISC-03`
- Page Number: 13
- Exact extracted text:

```text
20. The top face of the Ballot Unit has a transparent acrylic screen for inserting a ballot paper,
containing SI. No., Name and Symbol of the contesting candidate.
```

- Repository notes: Section Title: 19. The voter records his / her vote by pressing the Candidate’s button against the name and |; Topic: Hardware Description; Testing / Preparation; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-086

- Evidence ID: `EV-MISC-03-086`
- Source ID: `MISC-03`
- Page Number: 42
- Exact extracted text:

```text
third Ballot Unit. Likewise, if the Sth Ballot Unit is also to be used if the number of
| ) contesting candidates is 135, then the thumbwheel switch will be set to the posilion
| marked ‘09’ in the last Ballot Unit (Fig. 19).
FIG. 19 - Thumbwheel switch set to position ‘01°, ‘02°, ‘03° upto ‘09"
```

- Repository notes: Section Title: third Ballot Unit. Likewise, if the Sth Ballot Unit is also to be used if the number of; Topic: Hardware Description; Testing / Preparation; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-180

- Evidence ID: `EV-MISC-03-180`
- Source ID: `MISC-03`
- Page Number: 74
- Exact extracted text:

```text
7. Ensure that the covers / doors of the compartments / sections in the Ballot Unit and
the Control Unit rest properly on the plain surface, when opened.
```

- Repository notes: Section Title: the ‘Ballot’ Button.; Topic: Hardware Description; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

## Source Inventory

### MISC-01

- Source ID: `MISC-01`
- Repository filename: `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Reference identifier: `MISC-01`
- Reference row: | MISC-01 | Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail | `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

### MISC-02

- Source ID: `MISC-02`
- Repository filename: `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf`
- Reference identifier: `MISC-02`
- Reference row: | MISC-02 | Electronic Voting Machine Mk IV Instruction Manual | `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

### MISC-03

- Source ID: `MISC-03`
- Repository filename: `sources/official/EVM Multipost.pdf`
- Reference identifier: `MISC-03`
- Reference row: | MISC-03 | EVM Multipost | `sources/official/EVM Multipost.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

## Relevant Source Extracts

- Official evidence excerpts already present in the repository are included above under `Official Evidence`.
- No separate repository source-excerpt file was identified for this claim.
- Original source reference: `MISC-01` -> `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Original source reference: `MISC-02` -> `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf`
- Original source reference: `MISC-03` -> `sources/official/EVM Multipost.pdf`

## Cross References

Related claims:

- None explicitly identified in repository metadata.

Related findings:

- `HWA-001`
- `MEM-001`

Related trust assumptions:

- None explicitly identified in repository metadata.

Related appendices:

- None explicitly identified in repository metadata.

Related report sections:

- Volume II: System Architecture and Trust Model (line 329)
- Volume III: Hardware Architecture Assessment (line 739)
- Volume V: Digital Vote Recording Architecture (line 1378)

## Repository Validation

Missing evidence:

- None.

Missing source IDs:

- None.

Missing report sections:

- None.

Placeholder references:

- `MISC-01`
- `MISC-02`
- `MISC-03`

OCR verification flags:

- `EV-MISC-02-012`
- `EV-MISC-02-042`
- `EV-MISC-02-053`
- `EV-MISC-02-054`
- `EV-MISC-02-058`
- `EV-MISC-02-067`
- `EV-MISC-02-076`
- `EV-MISC-02-077`
- `EV-MISC-02-089`
- `EV-MISC-02-099`
- `EV-MISC-02-138`
- `EV-MISC-02-155`
- `EV-MISC-03-020`
- `EV-MISC-03-022`
- `EV-MISC-03-086`
- `EV-MISC-03-180`

TODO markers:

- `MISC-01`
- `MISC-02`
- `MISC-03`

## Reviewer Workspace

### Official Evidence Summary

The linked official evidence entries document the claim recorded for `CLM-003`.

- Official claim: The Ballot Unit is described as the voter-facing candidate-selection interface.
- Evidence IDs: `EV-MISC-01-017`, `EV-MISC-01-018`, `EV-MISC-01-020`, `EV-MISC-02-012`, `EV-MISC-02-042`, `EV-MISC-02-053`, `EV-MISC-02-054`, `EV-MISC-02-058`, `EV-MISC-02-067`, `EV-MISC-02-076`, `EV-MISC-02-077`, `EV-MISC-02-089`, `EV-MISC-02-099`, `EV-MISC-02-138`, `EV-MISC-02-155`, `EV-MISC-03-020`, `EV-MISC-03-022`, `EV-MISC-03-086`, `EV-MISC-03-180`
- Source IDs: `MISC-01`, `MISC-02`, `MISC-03`
- Volumes referenced: Volume II, Volume III, Volume V

### Independent Technical Evidence

No independent technical evidence is integrated in this compact reviewer section for this claim. The evaluation is limited to the cited repository evidence and the completed reviewer finding supplied for integration.

### Technical Analysis

No additional technical analysis is added in this integration pass. The claim is treated within the descriptive or procedural scope stated in the claim traceability matrix.

### Assurance Assessment

Supported within the stated claim scope. The assurance distinction remains limited: the repository records official documentation and procedural descriptions, but this integration does not independently verify implementation effectiveness, deployment completeness, operational compliance, or resistance to all tampering scenarios.

### Evidence Gaps

No claim-specific evidence gaps were supplied for this compact evaluation beyond the repository validation flags already present in this package, including placeholder references, OCR verification flags, and TODO markers where listed.

### Auditor Questions

No claim-specific auditor questions were supplied for this compact evaluation.

### Preliminary Finding

**Status: Supported**

**Rationale:** The repository evidence package contains official-document evidence for the claim as worded in the claim traceability matrix. This finding supports the presence and traceability of the official claim within the cited source material. It does not convert documented procedure into demonstrated implementation, official assertion into independent verification, architecture into deployment assurance, OTP firmware into firmware authenticity, or procedural controls into proof that tampering is impossible.

### References

Repository references used by this review package:

- `MISC-01`
- `MISC-02`
- `MISC-03`

Supporting evidence entries:

- `EV-MISC-01-017`
- `EV-MISC-01-018`
- `EV-MISC-01-020`
- `EV-MISC-02-012`
- `EV-MISC-02-042`
- `EV-MISC-02-053`
- `EV-MISC-02-054`
- `EV-MISC-02-058`
- `EV-MISC-02-067`
- `EV-MISC-02-076`
- `EV-MISC-02-077`
- `EV-MISC-02-089`
- `EV-MISC-02-099`
- `EV-MISC-02-138`
- `EV-MISC-02-155`
- `EV-MISC-03-020`
- `EV-MISC-03-022`
- `EV-MISC-03-086`
- `EV-MISC-03-180`

Related report volumes: Volume II, Volume III, Volume V

Related findings recorded in repository metadata: `HWA-001`, `MEM-001`

Related trust assumptions recorded in repository metadata: None identified in repository metadata.

### Editorial Notes

Compact reviewer integration form used for this descriptive or procedural claim. No technical reassessment, claim split, or evidence reinterpretation was performed in this integration pass.

---

# CLM-004 Review Package

## Claim Information

Claim ID: CLM-004

Claim Title: The Control Unit is described as enabling poll operations, receiving/storing votes, and displaying totals or results.

Official Claim: The Control Unit is described as enabling poll operations, receiving/storing votes, and displaying totals or results.

Current CTM Status: Not Yet Evaluated

Volumes Referenced: Volume II, Volume III, Volume V

## Traceability

Evidence IDs:

- `EV-ECI-01-386`
- `EV-MISC-01-015`
- `EV-MISC-01-021`
- `EV-MISC-01-022`
- `EV-MISC-02-017`
- `EV-MISC-02-029`
- `EV-MISC-02-036`
- `EV-MISC-02-041`
- `EV-MISC-02-050`
- `EV-MISC-02-057`
- `EV-MISC-02-063`
- `EV-MISC-02-084`
- `EV-MISC-02-091`
- `EV-MISC-02-116`
- `EV-MISC-02-137`
- `EV-MISC-02-161`
- `EV-MISC-02-166`
- `EV-MISC-03-015`
- `EV-MISC-03-060`
- `EV-MISC-03-062`
- `EV-MISC-03-090`
- `EV-MISC-03-154`
- `EV-MISC-03-155`
- `EV-MISC-03-173`

Source IDs:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

Related Findings:

- `HWA-001`
- `MEM-001`
- `VVPAT-001`

Related Trust Assumptions:

- None explicitly identified in repository metadata.

## Official Evidence

### EV-ECI-01-386

- Evidence ID: `EV-ECI-01-386`
- Source ID: `ECI-01`
- Page Number: 148
- Exact extracted text:

```text
PART II- RESULT OF COUNTING
Sl. No. of Name of Number of votes Number of test votes to Number of
candidate candidate as displayed on be deducted as per item valid votes.
control unit 5 of Part I (3-4)
```

- Repository notes: Section Title: PART II- RESULT OF COUNTING; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-015

- Evidence ID: `EV-MISC-01-015`
- Source ID: `MISC-01`
- Page Number: 10
- Exact extracted text:

```text
1. What is EVM?
(Ballot Unit + Control Unit + VVPAT)
```

- Repository notes: Section Title: 1. What is EVM?; Topic: VVPAT; Hardware Description; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-021

- Evidence ID: `EV-MISC-01-021`
- Source ID: `MISC-01`
- Page Number: 17
- Exact extracted text:

```text
EVM – Control Unit – Front View
Power ON Lamp
Busy Lamp (Red)
(Green)
```

- Repository notes: Section Title: EVM – Control Unit – Front View; Topic: Hardware Description; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-022

- Evidence ID: `EV-MISC-01-022`
- Source ID: `MISC-01`
- Page Number: 18
- Exact extracted text:

```text
EVM – Control Unit – Display Section
Power ON Lamp (Green) Busy Lamp (Red)
```

- Repository notes: Section Title: EVM – Control Unit – Display Section; Topic: Hardware Description; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-02-017

- Evidence ID: `EV-MISC-02-017`
- Source ID: `MISC-02`
- Page Number: 10
- Exact extracted text:

```text
: ~
Bn
OPENING OF CARRYING CASES . a
6. The Ballot Units and Control Units are supplied in separate carrying cases. A carrying o
case can be opened by pressing the latches simultaneously, on both sides of the ;
handle, as shown in Open condition of CU and BU carrying cases (Fig. 1(A)).
7. Remove the units from the carrying cases carefully by using both hands. 7
CENTRE LATCH
Uy
al |
SIDE ° Ri las = | : ;
RR to tae \e ic al alll = SIDE
TOP = en ee pee A a
COVER aes TY oe So ae ee TOF
```

- Repository notes: Section Title: UNIT [F* Pitteddaul layla | ‘ tah CONTROL; Topic: Hardware Description; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-029

- Evidence ID: `EV-MISC-02-029`
- Source ID: `MISC-02`
- Page Number: 14
- Exact extracted text:

```text
SECTION LATCH
| FIG. 7 Side view of Control Unit
|
| [
```

- Repository notes: Section Title: Page 14; Topic: Hardware Description; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-036

- Evidence ID: `EV-MISC-02-036`
- Source ID: `MISC-02`
- Page Number: 17
- Exact extracted text:

```text
|
! iis
|
23. In the ballot section, there are two buttons - a blue ‘Total’ button, a large blue
| ‘Ballot’ button and a buzzer as indicated in Fig. 11.
; [> OPENING FOR
pa BUZZER
TOTAL BUTTON | =
os BALLOT BUTTON
=
Control Unit .
|
FIG. 11 View of Ballot Section of Control Unit
i 24. The rear side portion of the Control Unit has also a compartment with a cover. This
```

- Repository notes: Section Title: Page 17; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-041

- Evidence ID: `EV-MISC-02-041`
- Source ID: `MISC-02`
- Page Number: 18
- Exact extracted text:

```text
(c) Indicates the Control Unit is not fit for use
ERROR
iF
. !
i
3 a .
```

- Repository notes: Section Title: (c) Indicates the Control Unit is not fit for use; Topic: Hardware Description; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-050

- Evidence ID: `EV-MISC-02-050`
- Source ID: `MISC-02`
- Page Number: 21
- Exact extracted text:

```text
mm 2 das
NOTE : 1. Real Time Clock (RTC) is set for IST (Indian Standard Time)
at the factory before dispatch.
2. During the preparation of the machine for the Election, the
Control Unit Date / Time has to be checked. The time
should be within the tolerance range of +5 minutes of the
local time.
| 35. The EVM will maintain time with an accuracy of +1 minute
j month. However, if drastic change in the time is observed
| which is more than the expected deviation based on the
| above accuracy specification, then the machine has to be
sent to M/s BEL, Bangalore for calibration.
4. If the Time and Date are within the specified limits, the Date
and Time can be reset to the Local Time with the help of the
```

- Repository notes: Section Title: Time Initializer Unit provided to the Commission (Procedure; Topic: Hardware Description; Testing / Preparation; Manufacturing / Firmware; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-057

- Evidence ID: `EV-MISC-02-057`
- Source ID: `MISC-02`
- Page Number: 22
- Exact extracted text:

```text
| recorded for the candidate of his / her choice. At the same time, ‘beep’ sound
emanates from the Control Unit informing all present in the polling station that
the vote has been recorded. The candidate lamp is ON and a ‘beep’ sound is
heard for 5 seconds. After the completion of the voting process ‘Busy’ lamp on
the CU goes OFF.
```

- Repository notes: Section Title: i. Against each candidate’s name and symbol, there is a blue button, the access; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-063

- Evidence ID: `EV-MISC-02-063`
- Source ID: `MISC-02`
- Page Number: 22
- Exact extracted text:

```text
| When this button is pressed, the ‘Busy’ lamp in the Control Unit and the
P}
```

- Repository notes: Section Title: i. Against each candidate’s name and symbol, there is a blue button, the access; Topic: Hardware Description; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-084

- Evidence ID: `EV-MISC-02-084`
- Source ID: `MISC-02`
- Page Number: 30
- Exact extracted text:

```text
position. It will give a ‘beep’ sound and the ‘ON’ lamp (Fig. 6) on the Display :
section of the Control Unit will glow GREEN. b]
|
```

- Repository notes: Section Title: SETTING THE NUMBER OF CONTESTING CANDIDATES; Topic: Hardware Description; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-091

- Evidence ID: `EV-MISC-02-091`
- Source ID: `MISC-02`
- Page Number: 32
- Exact extracted text:

```text
does not fall on any part of the Control Unit.
15. Put back the Ballot Unit and the Control Unit in their respective carrying cases. They are
ready for transportation to the Polling Station.
```

- Repository notes: Section Title: as per the set value. Next, switch ‘OFF’ the EVM and disconnect the interconnecting; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-116

- Evidence ID: `EV-MISC-02-116`
- Source ID: `MISC-02`
- Page Number: 41
- Exact extracted text:

```text
| PUIES - 26
|
|
PROCEDURE AT THE CLOSE OF POLL
| 15. After the hour fixed for the close of the poll and the last voter has recorded his / her
| vote, the EVM has to be closed so that no further recording of votes in the machine is
| possible. For that purpose, perform the following operations :
;
```

- Repository notes: Section Title: (a) Open the compartment at the rear of the Control Unit in the manner as explained; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-137

- Evidence ID: `EV-MISC-02-137`
- Source ID: `MISC-02`
- Page Number: 47
- Exact extracted text:

```text
11. Put back the Control Unit in its carrying case, which may then be kept in the bigger
storage case. :
```

- Repository notes: Section Title: the ‘Result’ button for the first time the display sequence starts with ‘COMPUTING; Topic: Hardware Description; Memory / Storage; Related Findings: HWA-001, MEM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-161

- Evidence ID: `EV-MISC-02-161`
- Source ID: `MISC-02`
- Page Number: 53
- Exact extracted text:

```text
it 1. The bulk carrying cases have to be arranged as shown in Fig. 22 (LAYOUT
i OF STORE). They can be placed one after the other as shown in Fig. 22.
| 2. The boxes can be stacked one above the other up to a maximum of four
Nos. with a wooden platform as shown in Fig. 23 (WOODEN PLATFORM). We
do not recommend the usage of tarpaulin for the floor.
| 5. Ballot Units and Control Units should be kept in separate bays for easy
| identification and movement.
4. Fire extinguishers should be kept fixed to the sidewalls for every 15 meters.
| 5. The building / walls should be strong enough to withstand attacks from rodents.
| 6. — The inner side of walls and floor should be cleanly maintained to avoid insects
| and white ants. ,
Bs In places where there is possibility of temperature going below O degree Celsius,
it is advisable to insulate the walls by Thermocole.
8. Storage should be such that the boxes are not exposed to direct sunlight. .
```

- Repository notes: Section Title: Page 53; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Memory / Storage; Manufacturing / Firmware; Related Findings: HWA-001, MEM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-166

- Evidence ID: `EV-MISC-02-166`
- Source ID: `MISC-02`
- Page Number: 56
- Exact extracted text:

```text
. check whether the control unit is in the KESULT state or not. Time can be set :
only in the RESULT state.)
```

- Repository notes: Section Title: . check whether the control unit is in the KESULT state or not. Time can be set :; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-015

- Evidence ID: `EV-MISC-03-015`
- Source ID: `MISC-03`
- Page Number: 11
- Exact extracted text:

```text
f
sas
|
The battery (power pack) for EVM will be supplied separately by the manufacturer (To be :
installed in Control Unit and Ballot Unit) (Refer Fig. 2(A)).
I
Ca ill SOCKET |
CATE PE ARRAN ne
a ae
ASTTERY ‘AeSeat BATTERY
(POWER PACK) OWER PACK
TOP VIEW mn
BOTTOM VIEW
FIG. 2(A) - Battery (Power Pack) of EVM
```

- Repository notes: Section Title: BALLOT UNIT; Topic: Hardware Description; Manufacturing / Firmware; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-060

- Evidence ID: `EV-MISC-03-060`
- Source ID: `MISC-03`
- Page Number: 34
- Exact extracted text:

```text
= —
i. ie a
(VI) OTHER MESSAGES :
Indicates a button on the Control Unit has been pressed out of sequence.
| Indicates Memory Error in the Control Unit.
ERROR
Indicates that the maximum number of veters (2000) for which the machine is designed
has been polled.
Indicates the Print operation is under progress.
| Indicates that the RTC time and date is not OK.
CLOEK ERROR
Indicates that the Control Unit cannot be used further,
INOPERAT IVE
Af Ne 84 NZ NS A
```

- Repository notes: Section Title: Page 34; Topic: Hardware Description; Vote Recording / Counting; Memory / Storage; Related Findings: HWA-001, MEM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-062

- Evidence ID: `EV-MISC-03-062`
- Source ID: `MISC-03`
- Page Number: 35
- Exact extracted text:

```text
; -28-
BEEP TONES
34, Whenever the Control Unit displays any information a buzzer in the Unit gives a ‘beep’
sound. As explained below, the duration of the ‘beep’ sound varies according to the
nature of information displayed :
```

- Repository notes: Section Title: Page 35; Topic: Hardware Description; Manufacturing / Firmware; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-090

- Evidence ID: `EV-MISC-03-090`
- Source ID: `MISC-03`
- Page Number: 44
- Exact extracted text:

```text
cee
=a
| SSS PLUG
BOTTOM SURFACE
$ OF BATTERY (POWER PACK)
FIG. 21 - Installing the battery (power pack) in Control unit
NOTE: tis advisable always fo use new battery (power pack) at the start of
polling.
]
```

- Repository notes: Section Title: Page 44; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-154

- Evidence ID: `EV-MISC-03-154`
- Source ID: `MISC-03`
- Page Number: 69
- Exact extracted text:

```text
12. Put back the Control Unit in its carrying case, which may then be kept in the bigger
storage case.
```

- Repository notes: Section Title: After result operation, if CLOSE key or BALLOT key or PRINT + KESULT key or PRINT +; Topic: Hardware Description; Memory / Storage; Related Findings: HWA-001, MEM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-155

- Evidence ID: `EV-MISC-03-155`
- Source ID: `MISC-03`
- Page Number: 69
- Exact extracted text:

```text
13. All such storage cases containing the Ballot Units and Control Units shall then be ready
for transportation to District Treasury / storage place for safe custody in due course.
```

- Repository notes: Section Title: After result operation, if CLOSE key or BALLOT key or PRINT + KESULT key or PRINT +; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Memory / Storage; Related Findings: HWA-001, MEM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-173

- Evidence ID: `EV-MISC-03-173`
- Source ID: `MISC-03`
- Page Number: 73
- Exact extracted text:

```text
; 6. No response to ‘Total’ ‘Busy’ lamp is ‘ON’ Allow the voter to record his /
button in the Control Unit her vote. Once the vote is
```

- Repository notes: Section Title: a) When ‘Cand. Set’ ‘Ballot’ or ‘Close’ button EVM accepts ‘Cand. Set’ button; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

## Source Inventory

### ECI-01

- Source ID: `ECI-01`
- Repository filename: `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Reference identifier: `ECI-01`
- Reference row: | ECI-01 | Manual on Electronic Voting Machine and VVPAT | `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf` | ECI, inferred from filename | TODO | TODO | Metadata not yet verified. |

### MISC-01

- Source ID: `MISC-01`
- Repository filename: `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Reference identifier: `MISC-01`
- Reference row: | MISC-01 | Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail | `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

### MISC-02

- Source ID: `MISC-02`
- Repository filename: `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf`
- Reference identifier: `MISC-02`
- Reference row: | MISC-02 | Electronic Voting Machine Mk IV Instruction Manual | `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

### MISC-03

- Source ID: `MISC-03`
- Repository filename: `sources/official/EVM Multipost.pdf`
- Reference identifier: `MISC-03`
- Reference row: | MISC-03 | EVM Multipost | `sources/official/EVM Multipost.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

## Relevant Source Extracts

- Official evidence excerpts already present in the repository are included above under `Official Evidence`.
- No separate repository source-excerpt file was identified for this claim.
- Original source reference: `ECI-01` -> `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Original source reference: `MISC-01` -> `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Original source reference: `MISC-02` -> `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf`
- Original source reference: `MISC-03` -> `sources/official/EVM Multipost.pdf`

## Cross References

Related claims:

- None explicitly identified in repository metadata.

Related findings:

- `HWA-001`
- `MEM-001`
- `VVPAT-001`

Related trust assumptions:

- None explicitly identified in repository metadata.

Related appendices:

- None explicitly identified in repository metadata.

Related report sections:

- Volume II: System Architecture and Trust Model (line 329)
- Volume III: Hardware Architecture Assessment (line 739)
- Volume V: Digital Vote Recording Architecture (line 1378)

## Repository Validation

Missing evidence:

- None.

Missing source IDs:

- None.

Missing report sections:

- None.

Placeholder references:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

OCR verification flags:

- `EV-MISC-02-017`
- `EV-MISC-02-029`
- `EV-MISC-02-036`
- `EV-MISC-02-041`
- `EV-MISC-02-050`
- `EV-MISC-02-057`
- `EV-MISC-02-063`
- `EV-MISC-02-084`
- `EV-MISC-02-091`
- `EV-MISC-02-116`
- `EV-MISC-02-137`
- `EV-MISC-02-161`
- `EV-MISC-02-166`
- `EV-MISC-03-015`
- `EV-MISC-03-060`
- `EV-MISC-03-062`
- `EV-MISC-03-090`
- `EV-MISC-03-154`
- `EV-MISC-03-155`
- `EV-MISC-03-173`

TODO markers:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

## Reviewer Workspace

### Official Evidence Summary

The linked official evidence entries document the claim recorded for `CLM-004`.

- Official claim: The Control Unit is described as enabling poll operations, receiving/storing votes, and displaying totals or results.
- Evidence IDs: `EV-ECI-01-386`, `EV-MISC-01-015`, `EV-MISC-01-021`, `EV-MISC-01-022`, `EV-MISC-02-017`, `EV-MISC-02-029`, `EV-MISC-02-036`, `EV-MISC-02-041`, `EV-MISC-02-050`, `EV-MISC-02-057`, `EV-MISC-02-063`, `EV-MISC-02-084`, `EV-MISC-02-091`, `EV-MISC-02-116`, `EV-MISC-02-137`, `EV-MISC-02-161`, `EV-MISC-02-166`, `EV-MISC-03-015`, `EV-MISC-03-060`, `EV-MISC-03-062`, `EV-MISC-03-090`, `EV-MISC-03-154`, `EV-MISC-03-155`, `EV-MISC-03-173`
- Source IDs: `ECI-01`, `MISC-01`, `MISC-02`, `MISC-03`
- Volumes referenced: Volume II, Volume III, Volume V

### Independent Technical Evidence

No independent technical evidence is integrated in this compact reviewer section for this claim. The evaluation is limited to the cited repository evidence and the completed reviewer finding supplied for integration.

### Technical Analysis

No additional technical analysis is added in this integration pass. The claim is treated within the descriptive or procedural scope stated in the claim traceability matrix.

### Assurance Assessment

Supported within the stated claim scope. The assurance distinction remains limited: the repository records official documentation and procedural descriptions, but this integration does not independently verify implementation effectiveness, deployment completeness, operational compliance, or resistance to all tampering scenarios.

### Evidence Gaps

No claim-specific evidence gaps were supplied for this compact evaluation beyond the repository validation flags already present in this package, including placeholder references, OCR verification flags, and TODO markers where listed.

### Auditor Questions

No claim-specific auditor questions were supplied for this compact evaluation.

### Preliminary Finding

**Status: Supported**

**Rationale:** The repository evidence package contains official-document evidence for the claim as worded in the claim traceability matrix. This finding supports the presence and traceability of the official claim within the cited source material. It does not convert documented procedure into demonstrated implementation, official assertion into independent verification, architecture into deployment assurance, OTP firmware into firmware authenticity, or procedural controls into proof that tampering is impossible.

### References

Repository references used by this review package:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

Supporting evidence entries:

- `EV-ECI-01-386`
- `EV-MISC-01-015`
- `EV-MISC-01-021`
- `EV-MISC-01-022`
- `EV-MISC-02-017`
- `EV-MISC-02-029`
- `EV-MISC-02-036`
- `EV-MISC-02-041`
- `EV-MISC-02-050`
- `EV-MISC-02-057`
- `EV-MISC-02-063`
- `EV-MISC-02-084`
- `EV-MISC-02-091`
- `EV-MISC-02-116`
- `EV-MISC-02-137`
- `EV-MISC-02-161`
- `EV-MISC-02-166`
- `EV-MISC-03-015`
- `EV-MISC-03-060`
- `EV-MISC-03-062`
- `EV-MISC-03-090`
- `EV-MISC-03-154`
- `EV-MISC-03-155`
- `EV-MISC-03-173`

Related report volumes: Volume II, Volume III, Volume V

Related findings recorded in repository metadata: `HWA-001`, `MEM-001`, `VVPAT-001`

Related trust assumptions recorded in repository metadata: None identified in repository metadata.

### Editorial Notes

Compact reviewer integration form used for this descriptive or procedural claim. No technical reassessment, claim split, or evidence reinterpretation was performed in this integration pass.

---

# CLM-005 Review Package

## Claim Information

Claim ID: CLM-005

Claim Title: The VVPAT is described as providing a voter-verifiable paper record or paper-slip mechanism.

Official Claim: The VVPAT is described as providing a voter-verifiable paper record or paper-slip mechanism.

Current CTM Status: Not Yet Evaluated

Volumes Referenced: Volume II, Volume V

## Traceability

Evidence IDs:

- `EV-ECI-01-001`
- `EV-ECI-01-009`
- `EV-ECI-01-035`
- `EV-ECI-01-241`
- `EV-ECI-01-243`
- `EV-ECI-01-246`
- `EV-ECI-01-255`
- `EV-ECI-01-272`
- `EV-ECI-01-337`
- `EV-ECI-01-376`
- `EV-ECI-01-397`
- `EV-MISC-01-001`
- `EV-MISC-01-005`
- `EV-MISC-01-019`
- `EV-MISC-01-027`
- `EV-MISC-01-028`
- `EV-MISC-01-029`
- `EV-MISC-01-030`
- `EV-MISC-01-031`
- `EV-MISC-01-032`
- `EV-MISC-01-057`

Source IDs:

- `ECI-01`
- `MISC-01`

Related Findings:

- `HWA-001`
- `VVPAT-001`

Related Trust Assumptions:

- None explicitly identified in repository metadata.

## Official Evidence

### EV-ECI-01-001

- Evidence ID: `EV-ECI-01-001`
- Source ID: `ECI-01`
- Page Number: 3
- Exact extracted text:

```text
The use of Electronic Voting Machines (EVM) has revolutionized the Electoral System
and introduction of Voter Verifiable Paper Audit Trail (VVPAT) system has provided greater
transparency to the pollprocess.
```

- Repository notes: Section Title: The use of Electronic Voting Machines (EVM) has revolutionized the Electoral System; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-009

- Evidence ID: `EV-ECI-01-009`
- Source ID: `ECI-01`
- Page Number: 7
- Exact extracted text:

```text
PART – I
(From Non-Election period to First Random-
ization of EVMs & VVPATs)
```

- Repository notes: Section Title: Page 7; Topic: VVPAT; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-035

- Evidence ID: `EV-ECI-01-035`
- Source ID: `ECI-01`
- Page Number: 16
- Exact extracted text:

```text
Provide the list of randomized BUs, CUs and VVPATs to each recognized political party
and obtain written acknowledgement.
```

- Repository notes: Section Title: Provide the list of randomized BUs, CUs and VVPATs to each recognized political party; Topic: VVPAT; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-241

- Evidence ID: `EV-ECI-01-241`
- Source ID: `ECI-01`
- Page Number: 75
- Exact extracted text:

```text
PART – III
(Introduction of EVM & VVPAT)
```

- Repository notes: Section Title: INTRODUCTION OF EVMs AND VVPATs; Topic: VVPAT; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-243

- Evidence ID: `EV-ECI-01-243`
- Source ID: `ECI-01`
- Page Number: 76
- Exact extracted text:

```text
CHAPTER – 17
INTRODUCTION
ELECTRONIC VOTING MACHINE (EVM) & VOTER VERIFIABLE PAPER AUDIT
TRAIL (VVPAT)
```

- Repository notes: Section Title: CU VVPAT BU; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-246

- Evidence ID: `EV-ECI-01-246`
- Source ID: `ECI-01`
- Page Number: 77
- Exact extracted text:

```text
FLOW CHART
USE OF EVMS/VVPATS IN ELECTIONS
```

- Repository notes: Section Title: Polling Parties; Topic: VVPAT; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-255

- Evidence ID: `EV-ECI-01-255`
- Source ID: `ECI-01`
- Page Number: 80
- Exact extracted text:

```text
CHAPTER – 18
LEGAL PROVISION FOR THE USE OF EVMs & VVPATs
18.1 The Electronic Voting Machines were used for the first time during the General Election
to the Kerala Legislative Assembly held from Parur Assembly Constituency in May, 1982 at 50
polling stations. Thereafter, these machines were used in ten other constituencies in 1982-83.
After 1983, the EVMs could not be used, as in the Election Appeal arising out of the election
petition relating to the use of the machines in the election from Parur Assembly Constituency in
Kerala, the Supreme Court ruled that there should be specific provision in the law providing for
use of EVMs in elections.
Thereupon, the Election Commission of India recommended to the Government of India to
amend the law suitably to provide legal sanction for the use of EVMs.
In December, 1988 a new section 61A was inserted in the Representation of the People Act, 1951,
empowering the Election Commission of India to use Electronic Voting Machines in elections,
which reads as under -
```

- Repository notes: Section Title: a) any ballot box used at a polling station or at a place fixed for the poll is unlawfully taken; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-272

- Evidence ID: `EV-ECI-01-272`
- Source ID: `ECI-01`
- Page Number: 86
- Exact extracted text:

```text
(3) The elector shall thereafter forthwith—
(a) proceed to the voting compartment;
(b) record his vote by pressing the button on the balloting unit against the name and symbol of
the candidate for whom he intends to vote; and
(c) come out of the voting compartment and leave the polling station:
Provided that where printer for paper trail is used, upon casting the vote by
pressing the button under clause (b), the elector shall be able to view through the
transparent window of the printer, kept alongwith the balloting unit inside the voting
compartment, the printed paper slip showing the serial no, name and the symbol of
the candidate for whom he has cast his vote before such paper slip gets cut and drops
in the drop box of the printer”.
(4) Every elector shall vote without undue delay.
(5) No elector shall be allowed to enter the voting compartment when another elector is inside it.
(6) If an elector who has been permitted to vote under rule 49L or rule 49P refuses after
```

- Repository notes: Section Title: warning given by the presiding officer to observe the procedure laid down in sub-rule (3) of; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-337

- Evidence ID: `EV-ECI-01-337`
- Source ID: `ECI-01`
- Page Number: 122
- Exact extracted text:

```text
dling polled EVMs has been made?
7. Whether one of the counting table inside the counting hall has been ear- Yes/No
marked as VVPAT Counting Booth (VCB) for counting of VVPAT paper
slips?
8. Whether VCB has been wire-mashed just like a Bank Cashier Cabin so that Yes/No
no VVPAT slips can be accessed by any unauthorised person?
9. Whether you have seen the complete mock drill of counting of VVPAT with Yes/No
atleast 500 VVPAT slips?
10. Whether you are satisfied with arrangements at Counting Centre? Yes/No
```

- Repository notes: Section Title: 1. Whether Counting Hall is spacious to accommodate infrastructure, officials Yes/No; Topic: VVPAT; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-376

- Evidence ID: `EV-ECI-01-376`
- Source ID: `ECI-01`
- Page Number: 142
- Exact extracted text:

```text
No. of Votes Cast
Name of Candidate Discrepancy if any
As per EVM As per Paper Slips
1.
```

- Repository notes: Section Title: Mandatory verification of paper slips of VVPAT of 01 randomly; Topic: VVPAT; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-397

- Evidence ID: `EV-ECI-01-397`
- Source ID: `ECI-01`
- Page Number: 153
- Exact extracted text:

```text
Sl. No. and Unique ID of units replaced at Unique ID of units provided to Sign of the
No. name of polling station polling station Presiding
Officer
Polling
Station Unique Unique Unique Unique Unique Unique
ID of ID of ID of ID of ID of ID of
BU CU VVPAT BU CU VVPAT
```

- Repository notes: Section Title: (c) At the time of deposition of EVMs and VVPATs at Reception Centre; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-001

- Evidence ID: `EV-MISC-01-001`
- Source ID: `MISC-01`
- Page Number: 1
- Exact extracted text:

```text
Electronic Voting Machine(EVM) & Voter
Verifiable Paper Audit Trail (VVPAT)
```

- Repository notes: Section Title: Electronic Voting Machine(EVM) & Voter; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-005

- Evidence ID: `EV-MISC-01-005`
- Source ID: `MISC-01`
- Page Number: 6
- Exact extracted text:

```text
Introduction
The use of Electronic Voting Machines has revolutionized the
Electoral System and introduction of Voter Verifiable Paper
Audit Trail system has provided greater transparency to the
poll process.
```

- Repository notes: Section Title: This Session on Electronic Voting Machine and VVPAT will; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-019

- Evidence ID: `EV-MISC-01-019`
- Source ID: `MISC-01`
- Page Number: 14
- Exact extracted text:

```text
VVPAT- Allows the voters to
verify that their votes are cast
as intended.
```

- Repository notes: Section Title: VVPAT; Topic: VVPAT; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-027

- Evidence ID: `EV-MISC-01-027`
- Source ID: `MISC-01`
- Page Number: 21
- Exact extracted text:

```text
VOTER VERIFIABLE
PAPER AUDIT TRAIL
(VVPAT)
```

- Repository notes: Section Title: Page 21; Topic: VVPAT; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-028

- Evidence ID: `EV-MISC-01-028`
- Source ID: `MISC-01`
- Page Number: 22
- Exact extracted text:

```text
VVPAT- Allows the voters to verify that
their votes are cast as intended.
```

- Repository notes: Section Title: VVPAT; Topic: VVPAT; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-029

- Evidence ID: `EV-MISC-01-029`
- Source ID: `MISC-01`
- Page Number: 25
- Exact extracted text:

```text
VVPAT
 Voter Verifiable Paper Audit Trail is an independent system, attached with the Electronic Voting Machines, that allows
the voters to verify that their votes are cast as intended.
```

- Repository notes: Section Title: VVPAT; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-030

- Evidence ID: `EV-MISC-01-030`
- Source ID: `MISC-01`
- Page Number: 25
- Exact extracted text:

```text
 When a vote is cast, the elector shall be able to view through the transparent window of the VVPAT, the printed paper
slip showing the serial no, name and the symbol of the candidate of his choice.
```

- Repository notes: Section Title: VVPAT; Topic: VVPAT; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-031

- Evidence ID: `EV-MISC-01-031`
- Source ID: `MISC-01`
- Page Number: 25
- Exact extracted text:

```text
 The slip is visible through the VVPAT window after which it automatically gets cut and falls in the sealed drop box of
the VVPAT.
```

- Repository notes: Section Title: VVPAT; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-032

- Evidence ID: `EV-MISC-01-032`
- Source ID: `MISC-01`
- Page Number: 25
- Exact extracted text:

```text
 Since June 2017, VVPATs are being used in all Elections.
```

- Repository notes: Section Title: VVPAT; Topic: VVPAT; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-057

- Evidence ID: `EV-MISC-01-057`
- Source ID: `MISC-01`
- Page Number: 40
- Exact extracted text:

```text
ADMINISTRATIVE
SAFEGUARDS
SECURE HANDLING & MANAGEMENT OF
EVMS/VVPATs
```

- Repository notes: Section Title: Page 40; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

## Source Inventory

### ECI-01

- Source ID: `ECI-01`
- Repository filename: `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Reference identifier: `ECI-01`
- Reference row: | ECI-01 | Manual on Electronic Voting Machine and VVPAT | `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf` | ECI, inferred from filename | TODO | TODO | Metadata not yet verified. |

### MISC-01

- Source ID: `MISC-01`
- Repository filename: `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Reference identifier: `MISC-01`
- Reference row: | MISC-01 | Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail | `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

## Relevant Source Extracts

- Official evidence excerpts already present in the repository are included above under `Official Evidence`.
- No separate repository source-excerpt file was identified for this claim.
- Original source reference: `ECI-01` -> `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Original source reference: `MISC-01` -> `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`

## Cross References

Related claims:

- None explicitly identified in repository metadata.

Related findings:

- `HWA-001`
- `VVPAT-001`

Related trust assumptions:

- None explicitly identified in repository metadata.

Related appendices:

- None explicitly identified in repository metadata.

Related report sections:

- Volume II: System Architecture and Trust Model (line 329)
- Volume V: Digital Vote Recording Architecture (line 1378)

## Repository Validation

Missing evidence:

- None.

Missing source IDs:

- None.

Missing report sections:

- None.

Placeholder references:

- `ECI-01`
- `MISC-01`

OCR verification flags:

- None.

TODO markers:

- `ECI-01`
- `MISC-01`

## Reviewer Workspace

### Official Evidence Summary

The linked official evidence entries document the claim recorded for `CLM-005`.

- Official claim: The VVPAT is described as providing a voter-verifiable paper record or paper-slip mechanism.
- Evidence IDs: `EV-ECI-01-001`, `EV-ECI-01-009`, `EV-ECI-01-035`, `EV-ECI-01-241`, `EV-ECI-01-243`, `EV-ECI-01-246`, `EV-ECI-01-255`, `EV-ECI-01-272`, `EV-ECI-01-337`, `EV-ECI-01-376`, `EV-ECI-01-397`, `EV-MISC-01-001`, `EV-MISC-01-005`, `EV-MISC-01-019`, `EV-MISC-01-027`, `EV-MISC-01-028`, `EV-MISC-01-029`, `EV-MISC-01-030`, `EV-MISC-01-031`, `EV-MISC-01-032`, `EV-MISC-01-057`
- Source IDs: `ECI-01`, `MISC-01`
- Volumes referenced: Volume II, Volume V

### Independent Technical Evidence

No independent technical evidence is integrated in this compact reviewer section for this claim. The evaluation is limited to the cited repository evidence and the completed reviewer finding supplied for integration.

### Technical Analysis

No additional technical analysis is added in this integration pass. The claim is treated within the descriptive or procedural scope stated in the claim traceability matrix.

### Assurance Assessment

Supported within the stated claim scope. The assurance distinction remains limited: the repository records official documentation and procedural descriptions, but this integration does not independently verify implementation effectiveness, deployment completeness, operational compliance, or resistance to all tampering scenarios.

### Evidence Gaps

No claim-specific evidence gaps were supplied for this compact evaluation beyond the repository validation flags already present in this package, including placeholder references, OCR verification flags, and TODO markers where listed.

### Auditor Questions

No claim-specific auditor questions were supplied for this compact evaluation.

### Preliminary Finding

**Status: Supported**

**Rationale:** The repository evidence package contains official-document evidence for the claim as worded in the claim traceability matrix. This finding supports the presence and traceability of the official claim within the cited source material. It does not convert documented procedure into demonstrated implementation, official assertion into independent verification, architecture into deployment assurance, OTP firmware into firmware authenticity, or procedural controls into proof that tampering is impossible.

### References

Repository references used by this review package:

- `ECI-01`
- `MISC-01`

Supporting evidence entries:

- `EV-ECI-01-001`
- `EV-ECI-01-009`
- `EV-ECI-01-035`
- `EV-ECI-01-241`
- `EV-ECI-01-243`
- `EV-ECI-01-246`
- `EV-ECI-01-255`
- `EV-ECI-01-272`
- `EV-ECI-01-337`
- `EV-ECI-01-376`
- `EV-ECI-01-397`
- `EV-MISC-01-001`
- `EV-MISC-01-005`
- `EV-MISC-01-019`
- `EV-MISC-01-027`
- `EV-MISC-01-028`
- `EV-MISC-01-029`
- `EV-MISC-01-030`
- `EV-MISC-01-031`
- `EV-MISC-01-032`
- `EV-MISC-01-057`

Related report volumes: Volume II, Volume V

Related findings recorded in repository metadata: `HWA-001`, `VVPAT-001`

Related trust assumptions recorded in repository metadata: None identified in repository metadata.

### Editorial Notes

Compact reviewer integration form used for this descriptive or procedural claim. No technical reassessment, claim split, or evidence reinterpretation was performed in this integration pass.

---

# CLM-006 Review Package

## Claim Information

Claim ID: CLM-006

Claim Title: Official material states secured-design features including standalone operation, no wireless/RF connectivity, OTP software, dynamic coding, and key/date-time stamping.

Official Claim: Official material states secured-design features including standalone operation, no wireless/RF connectivity, OTP software, dynamic coding, and key/date-time stamping.

Current CTM Status: Not Yet Evaluated

Volumes Referenced: Volume III, Volume IV, Volume V

## Traceability

Evidence IDs:

- `EV-MISC-01-052`
- `EV-MISC-01-053`
- `EV-MISC-01-088`

Source IDs:

- `MISC-01`

Related Findings:

- `COM-001`
- `HWA-001`
- `VVPAT-001`

Related Trust Assumptions:

- None explicitly identified in repository metadata.

## Official Evidence

### EV-MISC-01-052

- Evidence ID: `EV-MISC-01-052`
- Source ID: `MISC-01`
- Page Number: 38
- Exact extracted text:

```text
1. TECHNICAL SECURITY
SECURED DESIGN FEATURES
EVMs are designed to be 100% secure.
1. ECI EVMs are standalone machines and cannot be connected to any other device either through wire or wirelessly. A
CU can be connected only to a BU and VVPAT.
2. EVM has No radio frequency transmission capability, ruling out wireless connection through wifi, bluetooth, etc.
3. The microcontroller chip on which the software is fused is one time programmable ruling out any possibility of re-
programming. The transmission of signals from BU to CU is encrypted dynamically. This means every time even
same button is pressed in BU the signal is transmitted with a different encryption formula, ruling out any possibility
of reverse engineering of software code.
4. There is also another feature of date and time stamping of every key pressed. This helps in giving a complete audit of
keys pressed.
```

- Repository notes: Section Title: 1. TECHNICAL SECURITY; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Communication; Related Findings: HWA-001, COM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-053

- Evidence ID: `EV-MISC-01-053`
- Source ID: `MISC-01`
- Page Number: 38
- Exact extracted text:

```text
No Radio
Frequency
transmission or One Time Dynamic
Standalone Programma Coding Date and Time
reception
Machine of Key Stamping of
possible: ble (OTP)
Press every key press
No wireless chip:
communication Software cannot
be modified
possible 38
```

- Repository notes: Section Title: 1. TECHNICAL SECURITY; Topic: Hardware Description; Communication; Manufacturing / Firmware; Related Findings: HWA-001, COM-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-088

- Evidence ID: `EV-MISC-01-088`
- Source ID: `MISC-01`
- Page Number: 63
- Exact extracted text:

```text
 Hence, till candidate setting no one (not even RO/DEO/CEO/Commission)
knows which button on which BU will be assigned to which candidate,
making even an attempt to tamper absolutely futile.
```

- Repository notes: Section Title: 4.RANDOMIZATION; Topic: Hardware Description; Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

## Source Inventory

### MISC-01

- Source ID: `MISC-01`
- Repository filename: `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Reference identifier: `MISC-01`
- Reference row: | MISC-01 | Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail | `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

## Relevant Source Extracts

- Official evidence excerpts already present in the repository are included above under `Official Evidence`.
- No separate repository source-excerpt file was identified for this claim.
- Original source reference: `MISC-01` -> `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`

## Cross References

Related claims:

- None explicitly identified in repository metadata.

Related findings:

- `COM-001`
- `HWA-001`
- `VVPAT-001`

Related trust assumptions:

- None explicitly identified in repository metadata.

Related appendices:

- None explicitly identified in repository metadata.

Related report sections:

- Volume III: Hardware Architecture Assessment (line 739)
- Volume IV: Trust Model and Security Assumptions (line 1044)
- Volume V: Digital Vote Recording Architecture (line 1378)

Related evaluation document:

- `claim-evaluations.md` contains an evaluation section for this Claim ID.

## Repository Validation

Missing evidence:

- None.

Missing source IDs:

- None.

Missing report sections:

- None.

Placeholder references:

- `MISC-01`

OCR verification flags:

- None.

TODO markers:

- `EV-MISC-01-088`
- `MISC-01`

## Reviewer Workspace

### Official Evidence Summary

#### EV-MISC-01-052 — Page 38

The official training material describes ECI EVMs as standalone machines that cannot connect to other devices by wire or wirelessly, except that a Control Unit may connect to a Ballot Unit and VVPAT. It states that the EVM has no radio-frequency transmission capability. It further states that software is fused into a One-Time Programmable microcontroller, that BU-to-CU signals are dynamically encrypted, and that every key press is date-and-time stamped.

The same passage goes beyond describing implementation and makes strong assurance conclusions. It says OTP rules out reprogramming, dynamic encryption rules out reverse engineering of the software code, and the timestamp record provides a complete audit of keys pressed.

#### EV-MISC-01-053 — Page 38

This evidence entry appears to be text extracted from an accompanying diagram. It repeats the page’s design labels: standalone machine, no radio transmission or reception, OTP chip, dynamic coding, and date/time stamping. The extraction is fragmented and should be visually checked before being quoted in the final report.

#### EV-MISC-01-088 — Page 63

The official material states that, until candidate setting, no election authority knows which candidate will be assigned to which Ballot Unit button and concludes that this makes an attempt to tamper “absolutely futile.”

This is principally a procedural-randomization claim, not proof of the technical properties listed on page 38. It should ultimately be separated from CLM-006 or treated as contextual supporting evidence rather than direct evidence of standalone, OTP, RF, protocol, or logging properties.

### Independent Technical Evidence

The 2010 ACM paper examined a genuine ECIL EVM manufactured in 2003. It therefore provides direct evidence about an earlier-generation machine, not direct laboratory validation of the present Mk III/Mk IV EVM-VVPAT configuration.

The researchers found that the examined Control Unit and Ballot Unit communicated through a fixed cable. They described the Ballot Unit as a simple wired peripheral and did not identify a radio interface in the authentic unit they inspected. This is consistent with a standalone, wired architecture for that model.

The examined machine used firmware permanently recorded in internal mask ROM. The authors stated that this prevented electronic reprogramming, but also found no mechanism for extracting or verifying firmware integrity. They explained that immutability after manufacture does not establish that the originally programmed firmware was authentic or correct.

The paper did not validate the current official claim of dynamically encrypted BU-to-CU communication. For the examined model, it described a wired query-and-response protocol implemented through programmable logic devices. It also observed that the connected boards did not authenticate one another and demonstrated that trusted internal interfaces could be intercepted or replaced.

The researchers demonstrated that the absence of RF capability in an authentic EVM does not establish that a deployed machine cannot contain unauthorized RF hardware. Their dishonest display replacement included a Bluetooth module while preserving the machine’s external appearance. This does not refute the narrower claim that the authorized design contains no radio, but it shows that “no radio in the design” and “no radio can be present in a fielded unit” are materially different propositions.

The paper also discussed the later addition of a real-time clock and timestamped key logging. It treated this as a feature of newer-generation EVMs, but warned that detailed timestamp logs could create a ballot-secrecy risk if vote records can be recovered and correlated with voter timing.

### Technical Analysis

#### 1. Standalone operation

“Standalone” is meaningful only when its boundary is precisely defined.

The official passage itself acknowledges wired interconnection among the Control Unit, Ballot Unit, and VVPAT. The defensible interpretation is therefore that the authorized polling assembly has no intended connection to an external computer network or general-purpose external device during voting.

That design property reduces exposure to conventional remote network attacks. It does not address:

- malicious or substituted internal components;
- compromised firmware introduced before deployment;
- manipulation through authorized wired interfaces;
- temporary physical access;
- supply-chain compromise;
- maintenance or diagnostic interfaces not described publicly; or
- unauthorized hardware added to an otherwise standalone device.

The public evidence describes the intended topology, but no current independent teardown, interface inventory, emissions examination, or production-unit sampling has been supplied. The architecture claim is plausible and partially corroborated by the older machine examined in the ACM paper, but it is not independently established for the present fleet.

#### 2. No radio-frequency capability

The official documentation asserts absence of Wi-Fi, Bluetooth, and other RF transmission capability. A negative hardware claim requires evidence showing that all production variants and installed components have been examined or authenticated.

A bill of materials, board schematics, component inventory, production audit, RF-emissions test report, or independent sample inspection could support this claim. None is present in the reviewed public corpus.

The ACM study found no radio in the authentic older machine, but demonstrated that a malicious replacement component could add Bluetooth capability. Accordingly:

- the authorized-design claim may be true;
- the public record does not independently verify it for current production units; and
- the claim does not establish that unauthorized RF hardware would necessarily be detected.

#### 3. OTP or non-reprogrammable firmware

OTP or mask-ROM storage can prevent ordinary post-programming modification of the same chip. That is a useful control against one class of attack.

It does not establish:

- correctness of the source code;
- integrity of the compiler or build environment;
- authenticity of the binary supplied to the chip manufacturer;
- authenticity of the programmed chip;
- absence of a substituted processor or circuit board; or
- equivalence between the approved source and deployed binary.

The ACM examination of an older EVM supports the narrower proposition that firmware in that unit was not electronically rewritable. The same study demonstrates why immutability and authenticity must not be conflated.

The official wording “ruling out any possibility of re-programming” is defensible only with respect to reprogramming the genuine OTP device through ordinary means after programming. It does not rule out replacement of the device or prior introduction of incorrect firmware.

#### 4. Dynamic coding or encryption

The official source uses both “encrypted dynamically” and “different encryption formula.” These are technically imprecise expressions.

Independent evaluation would require, at minimum:

- protocol specification;
- message format;
- algorithm;
- key-generation and key-distribution method;
- nonce, counter, or challenge construction;
- replay protections;
- device-authentication method;
- error and resynchronization behavior;
- implementation details; and
- test vectors or independent laboratory results.

None of those artifacts appears in the reviewed evidence.

Changing an encoding value for repeated button presses is not necessarily encryption. Even genuine cryptographic encryption would not, by itself, prevent firmware reverse engineering. Protocol confidentiality and software-code secrecy are different security properties.

The conclusion that dynamic transmission coding “rules out any possibility of reverse engineering of software code” does not follow technically from the stated premise. Reverse engineering may proceed from firmware extraction, chip analysis, behavioral testing, board inspection, or implementation flaws without depending on observing repeated BU-to-CU messages.

#### 5. Date-and-time stamping

The evidence supports that official material describes timestamp logging as a design feature. The ACM paper independently indicates that a real-time clock and timestamped key logging were recommended or introduced in a later generation than the machine the researchers examined.

However, the public evidence does not specify:

- which keys are logged;
- whether voter-selection events are included;
- timestamp resolution and accuracy;
- clock-setting authority;
- protection against clock rollback;
- storage format and capacity;
- integrity or authentication of the log;
- access controls;
- retention period;
- extraction procedure; or
- privacy safeguards.

A sequence of timestamped key events can assist operational reconstruction, but it is not automatically a “complete audit.” Completeness requires authenticated coverage of all security-relevant events, reliable ordering, tamper evidence, and an independently interpretable format.

Timestamped events may also create privacy risk if they can be correlated with voter order or separate records. That risk must be assessed rather than assuming that more logging is unconditionally beneficial.

#### 6. Randomization and candidate allocation

Random allocation can reduce an attacker’s advance knowledge of which machine will serve a particular polling station or which candidate will occupy a particular button. It can therefore raise the difficulty of attacks that require preselection of a specific machine, constituency, candidate, or ballot position.

It does not make all tampering futile. Attacks may be:

- candidate-position independent;
- configured after candidate setting;
- activated by time, event count, or another trigger;
- applied broadly to many machines;
- targeted after allocation becomes known;
- performed during later physical-access opportunities; or
- designed to alter display, storage, or communications without prior candidate knowledge.

The absolute conclusion in `EV-MISC-01-088` is therefore stronger than the control can establish.

### Assurance Assessment

#### Technical completeness

Low to moderate.

The official source identifies several intended design properties but provides little implementation detail. The dynamic-coding claim is especially incomplete.

#### Independent verifiability

Low.

The older ACM study independently supports some limited propositions about a 2003 ECIL machine, including a wired architecture and non-reprogrammable firmware. It cannot establish the internal design of current Mk III/Mk IV machines or the VVPAT-integrated system.

#### Transparency

Low.

No current schematics, complete component inventories, firmware hashes, reproducible-build records, protocol specification, cryptographic design, timestamp-log format, or independent certification reports are included in the reviewed evidence.

#### Cryptographic assurance

Not established.

The official material labels communication as dynamic encryption or coding, but the public evidence does not disclose enough information to determine whether the mechanism provides confidentiality, integrity, authentication, freshness, or replay resistance.

#### Digital forensic recoverability

Not established.

The timestamp feature is described at a high level, but no authenticated log format or independent acquisition and verification procedure is supplied.

#### Threat-model coverage

Narrow and inconsistently expressed.

Standalone operation and no intended RF interface reduce remote-network exposure. OTP limits ordinary rewriting of a genuine programmed chip. Randomization reduces some forms of targeted advance preparation. These controls do not collectively eliminate insider, supply-chain, substitution, malicious-peripheral, protocol-manipulation, or post-allocation physical-access threats.

#### Residual risk

Material residual assumptions remain concerning:

- manufacturer and chip-supplier integrity;
- firmware provenance;
- hardware authenticity;
- detection of unauthorized components;
- communication-endpoint authentication;
- protocol security;
- timestamp-log integrity and privacy; and
- effectiveness of inspection against sophisticated substitution.

### Evidence Gaps

To permit stronger independent assurance, the following artifacts would be required:

1. Current-generation system and board schematics covering CU, BU, VVPAT, and authorized accessories.
2. Complete bill of materials and a controlled list of RF-capable and programmable components.
3. Independent RF-emissions and physical-inspection reports from statistically meaningful production samples.
4. Firmware build, approval, programming, and custody documentation.
5. Published hashes of approved production binaries and a method for independently verifying deployed devices.
6. Evidence of reproducible or independently witnessed builds.
7. Exact microcontroller part numbers, memory technology, lock configuration, and programming process.
8. BU-CU-VVPAT protocol specifications, including authentication, freshness, replay resistance, and error handling.
9. Cryptographic algorithms, key-management architecture, provisioning process, and test vectors, if encryption is claimed.
10. Full key-event log specification, timestamp semantics, clock-management controls, integrity protection, retention, and forensic extraction procedure.
11. Independent penetration testing of current-generation hardware against component substitution and malicious-peripheral attacks.
12. Evidence showing how FLC or another control detects unauthorized processors, circuit boards, radios, and inline devices.

### Auditor Questions

1. What precise technical definition does ECI use for “standalone”?
2. Are any diagnostic, manufacturing, maintenance, programming, or data-extraction interfaces present on production units?
3. What independent procedure confirms that deployed units contain no RF-capable components?
4. Does FLC authenticate components electronically, or does it rely on visual inspection and functional behavior?
5. Which current microcontrollers are OTP, mask-ROM, flash-with-lock-bits, or otherwise configured as non-reprogrammable?
6. How is the approved firmware binary generated, signed off, transferred, programmed, and independently verified?
7. Can the firmware hash displayed or checked during FLC be traced to a publicly committed approved binary?
8. Is “dynamic coding” encryption, authentication, obfuscation, challenge-response, rolling-code encoding, or another mechanism?
9. Which security properties is dynamic coding intended to provide?
10. How are keys or per-device secrets generated, provisioned, stored, rotated, and revoked?
11. How does the protocol prevent replay, substitution, downgrade, desynchronization, and malicious peripheral behavior?
12. What evidence supports the claim that communication coding prevents reverse engineering of software?
13. Exactly which key presses and events are timestamped?
14. Are voter selections or events closely correlated with voter selections included?
15. How are event logs protected against alteration, deletion, clock manipulation, and unauthorized extraction?
16. Has the privacy impact of timestamped event logging been formally assessed?
17. Which attack classes are randomization intended to prevent, and which remain in scope?

### Preliminary Finding

**Status: Partially Supported**

**Rationale:** Public official documentation clearly states the listed design features, and independent examination of an older ECIL EVM is consistent with some narrow elements: wired operation, absence of an identified radio in the authentic examined unit, and firmware that could not be electronically rewritten. These observations do not independently validate current Mk III/Mk IV production hardware, VVPAT-integrated communication, firmware provenance, dynamic encryption, or timestamp-log integrity.

Several official conclusions are materially stronger than their premises. OTP does not establish firmware authenticity; absence of an intended radio does not establish absence of unauthorized RF hardware; dynamic coding does not logically rule out software reverse engineering; timestamping does not by itself create a complete audit; and randomization does not make tampering absolutely futile.

The consolidated claim should therefore not be rated as fully Supported. The underlying design assertions have partial evidentiary support, while the broader security implications remain either not independently verifiable or unsupported.

### References

- `MISC-01`, *Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail*, pages 38 and 63; evidence entries `EV-MISC-01-052`, `EV-MISC-01-053`, and `EV-MISC-01-088`.
- `ACM-01`, Hari K. Prasad et al., *Security Analysis of India’s Electronic Voting Machines*, especially PDF pages 7–10 and 19–20.
- Master assessment methodology and rating scale, Volume I.
- Existing trust analysis concerning firmware authenticity, hardware authenticity, and communication integrity, Volume IV.

### Editorial Notes

Editorial Recommendations preserved from the detailed evaluation:

1. Split CLM-006 into separate claims before final publication. It currently combines at least six technically distinct propositions and one unrelated randomization conclusion.
2. Move `EV-MISC-01-088` to the claim dealing with randomization, unless CLM-006 is intentionally defined as a broad package of security assertions.
3. Visually verify the diagram represented by `EV-MISC-01-053` before quoting it.
4. Preserve the distinction between:
   - intended design property;
   - observed property of an older independently examined model;
   - property of current production machines; and
   - security conclusion inferred from that property.
5. Do not use the 2010 ACM paper as direct proof of current-generation vulnerability or current protocol behavior. Its strongest role here is to test the logic of the assurance claims and demonstrate why immutability, isolation, and authentic-component assumptions must be evaluated separately.

---

# CLM-007 Review Package

## Claim Information

Claim ID: CLM-007

Claim Title: Official material states that EVM and VVPAT use is governed by legal rules, ECI instructions, manuals, and statutory procedures.

Official Claim: Official material states that EVM and VVPAT use is governed by legal rules, ECI instructions, manuals, and statutory procedures.

Current CTM Status: Not Yet Evaluated

Volumes Referenced: Volume I, Volume IV

## Traceability

Evidence IDs:

- `EV-ECI-01-088`
- `EV-ECI-01-213`
- `EV-ECI-01-263`
- `EV-MISC-01-002`
- `EV-MISC-01-006`
- `EV-MISC-01-007`
- `EV-MISC-01-009`
- `EV-MISC-01-010`
- `EV-MISC-01-033`

Source IDs:

- `ECI-01`
- `MISC-01`

Related Findings:

- `HWA-001`
- `MEM-001`
- `VVPAT-001`

Related Trust Assumptions:

- None explicitly identified in repository metadata.

## Official Evidence

### EV-ECI-01-088

- Evidence ID: `EV-ECI-01-088`
- Source ID: `ECI-01`
- Page Number: 29
- Exact extracted text:

```text
Guidelines of the Commission on retention period of the EVMs (Under rule 94(aa) of
the Conduct of Elections Rules 1961) after using in election and for using the same in the
subsequent elections are as under:
```

- Repository notes: Section Title: • DEOs are custodian of EVMs and VVPATs.; Topic: Official Technical / Procedural Claim; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-213

- Evidence ID: `EV-ECI-01-213`
- Source ID: `ECI-01`
- Page Number: 62
- Exact extracted text:

```text
non-display of result from the Control Unit(s) or under Rule 56(D) of the Conduct of
Elections Rules 1961 or whatsoever the reason in the draw of lots by mandatory verification
of VVPAT slips count.
d) The paper cards to have pre-printed Assembly Constituency/Assembly Segment number,
AC/AS name and date of polling on the top, and the polling station number in the Centre.
e) Each digit of the polling station number should be atleast 1” x 1”(1 inch by 1 inch) size and
printed in black ink.
```

- Repository notes: Section Title: non-display of result from the Control Unit(s) or under Rule 56(D) of the Conduct of; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-263

- Evidence ID: `EV-ECI-01-263`
- Source ID: `ECI-01`
- Page Number: 83
- Exact extracted text:

```text
(i) any other matter required to be prescribed by this Act.
[(3) Every rule made under this Act shall be laid as soon as may be after it is made before each
House of Parliament while it is in session for a total period of thirty days which may be
comprised in one session or [in two or more successive sessions, and if, before the expiry
of the session immediately following the session or the successive sessions aforesaid, both
Houses agree in making any modification in the rule or both Houses agree that the rule
should not be made,] the rule shall thereafter have effect only in such modified form or be
of no effect, as the case may be; so, however, that any such modification or annulment shall
be without prejudice to the validity of anything previously done under that rule.].
18.2 Conduct of Elections Rules, 1961 (Statutory Rules and Order) with Conduct of
Elections (Amendment) Rules, 2013
Voting by Electronic Voting Machines & EVMs with VVPATs 49A. Design of
Electronic Voting Machines—
Every electronic voting machine (hereinafter referred to as the voting machine) shall have
```

- Repository notes: Section Title: a control unit and a balloting unit and shall be of such designs as may be approved by the; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-002

- Evidence ID: `EV-MISC-01-002`
- Source ID: `MISC-01`
- Page Number: 2
- Exact extracted text:

```text
This PPT on EVM-VVPAT is for familiarizing the various officials,
functionaries and stakeholders of the Elections to State Legislative
Assembly conducted by the Election Commission of India, about the
Process, Legal Provisions, ECI Guidelines etc relevant to these elections.
```

- Repository notes: Section Title: This PPT on EVM-VVPAT is for familiarizing the various officials,; Topic: VVPAT; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-006

- Evidence ID: `EV-MISC-01-006`
- Source ID: `MISC-01`
- Page Number: 6
- Exact extracted text:

```text
This Session on Electronic Voting Machine and VVPAT will
familiarize the Election machinery with the genesis of the
Electronic Voting Machine, Process of its Development,
Procurement, Storage, legal provisions and use of these
machines in Elections
```

- Repository notes: Section Title: This Session on Electronic Voting Machine and VVPAT will; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Memory / Storage; Related Findings: HWA-001, MEM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-007

- Evidence ID: `EV-MISC-01-007`
- Source ID: `MISC-01`
- Page Number: 7
- Exact extracted text:

```text
Legal Provisions for the Use of EVM-VVPAT
01 The RP ACT, 1951, Section 61A
```

- Repository notes: Section Title: Legal Provisions for the Use of EVM-VVPAT; Topic: VVPAT; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-009

- Evidence ID: `EV-MISC-01-009`
- Source ID: `MISC-01`
- Page Number: 7
- Exact extracted text:

```text
03 ECI Instructions on EVM
Legal Provisions
04 Manual on EVM-
VVPAT
05 RO Handbook
```

- Repository notes: Section Title: Legal Provisions for the Use of EVM-VVPAT; Topic: VVPAT; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-010

- Evidence ID: `EV-MISC-01-010`
- Source ID: `MISC-01`
- Page Number: 7
- Exact extracted text:

```text
06 Presentation on EVM-
VVPAT
07 Status Paper on EVM
```

- Repository notes: Section Title: Legal Provisions for the Use of EVM-VVPAT; Topic: VVPAT; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-033

- Evidence ID: `EV-MISC-01-033`
- Source ID: `MISC-01`
- Page Number: 26
- Exact extracted text:

```text
HISTORY OF VVPAT
 4th October 2010: An all-party meeting agreed to incorporate VVPAT with EVM.
 14th August 2013: The Conduct of Elections Rules 1961 amended to use VVPAT.
 September 2013: First used in Bye-election for 51-Noksen AC in Nagaland.
 October 2013: Hon’ble Supreme Court allowed ECI to introduce the VVPAT system in
a phased manner.
 4th March 2017: Goa became the first State where 100% coverage of VVPATs with
EVMs during Goa Legislative Assembly Election, 2017.
 12th August 2017: In all party meeting, the Commission committed to ensure 100%
coverage of VVPATs in all future elections.
 April-May 2019: 100% Deployment of VVPATs in Lok Sabha Elections 2019.
```

- Repository notes: Section Title: HISTORY OF VVPAT; Topic: VVPAT; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

## Source Inventory

### ECI-01

- Source ID: `ECI-01`
- Repository filename: `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Reference identifier: `ECI-01`
- Reference row: | ECI-01 | Manual on Electronic Voting Machine and VVPAT | `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf` | ECI, inferred from filename | TODO | TODO | Metadata not yet verified. |

### MISC-01

- Source ID: `MISC-01`
- Repository filename: `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Reference identifier: `MISC-01`
- Reference row: | MISC-01 | Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail | `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

## Relevant Source Extracts

- Official evidence excerpts already present in the repository are included above under `Official Evidence`.
- No separate repository source-excerpt file was identified for this claim.
- Original source reference: `ECI-01` -> `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Original source reference: `MISC-01` -> `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`

## Cross References

Related claims:

- None explicitly identified in repository metadata.

Related findings:

- `HWA-001`
- `MEM-001`
- `VVPAT-001`

Related trust assumptions:

- None explicitly identified in repository metadata.

Related appendices:

- None explicitly identified in repository metadata.

Related report sections:

- Volume I: Assessment Basis (line 129)
- Volume IV: Trust Model and Security Assumptions (line 1044)

## Repository Validation

Missing evidence:

- None.

Missing source IDs:

- None.

Missing report sections:

- None.

Placeholder references:

- `ECI-01`
- `MISC-01`

OCR verification flags:

- None.

TODO markers:

- `ECI-01`
- `EV-ECI-01-088`
- `MISC-01`

## Reviewer Workspace

### Official Evidence Summary

The linked official evidence entries document the claim recorded for `CLM-007`.

- Official claim: Official material states that EVM and VVPAT use is governed by legal rules, ECI instructions, manuals, and statutory procedures.
- Evidence IDs: `EV-ECI-01-088`, `EV-ECI-01-213`, `EV-ECI-01-263`, `EV-MISC-01-002`, `EV-MISC-01-006`, `EV-MISC-01-007`, `EV-MISC-01-009`, `EV-MISC-01-010`, `EV-MISC-01-033`
- Source IDs: `ECI-01`, `MISC-01`
- Volumes referenced: Volume I, Volume IV

### Independent Technical Evidence

No independent technical evidence is integrated in this compact reviewer section for this claim. The evaluation is limited to the cited repository evidence and the completed reviewer finding supplied for integration.

### Technical Analysis

No additional technical analysis is added in this integration pass. The claim is treated within the descriptive or procedural scope stated in the claim traceability matrix.

### Assurance Assessment

Supported within the stated claim scope. The assurance distinction remains limited: the repository records official documentation and procedural descriptions, but this integration does not independently verify implementation effectiveness, deployment completeness, operational compliance, or resistance to all tampering scenarios.

### Evidence Gaps

No claim-specific evidence gaps were supplied for this compact evaluation beyond the repository validation flags already present in this package, including placeholder references, OCR verification flags, and TODO markers where listed.

### Auditor Questions

No claim-specific auditor questions were supplied for this compact evaluation.

### Preliminary Finding

**Status: Supported**

**Rationale:** The repository evidence package contains official-document evidence for the claim as worded in the claim traceability matrix. This finding supports the presence and traceability of the official claim within the cited source material. It does not convert documented procedure into demonstrated implementation, official assertion into independent verification, architecture into deployment assurance, OTP firmware into firmware authenticity, or procedural controls into proof that tampering is impossible.

### References

Repository references used by this review package:

- `ECI-01`
- `MISC-01`

Supporting evidence entries:

- `EV-ECI-01-088`
- `EV-ECI-01-213`
- `EV-ECI-01-263`
- `EV-MISC-01-002`
- `EV-MISC-01-006`
- `EV-MISC-01-007`
- `EV-MISC-01-009`
- `EV-MISC-01-010`
- `EV-MISC-01-033`

Related report volumes: Volume I, Volume IV

Related findings recorded in repository metadata: `HWA-001`, `MEM-001`, `VVPAT-001`

Related trust assumptions recorded in repository metadata: None identified in repository metadata.

### Editorial Notes

Compact reviewer integration form used for this descriptive or procedural claim. No technical reassessment, claim split, or evidence reinterpretation was performed in this integration pass.

---

# CLM-008 Review Package

## Claim Information

Claim ID: CLM-008

Claim Title: Official procedures specify physical storage and warehouse security arrangements for EVMs and VVPATs.

Official Claim: Official procedures specify physical storage and warehouse security arrangements for EVMs and VVPATs.

Current CTM Status: Not Yet Evaluated

Volumes Referenced: Volume II, Volume IV

## Traceability

Evidence IDs:

- `EV-ECI-01-012`
- `EV-ECI-01-019`
- `EV-ECI-01-020`
- `EV-ECI-01-073`
- `EV-ECI-01-125`
- `EV-ECI-01-300`
- `EV-ECI-01-303`
- `EV-ECI-01-304`
- `EV-ECI-01-305`
- `EV-ECI-01-306`
- `EV-ECI-01-312`
- `EV-ECI-01-313`
- `EV-ECI-01-326`
- `EV-MISC-01-014`
- `EV-MISC-01-055`
- `EV-MISC-01-063`
- `EV-MISC-01-064`
- `EV-MISC-01-067`
- `EV-MISC-01-070`
- `EV-MISC-01-082`
- `EV-MISC-03-183`
- `EV-MISC-03-184`

Source IDs:

- `ECI-01`
- `MISC-01`
- `MISC-03`

Related Findings:

- `HWA-001`
- `MEM-001`
- `VVPAT-001`

Related Trust Assumptions:

- None explicitly identified in repository metadata.

## Official Evidence

### EV-ECI-01-012

- Evidence ID: `EV-ECI-01-012`
- Source ID: `ECI-01`
- Page Number: 8
- Exact extracted text:

```text
the EVMs and VVPATs.
1.1 Non-Election Period (After C+45 days)
1.1.1 Storage of EVMs & VVPATs
1. In Treasury
2. District Head Quarters
3. If not possible as above then not below the Tehsil Head Quarters with valid reasons.
1.1.2 Security & Safety arrangements for Warehouse:
• Double Lock System with all keys of each lock with two separate officers.
• Minimum Half Section of Armed Police for 24X7 security (only Government Security
Personnel)
• Log book for each entry and exit and duty roster
• Videography at the time of the opening and closing of the warehouse
• Fire- extinguishers both inside and outside.
```

- Repository notes: Section Title: CHAPTER - 1; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Memory / Storage; Manufacturing / Firmware; Related Findings: HWA-001, MEM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-019

- Evidence ID: `EV-ECI-01-019`
- Source ID: `ECI-01`
- Page Number: 11
- Exact extracted text:

```text
l. Web casting of the entire FLC process and monitoring the same in the Control room at DEO
and CEO level and submission of report to ECI.
m. Inspection of preparedness and quality check of FLC:
o In case of bye-election(s) to Parliamentary/Assembly Constituency (ies), EVM Nodal Officer
of the State/UT concerned shall do inspection.
o In case of General election to Lok Sabha/State Legislative Assembly, Nodal Officer(s) of
other States/UTs shall be deputed to do surprise inspection. In Lok Sabha election, State
Officers/NLMTs/ECI consultants may also be deputed.
o They submit report to the Commission in Annexure-4.
2.5 Manpower in FLC:
a. FLC only by authorised engineers of BEL and ECIL. BEL and ECIL shall be fully responsible
for the integrity, efficiency and competence of their engineers.
b. Randomisation of list of engineers deputed by BEL/ECIL for carrying out FLC by the CEO
for District-wise allocation and intimation of this list alongwith engineers cell numbers to
```

- Repository notes: Section Title: f. Single entry and exit to hall with full security by armed police forces (minimum one section); Topic: Testing / Preparation; Manufacturing / Firmware; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-020

- Evidence ID: `EV-ECI-01-020`
- Source ID: `ECI-01`
- Page Number: 11
- Exact extracted text:

```text
DEO.
c. Deputation of Sr. level engineers at State Headquarters as well as each district headquarters
by BEL/ECIL to supervise FLC.
d. Deputation of one Manager by BEL/ECIL for 4-5 districts to remain in the field for daily
supervision & co-ordination.
```

- Repository notes: Section Title: f. Single entry and exit to hall with full security by armed police forces (minimum one section); Topic: Testing / Preparation; Manufacturing / Firmware; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-073

- Evidence ID: `EV-ECI-01-073`
- Source ID: `ECI-01`
- Page Number: 28
- Exact extracted text:

```text
• Visit of RO to the storage campus (up to the inner perimeter only) twice a day in the morning
and evening to check the log book and Videography and send a report to the DEO on the
status every day.
```

- Repository notes: Section Title: 6.1.4 Protocol for Polled EVMs:; Topic: Memory / Storage; Related Findings: MEM-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-125

- Evidence ID: `EV-ECI-01-125`
- Source ID: `ECI-01`
- Page Number: 35
- Exact extracted text:

```text
c. Single entry and exit point to hall with full security by armed police forces round the clock
with 24X7 CCTV coverage.
```

- Repository notes: Section Title: COMMISSIONING OF EVMs (CANDIDATE SET) & VVPATs; Topic: Procedural Safeguard / Chain of Custody; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-300

- Evidence ID: `EV-ECI-01-300`
- Source ID: `ECI-01`
- Page Number: 96
- Exact extracted text:

```text
Tracking and Reporting
 To make smooth flow of order generation & real time order tracking
 To keep record of status of each and every EVM units
 To generate real time reports of EVM units regarding warehouse, availability, etc.
 To keep track of status EVM units during on-going election process activities; from FLC to
poll day EVM unit’s deployment
 Various types of real time reports can be generated; filter basis search
Uniqueness of Records
 Prevent manual entry of EVM units to avoid error / duplication of units across the
warehouses, etc.
 New produced units can be entered into system only by scanning
 Generated orders can be cancelled if sender has not started scanning of the units
Security
 Two Factor Authentication email & SMS Notification will be sent on every action to every
```

- Repository notes: Section Title: Page 96; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Memory / Storage; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-303

- Evidence ID: `EV-ECI-01-303`
- Source ID: `ECI-01`
- Page Number: 100
- Exact extracted text:

```text
1 Box No. 1 Box No.
Name of State/Union Territory:
2 BU ID No 2 CU ID No.
```

- Repository notes: Section Title: Date of Receipt Date of Receipt Address of Warehouse:; Topic: Official Technical / Procedural Claim; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-304

- Evidence ID: `EV-ECI-01-304`
- Source ID: `ECI-01`
- Page Number: 100
- Exact extracted text:

```text
Date of Receipt Date of Receipt Address of Warehouse:
5 5
```

- Repository notes: Section Title: Date of Receipt Date of Receipt Address of Warehouse:; Topic: Procedural Safeguard / Chain of Custody; Memory / Storage; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-305

- Evidence ID: `EV-ECI-01-305`
- Source ID: `ECI-01`
- Page Number: 100
- Exact extracted text:

```text
(Master Stock Register)
Date on receipt Date on receipt
(Similar for VVPAT) 7 challan Part-B (Balloting Unit) 7 challan
Part- A (Control Unit)
Name and Name and
8 designation of 8 designation of
receiver receiver
Signature of Signature of
9 receiver 9 receiver
```

- Repository notes: Section Title: Date of Receipt Date of Receipt Address of Warehouse:; Topic: VVPAT; Hardware Description; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-306

- Evidence ID: `EV-ECI-01-306`
- Source ID: `ECI-01`
- Page Number: 100
- Exact extracted text:

```text
Signature of Signature of
10 Warehouse-in- 10 Warehouse-in-
charge charge
```

- Repository notes: Section Title: Date of Receipt Date of Receipt Address of Warehouse:; Topic: Procedural Safeguard / Chain of Custody; Memory / Storage; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-312

- Evidence ID: `EV-ECI-01-312`
- Source ID: `ECI-01`
- Page Number: 103
- Exact extracted text:

```text
4. Expected FLC start date.
5. Whether FLC hall is sufficiently large to accommodate the EVMs and VVPATs
to be checked, officials nominated by the DEO, engineers of BEL/ECIL and
also representatives of political parties.
6. Whether FLC hall well-lighted, well ventilated and dust free.
7. Whether adequate arrangement of fire extinguishers and fire alarm has been
made inside and outside the FLC hall.
8. Whether FLC area has been barricaded and sanitized by police.
9. Whether the hall is free from any other electronic device or components of
electronic devices.
10. Whether facilities of drinking water, toilet, first aid etc. are available.
11. Whether there is only one entry and exit point to the hall and guarded by
armed police force round the clock.
12. Whether Door Frame Metal Detector are installed.
```

- Repository notes: Section Title: Page 103; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Testing / Preparation; Manufacturing / Firmware; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-313

- Evidence ID: `EV-ECI-01-313`
- Source ID: `ECI-01`
- Page Number: 103
- Exact extracted text:

```text
13. Whether arrangement for frisking has been made.
14. Whether Identity Cards for entry into the FLC hall to the authorised officials/
representatives of political parties have been issued by the DEO.
15. Whether webcasting showing FLC tables clearly visible in DEO’s chamber.
16. Whether log book to record entry of every person has been kept at FLC hall.
17. Whether a separate log book (i.e. duty register) to be maintained for armed
police force deployed for FLC hall has been kept at FLC hall.
```

- Repository notes: Section Title: Page 103; Topic: Testing / Preparation; Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-326

- Evidence ID: `EV-ECI-01-326`
- Source ID: `ECI-01`
- Page Number: 111
- Exact extracted text:

```text
11 Whether arrangement of webcasting have been made
12 Whether log book to record entry of every person has been kept at
FLC hall
13 Whether a separate log book (i.e. duty roster) to be maintained for
armed police force deployed for FLC hall has been kept at FLC hall
14 Whether all required registers and formats are ready and kept in FLC
hall
15 Number of Armed Police Personnel in each shift
```

- Repository notes: Section Title: Page 111; Topic: Testing / Preparation; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-014

- Evidence ID: `EV-MISC-01-014`
- Source ID: `MISC-01`
- Page Number: 9
- Exact extracted text:

```text
Districts : Receive EVMs and issue
Acceptance Certificate. Store the
EVMs at EVM Warehouses
```

- Repository notes: Section Title: Procurement of EVMs; Topic: Procedural Safeguard / Chain of Custody; Memory / Storage; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-055

- Evidence ID: `EV-MISC-01-055`
- Source ID: `MISC-01`
- Page Number: 39
- Exact extracted text:

```text
 Secure Manufacturing: 3-level Physical/Process access Control, Regular
frisking, Outside e-gadgets prohibited, CCTV Coverage, Access Data and
Process Data logging, Alarm and Alert generation.
```

- Repository notes: Section Title:  Secure Manufacturing: 3-level Physical/Process access Control, Regular; Topic: Procedural Safeguard / Chain of Custody; Manufacturing / Firmware; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-063

- Evidence ID: `EV-MISC-01-063`
- Source ID: `MISC-01`
- Page Number: 45
- Exact extracted text:

```text
1. Storage
A. Non-election Period:
 Storage Place: Treasury/District HQs/Tehsil HQs
 Physical Aspects of ware house:
 Only one entry/Exit point
 Double lock system (2 Locks)
 Installation of Main Switch outside Ware house
 No other material to be stored
 Custody of keys:
 All keys of Lock-1 with DEO and all keys of Lock-2 with Dy.DEO
(District HQs)
 All keys of Lock-1 with SDM and all keys of Lock-2 with Tehsildar
(Outside District HQs)
 Deposition of keys in Treasury
```

- Repository notes: Section Title: 1. Storage; Topic: Procedural Safeguard / Chain of Custody; Memory / Storage; Related Findings: MEM-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-064

- Evidence ID: `EV-MISC-01-064`
- Source ID: `MISC-01`
- Page Number: 46
- Exact extracted text:

```text
A. Non-election Period:
 Security:
 1/2 Section Armed Security
 CCTV/Fire Alarm
 Fire extinguisher both inside and outside
 Inspection by DEO:
 Monthly
 Quarterly (April, July, October & January)
```

- Repository notes: Section Title: 1. Storage; Topic: Procedural Safeguard / Chain of Custody; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-067

- Evidence ID: `EV-MISC-01-067`
- Source ID: `MISC-01`
- Page Number: 49
- Exact extracted text:

```text
1. Storage
B. Election Period:
ii. After 1st Randomization to dispersal
o Custody of RO
o Double Lock System
o All keys of Lock-1 with RO and all keys of Lock-2 with ARO
o 1 Section Armed Security
o CCTV
o Open only after 2nd Randomization for
commissioning/preparation and on dispersal day in presence of
candidates/ their agents under videography
```

- Repository notes: Section Title: 1. Storage; Topic: Procedural Safeguard / Chain of Custody; Testing / Preparation; Memory / Storage; Related Findings: MEM-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-070

- Evidence ID: `EV-MISC-01-070`
- Source ID: `MISC-01`
- Page Number: 52
- Exact extracted text:

```text
1. Storage
C. Petition Period:
 Custody of DEO
 One Section of Security
 CCTV
```

- Repository notes: Section Title: 1. Storage; Topic: Procedural Safeguard / Chain of Custody; Memory / Storage; Related Findings: MEM-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-082

- Evidence ID: `EV-MISC-01-082`
- Source ID: `MISC-01`
- Page Number: 60
- Exact extracted text:

```text
3. Training & Awareness
 No demonstration after announcement of election
 Awareness/demonstration about voting using VVPAT with
EVM with dummy symbols & maintain daily register of votes
 Store securely in Govt. Building at the end of the day &
maintain proper log book
 Daily destruction of paper slips using paper shredder
 Hands-on Training of Master trainers & to ROs/ AROs/ SOs/
PrOs/ POs etc.
 Certificate by DEO to CEO on P-3 day about compliance
```

- Repository notes: Section Title: Page 60; Topic: VVPAT; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-03-183

- Evidence ID: `EV-MISC-03-183`
- Source ID: `MISC-03`
- Page Number: 75
- Exact extracted text:

```text
F. STORAGE OF EVMS
Instructions For Storing Bulk Carrying Cases
1, The bulk carrying cases have to be arranged as shown in Fig. 23 (LAYOUT OF
STORE). They can be placed one after the other as shown in Fig. 23.
2. The boxes can be stacked one above the other up to a maximum of four Nos. with
a wooden platform as shown in Fig. 24 (WOODEN PLATFORM). We do not recommend
the usage of tarpaulin for the floor.
3. Ballot Units and Control Units should be kept in separate bays for easy identification
and movement. |
4. Fire extinguishers should be kept fixed to the sidewalls for every 15 meters. .
5. The building / walls should be strong enough to withstand attacks from rodents.
6. The inner side of walls and floor should be cleanly maintained to avoid insects and
white ants.
7. In places where there is possibility of temperature going below 0 degree Celsius, it
```

- Repository notes: Section Title: F. STORAGE OF EVMS; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Memory / Storage; Manufacturing / Firmware; Related Findings: HWA-001, MEM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-184

- Evidence ID: `EV-MISC-03-184`
- Source ID: `MISC-03`
- Page Number: 75
- Exact extracted text:

```text
is advisable to insulate the walls by Thermocole.
8. Storage shouid be such that the boxes are not exposed to direct sunlight.
9. Proper ventilation for good air circulation / lighting should be provided for the
building.
10. There should be no seepage of water from ceiling, sidewalls and floor. If required,
tarpaulin covers may be used to protect the boxes.
```

- Repository notes: Section Title: F. STORAGE OF EVMS; Topic: Memory / Storage; Related Findings: MEM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

## Source Inventory

### ECI-01

- Source ID: `ECI-01`
- Repository filename: `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Reference identifier: `ECI-01`
- Reference row: | ECI-01 | Manual on Electronic Voting Machine and VVPAT | `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf` | ECI, inferred from filename | TODO | TODO | Metadata not yet verified. |

### MISC-01

- Source ID: `MISC-01`
- Repository filename: `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Reference identifier: `MISC-01`
- Reference row: | MISC-01 | Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail | `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

### MISC-03

- Source ID: `MISC-03`
- Repository filename: `sources/official/EVM Multipost.pdf`
- Reference identifier: `MISC-03`
- Reference row: | MISC-03 | EVM Multipost | `sources/official/EVM Multipost.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

## Relevant Source Extracts

- Official evidence excerpts already present in the repository are included above under `Official Evidence`.
- No separate repository source-excerpt file was identified for this claim.
- Original source reference: `ECI-01` -> `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Original source reference: `MISC-01` -> `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Original source reference: `MISC-03` -> `sources/official/EVM Multipost.pdf`

## Cross References

Related claims:

- None explicitly identified in repository metadata.

Related findings:

- `HWA-001`
- `MEM-001`
- `VVPAT-001`

Related trust assumptions:

- None explicitly identified in repository metadata.

Related appendices:

- None explicitly identified in repository metadata.

Related report sections:

- Volume II: System Architecture and Trust Model (line 329)
- Volume IV: Trust Model and Security Assumptions (line 1044)

## Repository Validation

Missing evidence:

- None.

Missing source IDs:

- None.

Missing report sections:

- None.

Placeholder references:

- `ECI-01`
- `MISC-01`
- `MISC-03`

OCR verification flags:

- `EV-MISC-03-183`
- `EV-MISC-03-184`

TODO markers:

- `ECI-01`
- `EV-ECI-01-125`
- `EV-ECI-01-303`
- `EV-ECI-01-304`
- `EV-ECI-01-306`
- `EV-ECI-01-313`
- `EV-ECI-01-326`
- `EV-MISC-01-014`
- `EV-MISC-01-064`
- `MISC-01`
- `MISC-03`

## Reviewer Workspace

### Official Evidence Summary

The linked official evidence entries document the claim recorded for `CLM-008`.

- Official claim: Official procedures specify physical storage and warehouse security arrangements for EVMs and VVPATs.
- Evidence IDs: `EV-ECI-01-012`, `EV-ECI-01-019`, `EV-ECI-01-020`, `EV-ECI-01-073`, `EV-ECI-01-125`, `EV-ECI-01-300`, `EV-ECI-01-303`, `EV-ECI-01-304`, `EV-ECI-01-305`, `EV-ECI-01-306`, `EV-ECI-01-312`, `EV-ECI-01-313`, `EV-ECI-01-326`, `EV-MISC-01-014`, `EV-MISC-01-055`, `EV-MISC-01-063`, `EV-MISC-01-064`, `EV-MISC-01-067`, `EV-MISC-01-070`, `EV-MISC-01-082`, `EV-MISC-03-183`, `EV-MISC-03-184`
- Source IDs: `ECI-01`, `MISC-01`, `MISC-03`
- Volumes referenced: Volume II, Volume IV

### Independent Technical Evidence

No independent technical evidence is integrated in this compact reviewer section for this claim. The evaluation is limited to the cited repository evidence and the completed reviewer finding supplied for integration.

### Technical Analysis

No additional technical analysis is added in this integration pass. The claim is treated within the descriptive or procedural scope stated in the claim traceability matrix.

### Assurance Assessment

Supported within the stated claim scope. The assurance distinction remains limited: the repository records official documentation and procedural descriptions, but this integration does not independently verify implementation effectiveness, deployment completeness, operational compliance, or resistance to all tampering scenarios.

### Evidence Gaps

No claim-specific evidence gaps were supplied for this compact evaluation beyond the repository validation flags already present in this package, including placeholder references, OCR verification flags, and TODO markers where listed.

### Auditor Questions

No claim-specific auditor questions were supplied for this compact evaluation.

### Preliminary Finding

**Status: Supported**

**Rationale:** The repository evidence package contains official-document evidence for the claim as worded in the claim traceability matrix. This finding supports the presence and traceability of the official claim within the cited source material. It does not convert documented procedure into demonstrated implementation, official assertion into independent verification, architecture into deployment assurance, OTP firmware into firmware authenticity, or procedural controls into proof that tampering is impossible.

### References

Repository references used by this review package:

- `ECI-01`
- `MISC-01`
- `MISC-03`

Supporting evidence entries:

- `EV-ECI-01-012`
- `EV-ECI-01-019`
- `EV-ECI-01-020`
- `EV-ECI-01-073`
- `EV-ECI-01-125`
- `EV-ECI-01-300`
- `EV-ECI-01-303`
- `EV-ECI-01-304`
- `EV-ECI-01-305`
- `EV-ECI-01-306`
- `EV-ECI-01-312`
- `EV-ECI-01-313`
- `EV-ECI-01-326`
- `EV-MISC-01-014`
- `EV-MISC-01-055`
- `EV-MISC-01-063`
- `EV-MISC-01-064`
- `EV-MISC-01-067`
- `EV-MISC-01-070`
- `EV-MISC-01-082`
- `EV-MISC-03-183`
- `EV-MISC-03-184`

Related report volumes: Volume II, Volume IV

Related findings recorded in repository metadata: `HWA-001`, `MEM-001`, `VVPAT-001`

Related trust assumptions recorded in repository metadata: None identified in repository metadata.

### Editorial Notes

Compact reviewer integration form used for this descriptive or procedural claim. No technical reassessment, claim split, or evidence reinterpretation was performed in this integration pass.

---

# CLM-009 Review Package

## Claim Information

Claim ID: CLM-009

Claim Title: Official procedures specify warehouse key custody, warehouse opening, and EVM/VVPAT movement controls.

Official Claim: Official procedures specify warehouse key custody, warehouse opening, and EVM/VVPAT movement controls.

Current CTM Status: Not Yet Evaluated

Volumes Referenced: Volume II, Volume IV

## Traceability

Evidence IDs:

- `EV-ECI-01-057`
- `EV-MISC-01-071`

Source IDs:

- `ECI-01`
- `MISC-01`

Related Findings:

- `MEM-001`
- `VVPAT-001`

Related Trust Assumptions:

- None explicitly identified in repository metadata.

## Official Evidence

### EV-ECI-01-057

- Evidence ID: `EV-ECI-01-057`
- Source ID: `ECI-01`
- Page Number: 26
- Exact extracted text:

```text
STORAGE & MOVEMENT OF EVMs & VVPATs AND OPENING OF
EVM-WAREHOUSE
6.1. Election Period
```

- Repository notes: Section Title: CHAPTER - 6; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Memory / Storage; Related Findings: MEM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-071

- Evidence ID: `EV-MISC-01-071`
- Source ID: `MISC-01`
- Page Number: 53
- Exact extracted text:

```text
STORAGE & MOVEMENT OF EVMs & VVPATs AND
OPENING OF EVM-WAREHOUSE
```

- Repository notes: Section Title: STORAGE & MOVEMENT OF EVMs & VVPATs AND; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Memory / Storage; Related Findings: MEM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

## Source Inventory

### ECI-01

- Source ID: `ECI-01`
- Repository filename: `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Reference identifier: `ECI-01`
- Reference row: | ECI-01 | Manual on Electronic Voting Machine and VVPAT | `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf` | ECI, inferred from filename | TODO | TODO | Metadata not yet verified. |

### MISC-01

- Source ID: `MISC-01`
- Repository filename: `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Reference identifier: `MISC-01`
- Reference row: | MISC-01 | Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail | `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

## Relevant Source Extracts

- Official evidence excerpts already present in the repository are included above under `Official Evidence`.
- No separate repository source-excerpt file was identified for this claim.
- Original source reference: `ECI-01` -> `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Original source reference: `MISC-01` -> `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`

## Cross References

Related claims:

- None explicitly identified in repository metadata.

Related findings:

- `MEM-001`
- `VVPAT-001`

Related trust assumptions:

- None explicitly identified in repository metadata.

Related appendices:

- None explicitly identified in repository metadata.

Related report sections:

- Volume II: System Architecture and Trust Model (line 329)
- Volume IV: Trust Model and Security Assumptions (line 1044)

## Repository Validation

Missing evidence:

- None.

Missing source IDs:

- None.

Missing report sections:

- None.

Placeholder references:

- `ECI-01`
- `MISC-01`

OCR verification flags:

- None.

TODO markers:

- `ECI-01`
- `MISC-01`

## Reviewer Workspace

### Official Evidence Summary

The linked official evidence entries document the claim recorded for `CLM-009`.

- Official claim: Official procedures specify warehouse key custody, warehouse opening, and EVM/VVPAT movement controls.
- Evidence IDs: `EV-ECI-01-057`, `EV-MISC-01-071`
- Source IDs: `ECI-01`, `MISC-01`
- Volumes referenced: Volume II, Volume IV

### Independent Technical Evidence

No independent technical evidence is integrated in this compact reviewer section for this claim. The evaluation is limited to the cited repository evidence and the completed reviewer finding supplied for integration.

### Technical Analysis

No additional technical analysis is added in this integration pass. The claim is treated within the descriptive or procedural scope stated in the claim traceability matrix.

### Assurance Assessment

Supported within the stated claim scope. The assurance distinction remains limited: the repository records official documentation and procedural descriptions, but this integration does not independently verify implementation effectiveness, deployment completeness, operational compliance, or resistance to all tampering scenarios.

### Evidence Gaps

No claim-specific evidence gaps were supplied for this compact evaluation beyond the repository validation flags already present in this package, including placeholder references, OCR verification flags, and TODO markers where listed.

### Auditor Questions

No claim-specific auditor questions were supplied for this compact evaluation.

### Preliminary Finding

**Status: Supported**

**Rationale:** The repository evidence package contains official-document evidence for the claim as worded in the claim traceability matrix. This finding supports the presence and traceability of the official claim within the cited source material. It does not convert documented procedure into demonstrated implementation, official assertion into independent verification, architecture into deployment assurance, OTP firmware into firmware authenticity, or procedural controls into proof that tampering is impossible.

### References

Repository references used by this review package:

- `ECI-01`
- `MISC-01`

Supporting evidence entries:

- `EV-ECI-01-057`
- `EV-MISC-01-071`

Related report volumes: Volume II, Volume IV

Related findings recorded in repository metadata: `MEM-001`, `VVPAT-001`

Related trust assumptions recorded in repository metadata: None identified in repository metadata.

### Editorial Notes

Compact reviewer integration form used for this descriptive or procedural claim. No technical reassessment, claim split, or evidence reinterpretation was performed in this integration pass.

---

# CLM-010 Review Package

## Claim Information

Claim ID: CLM-010

Claim Title: Official procedures specify First Level Checking arrangements, access controls, and engineering checks for EVMs and VVPATs.

Official Claim: Official procedures specify First Level Checking arrangements, access controls, and engineering checks for EVMs and VVPATs.

Current CTM Status: Not Yet Evaluated

Volumes Referenced: Volume III, Volume IV

## Traceability

Evidence IDs:

- `EV-ECI-01-016`
- `EV-ECI-01-017`
- `EV-ECI-01-053`
- `EV-ECI-01-076`
- `EV-ECI-01-101`
- `EV-ECI-01-102`
- `EV-ECI-01-103`
- `EV-ECI-01-104`
- `EV-ECI-01-105`
- `EV-ECI-01-106`
- `EV-ECI-01-107`
- `EV-ECI-01-108`
- `EV-ECI-01-110`
- `EV-ECI-01-247`
- `EV-ECI-01-258`
- `EV-ECI-01-310`
- `EV-ECI-01-311`
- `EV-ECI-01-315`
- `EV-ECI-01-316`
- `EV-ECI-01-317`
- `EV-ECI-01-318`
- `EV-ECI-01-324`
- `EV-ECI-01-325`
- `EV-ECI-01-340`
- `EV-MISC-01-038`
- `EV-MISC-01-039`
- `EV-MISC-01-040`
- `EV-MISC-01-041`
- `EV-MISC-01-077`
- `EV-MISC-01-078`

Source IDs:

- `ECI-01`
- `MISC-01`

Related Findings:

- `HWA-001`
- `MEM-001`
- `VVPAT-001`

Related Trust Assumptions:

- None explicitly identified in repository metadata.

## Official Evidence

### EV-ECI-01-016

- Evidence ID: `EV-ECI-01-016`
- Source ID: `ECI-01`
- Page Number: 10
- Exact extracted text:

```text
FIRST LEVEL CHECKING (FLC) OF EVMs & VVPATs
2.1 Overall Responsibility of FLC – DEO is responsible for overall FLC process and to ensure
strict adherence & compliance of FLC instructions by appointing an Addl./Dy. DEO, fully
trained with FLC process, as FLC supervisor.
2.2 WHEN FLC TO BE PLANNED:
• Before every General and Bye-election to State Legislative Assembly and Lok Sabha.
• Within one – month of occurrence of vacancy in case of bye-election.
• Around P-120 day in case of General Election to State Legislative Assembly and P-180 day
in case of Lok Sabha
• Complete FLC preferably before issue of notification calling the election.
2.3 SCHEDULE OF FLC:
• CEO/DEO to prepare Schedule for FLC in consultation with EVM Manufacturers (ECIL
& BEL).
Intimation to political parties:
```

- Repository notes: Section Title: CHAPTER-2; Topic: VVPAT; Testing / Preparation; Manufacturing / Firmware; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-017

- Evidence ID: `EV-ECI-01-017`
- Source ID: `ECI-01`
- Page Number: 10
- Exact extracted text:

```text
• Ensure presence of representatives of political parties during FLC.
• Communicate FLC schedule to every National and State level recognised party at the district
headquarters and endorse copy to State headquarters in writing atleast 2 days before the
beginning of FLC.
• Record their signatures every day on the register kept at FLC Hall in Annexure-3.
• Ensure timings of FLC from 9 am to 7pm on all days including holidays.
2.4 Arrangements in the premises of FLC:
a. Spacious hall to accommodate the EVMs/VVPATs, officials nominated by DEO, engineers
of BEL/ECIL and the representatives of political parties.
b. Large, well-lit, well ventilated and dust free hall. Non-heating high illumination LED lights to
be installed so that each table is brightly lit.
c. FLC area to be fully barricaded and sanitized by police.
d. Ensure the hall is free from any electronic components device, except those permitted by the
Commission for the purpose of recording FLC process etc.
```

- Repository notes: Section Title: CHAPTER-2; Topic: VVPAT; Testing / Preparation; Manufacturing / Firmware; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-053

- Evidence ID: `EV-ECI-01-053`
- Source ID: `ECI-01`
- Page Number: 23
- Exact extracted text:

```text
• For mock drill of VVPAT slips counting, a dummy VVPAT Counting Booth (VCB) shall be
made.
• For mock drill atleast 500 VVPAT slips shall be generated.
• Mock drill of VVPAT shall be conducted in the presence of the ECI Observer.
DESTRUCTION OF VVPAT SLIPS GENERATED DURING TRAINING &
AWARENESS
 Destruction of VVPAT slips generated during the training and awareness using Paper
Shredding Machine on a daily basis, in the presence of a Gazetted Officer duly nominated
by the DEO.
 Issuance of a certificate by the Nodal Officer in-charge of Training and Awareness exercise
regarding the daily destruction of all VVPAT as per Commission’s direction.
 Further, the DEO shall submit a Certificate to the respective CEO on P-3 day for the entire
district attesting the compliance of these instructions.
NOTE: Use only FLC-ok EVMs & VVPATs with dummy symbols for training,
```

- Repository notes: Section Title: • For mock drill of VVPAT slips counting, a dummy VVPAT Counting Booth (VCB) shall be; Topic: VVPAT; Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-076

- Evidence ID: `EV-ECI-01-076`
- Source ID: `ECI-01`
- Page Number: 28
- Exact extracted text:

```text
• The above instructions will also apply mutatis mutandis to the storage of the voting machines
during the interval between the original count and the recount, if any.
```

- Repository notes: Section Title: 6.1.4 Protocol for Polled EVMs:; Topic: Hardware Description; Vote Recording / Counting; Memory / Storage; Related Findings: HWA-001, MEM-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-101

- Evidence ID: `EV-ECI-01-101`
- Source ID: `ECI-01`
- Page Number: 32
- Exact extracted text:

```text
Intra-State (inter-district) shifting of First Level Checking (FLC) completed EVMs/
VVPATs:
```

- Repository notes: Section Title: Intra-State (inter-district) shifting of First Level Checking (FLC) completed EVMs/; Topic: VVPAT; Testing / Preparation; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-102

- Evidence ID: `EV-ECI-01-102`
- Source ID: `ECI-01`
- Page Number: 32
- Exact extracted text:

```text
(i) De-novo FLC in the district where these units are being shifted.
(ii) During Parliamentary election, within the Parliamentary Constituency (covering more than
one district)
```

- Repository notes: Section Title: Intra-State (inter-district) shifting of First Level Checking (FLC) completed EVMs/; Topic: Hardware Description; Testing / Preparation; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-103

- Evidence ID: `EV-ECI-01-103`
- Source ID: `ECI-01`
- Page Number: 32
- Exact extracted text:

```text
• BEFORE first randomization of EVMs/VVPATs, ensure de-novo FLC of the EVMs/
VVPATs.
```

- Repository notes: Section Title: Intra-State (inter-district) shifting of First Level Checking (FLC) completed EVMs/; Topic: VVPAT; Testing / Preparation; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-104

- Evidence ID: `EV-ECI-01-104`
- Source ID: `ECI-01`
- Page Number: 32
- Exact extracted text:

```text
• AFTER first randomization of EVMs/VVPATs, there is no need of FLC of the EVMs/
VVPATs.
```

- Repository notes: Section Title: Intra-State (inter-district) shifting of First Level Checking (FLC) completed EVMs/; Topic: VVPAT; Testing / Preparation; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-105

- Evidence ID: `EV-ECI-01-105`
- Source ID: `ECI-01`
- Page Number: 32
- Exact extracted text:

```text
(i) FLC of these EVMs/VVPATs is not required, subject to the following conditions: -
```

- Repository notes: Section Title: Intra-State (inter-district) shifting of First Level Checking (FLC) completed EVMs/; Topic: VVPAT; Testing / Preparation; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-106

- Evidence ID: `EV-ECI-01-106`
- Source ID: `ECI-01`
- Page Number: 32
- Exact extracted text:

```text
(a) For General Election to State Legislative Assembly, from one Assembly Constituency
to another Assembly Constituency after first randomization of EVMs/VVPATs, ensure
de- novo FLC of the EVMs/VVPATs.
```

- Repository notes: Section Title: Intra-State (inter-district) shifting of First Level Checking (FLC) completed EVMs/; Topic: VVPAT; Testing / Preparation; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-107

- Evidence ID: `EV-ECI-01-107`
- Source ID: `ECI-01`
- Page Number: 32
- Exact extracted text:

```text
(b) For Parliamentary election, from one Parliamentary Constituency to another Parliamentary
Constituency after first randomization of EVMs/VVPATs, ensure de-novo First Level
Checking of the EVMs/VVPATs.
```

- Repository notes: Section Title: Intra-State (inter-district) shifting of First Level Checking (FLC) completed EVMs/; Topic: VVPAT; Testing / Preparation; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-108

- Evidence ID: `EV-ECI-01-108`
- Source ID: `ECI-01`
- Page Number: 32
- Exact extracted text:

```text
(ii) In case of simultaneous elections to Assembly and Parliamentary constituencies, FLC of
EVMs/VVPATs is conducted, if EVMs/VVPATs pertaining to Assembly election are
required to be used in Parliamentary constituency or vice-versa.
```

- Repository notes: Section Title: Intra-State (inter-district) shifting of First Level Checking (FLC) completed EVMs/; Topic: VVPAT; Testing / Preparation; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-110

- Evidence ID: `EV-ECI-01-110`
- Source ID: `ECI-01`
- Page Number: 32
- Exact extracted text:

```text
a) Monitor the end-to-end movement of all GPS enabled vehicle carrying all EVMs and
VVPATs including Reserve EVMs and VVPATs at all times.
```

- Repository notes: Section Title: Intra-State (inter-district) shifting of First Level Checking (FLC) completed EVMs/; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-247

- Evidence ID: `EV-ECI-01-247`
- Source ID: `ECI-01`
- Page Number: 77
- Exact extracted text:

```text
District Election Officer
(Testing Checking & Allocation of EVMs & VVPATs Assembly Constituency/Segment wise)
• Custodian of EVMs & VVPATs
• First Level Checking (FLC) of EVMs & VVPATs done at his level by the Manufacturers
• Representatives of Recognized National & State Political Parties participate in the FLC
process.
• First Randomization of EVMs & VVPATs done after FLC to allocate EVMs assembly
constituency/segment wise.
```

- Repository notes: Section Title: Polling Parties; Topic: VVPAT; Testing / Preparation; Manufacturing / Firmware; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-258

- Evidence ID: `EV-ECI-01-258`
- Source ID: `ECI-01`
- Page Number: 81
- Exact extracted text:

```text
polling station or at a place fixed for the poll, the returning officer shall forthwith report the
matter to the ECI.
2) Thereupon the Election Commission shall, after taking all material
Circumstances into account; either—
a) declare the poll at that polling station or place to be void, appoint a day, and fix the hours,
for taking a fresh poll at that polling station or place and notify the day so appointed and the
hours so fixed in such manner as it may deem fit, or
b) if satisfied that the result of a fresh poll at that polling station or place will not, in any way,
affect the result of the election or that 5[the mechanical failure of the voting machine or] the
error or irregularity in procedure is not material, issue such directions to the returning officer
as it may deem proper for the further conduct and completion of the election.
The provisions of this Act and of any rules or orders made there under shall apply to every
such fresh poll as they apply to the original poll.]
135A. Offence of booth capturing.—
```

- Repository notes: Section Title: polling station or at a place fixed for the poll, the returning officer shall forthwith report the; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-310

- Evidence ID: `EV-ECI-01-310`
- Source ID: `ECI-01`
- Page Number: 102
- Exact extracted text:

```text
Annexure - 3
(Attendance Register for Political Parties-FLC Hall)
Name of State/UT:
Name of District:
Address of FLC hall:
Date:……………………….
S.No. Name of Name of Identity Signature of Remarks, if
National/State representative of document representative any.
Party political party with No. with date
party affiliation
```

- Repository notes: Section Title: Page 102; Topic: Testing / Preparation; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-311

- Evidence ID: `EV-ECI-01-311`
- Source ID: `ECI-01`
- Page Number: 103
- Exact extracted text:

```text
Annexure - 4
Part-I (Inspection Report of arrangement for FLC)
Name of State/UT:………………………………………………….
Name of District:……………………………………………………
Address of FLC Hall:……………………………………………….
EVMs/VVPATs of BEL/ECIL:……………………………………..
Date:……………..
S. No. Particulars Report
1. Total Number of Polling Stations.
2. Quantity of units
(a) Balloting Units
(b) Control Units
(c) VVPATs
3. Number of engineers deployed by BEL/ECIL.
```

- Repository notes: Section Title: Page 103; Topic: VVPAT; Hardware Description; Testing / Preparation; Vote Recording / Counting; Manufacturing / Firmware; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-315

- Evidence ID: `EV-ECI-01-315`
- Source ID: `ECI-01`
- Page Number: 104
- Exact extracted text:

```text
Part-II (Inspection Report of quality of FLC)
Name of State/UT:………………………………………………….
Name of District:……………………………………………………
Address of FLC Hall:……………………………………………….
EVMs/VVPATs of BEL/ECIL:……………………………………..
Date:……………………..
S. No. Particulars Report
1. Total Number of Polling Stations.
2. Quantity of units subject to FLC
(a) Balloting Units
(b) Control Units
(c) VVPATs
3. Total number of BEL/ECIL authorised engineers present.
4. Date of FLC start
```

- Repository notes: Section Title: Part-II (Inspection Report of quality of FLC); Topic: VVPAT; Hardware Description; Testing / Preparation; Vote Recording / Counting; Manufacturing / Firmware; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-316

- Evidence ID: `EV-ECI-01-316`
- Source ID: `ECI-01`
- Page Number: 104
- Exact extracted text:

```text
5. Quantity of units FLC done sofar
(a) Balloting Units
(b) Control Units
(c) VVPATs
6. Name and designation of FLC Supervisor appointed by DEO
7. Photocopies of attendance register of political parties
8. Who is monitoring Webcasting of FLC process in the Control Room?
9. SoP to confirm that all components of the EVMs are original is available
with authorised engineers of BEL/ECIL.
10. SoP mentioning the step-by-step instructions of checking of the machines
is pasted prominently at FLC hall.
```

- Repository notes: Section Title: Part-II (Inspection Report of quality of FLC); Topic: VVPAT; Hardware Description; Testing / Preparation; Manufacturing / Firmware; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-317

- Evidence ID: `EV-ECI-01-317`
- Source ID: `ECI-01`
- Page Number: 105
- Exact extracted text:

```text
11. PCB and other components of EVMs are shown to the representatives of
political parties.
12. Whether DEO is conducting a daily inspection of the FLC venue and FLC
process.
13. Whether ECI instructions on FLC process are being followed in letter and
spirit.
14. Kindly mention below shortcomings or suggestions for improvement.
```

- Repository notes: Section Title: 11. PCB and other components of EVMs are shown to the representatives of; Topic: Testing / Preparation; Manufacturing / Firmware; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-318

- Evidence ID: `EV-ECI-01-318`
- Source ID: `ECI-01`
- Page Number: 106
- Exact extracted text:

```text
Annexure - 5
(Certification of EVMs by BEL/ECIL)
Name of State/UT:
Name of District:
Address of hall:
Date:
It is certified that tests prescribed by BEL/ECIL to ascertain that all components are original
were carried out on the EVMs listed below on…........................................................................(date).
On the basis of these tests it is certified that all components of the EVMs listed below are
original.
CU Identification No. BU Identification No.
```

- Repository notes: Section Title: Page 106; Topic: Manufacturing / Firmware; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-324

- Evidence ID: `EV-ECI-01-324`
- Source ID: `ECI-01`
- Page Number: 111
- Exact extracted text:

```text
Annexure - 10
(Certificate on arrangement for FLC by DEO)
Name of State/UT:
Name of District:
Address of FLC hall:
Date:…………………..
S.No. Particulars (Yes/No)
1 Whether FLC hall is sufficiently large to accommodate the EVMs and VVPATs
to be checked, officials nominated by the DEO, engineers of BEL and ECIL and
also representatives of political
parties.
2 Whether FLC Hall well-lighted, well ventilated and dust free.
3 Whether FLC area has been barricaded and sanitized by police
4 Whether adequate arrangement of fire extinguishers and fire alarm
```

- Repository notes: Section Title: Page 111; Topic: VVPAT; Testing / Preparation; Manufacturing / Firmware; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-325

- Evidence ID: `EV-ECI-01-325`
- Source ID: `ECI-01`
- Page Number: 111
- Exact extracted text:

```text
has been made inside and outside the hall.
5 Whether hall is free from any other electronic device or components
of electronic devices
6 Whether facilities of drinking water, toilet, first aid etc are available
7 Whether there is only one entry and exit point to the hall and guarded by armed
police force round the clock.
8 Whether door frame, metal detector are installed
9 Whether arrangement for frisking has been made
10 Whether Identity Cards for entry into the FLC hall to the authorized officials/
Representatives of political parties have been issued by the
District Election Officer
```

- Repository notes: Section Title: Page 111; Topic: Procedural Safeguard / Chain of Custody; Testing / Preparation; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-340

- Evidence ID: `EV-ECI-01-340`
- Source ID: `ECI-01`
- Page Number: 124
- Exact extracted text:

```text
Part-I
(Certification of EVMs by BEL/ECIL)
Name of State/UT:
Name of District:
Name of Assembly/Parliamentary Constituency:
Address of hall:
Date:
It is certified that tests prescribed by BEL/ECIL to ascertain that all components are original
were carried out on the Balloting Unit listed below on….................................................(date). On
the basis of these
tests it is certified that all components of the Balloting Unit listed below are original.
BU Identification No.
```

- Repository notes: Section Title: Part-I; Topic: Hardware Description; Manufacturing / Firmware; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-038

- Evidence ID: `EV-MISC-01-038`
- Source ID: `MISC-01`
- Page Number: 30
- Exact extracted text:

```text
District Election Officer
 Custodian of EVMs
```

- Repository notes: Section Title:  First Level Checking (FLC) of EVMs done at his level by the; Topic: Official Technical / Procedural Claim; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-039

- Evidence ID: `EV-MISC-01-039`
- Source ID: `MISC-01`
- Page Number: 30
- Exact extracted text:

```text
 First Level Checking (FLC) of EVMs done at his level by the
Manufacturers
```

- Repository notes: Section Title:  First Level Checking (FLC) of EVMs done at his level by the; Topic: Testing / Preparation; Manufacturing / Firmware; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-040

- Evidence ID: `EV-MISC-01-040`
- Source ID: `MISC-01`
- Page Number: 30
- Exact extracted text:

```text
 Representatives of Recognized National & State Political Parties
participate in the FLC process.
```

- Repository notes: Section Title:  First Level Checking (FLC) of EVMs done at his level by the; Topic: Testing / Preparation; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-041

- Evidence ID: `EV-MISC-01-041`
- Source ID: `MISC-01`
- Page Number: 30
- Exact extracted text:

```text
 First Randomization of EVMs done after FLC to allocate EVMs
assembly/assembly segment wise.
```

- Repository notes: Section Title:  First Level Checking (FLC) of EVMs done at his level by the; Topic: Testing / Preparation; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-077

- Evidence ID: `EV-MISC-01-077`
- Source ID: `MISC-01`
- Page Number: 57
- Exact extracted text:

```text
2. First Level Checking
Supervision of FLC
o Under close supervision of DEO
o FLC Supervisor appointed by DEO
o CEO/DEO to monitor through web cast & report to ECI
o Quality check of FLC by Nodal Officer
o FLC completion certificate to ECI
```

- Repository notes: Section Title: 2. First Level Checking; Topic: Testing / Preparation; Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-078

- Evidence ID: `EV-MISC-01-078`
- Source ID: `MISC-01`
- Page Number: 58
- Exact extracted text:

```text
2. First Level Checking
 Disposal of VVPAT slips generated during FLC on daily basis
```

- Repository notes: Section Title: 2. First Level Checking; Topic: VVPAT; Testing / Preparation; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

## Source Inventory

### ECI-01

- Source ID: `ECI-01`
- Repository filename: `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Reference identifier: `ECI-01`
- Reference row: | ECI-01 | Manual on Electronic Voting Machine and VVPAT | `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf` | ECI, inferred from filename | TODO | TODO | Metadata not yet verified. |

### MISC-01

- Source ID: `MISC-01`
- Repository filename: `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Reference identifier: `MISC-01`
- Reference row: | MISC-01 | Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail | `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

## Relevant Source Extracts

- Official evidence excerpts already present in the repository are included above under `Official Evidence`.
- No separate repository source-excerpt file was identified for this claim.
- Original source reference: `ECI-01` -> `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Original source reference: `MISC-01` -> `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`

## Cross References

Related claims:

- None explicitly identified in repository metadata.

Related findings:

- `HWA-001`
- `MEM-001`
- `VVPAT-001`

Related trust assumptions:

- None explicitly identified in repository metadata.

Related appendices:

- None explicitly identified in repository metadata.

Related report sections:

- Volume III: Hardware Architecture Assessment (line 739)
- Volume IV: Trust Model and Security Assumptions (line 1044)

## Repository Validation

Missing evidence:

- None.

Missing source IDs:

- None.

Missing report sections:

- None.

Placeholder references:

- `ECI-01`
- `MISC-01`

OCR verification flags:

- None.

TODO markers:

- `ECI-01`
- `EV-ECI-01-310`
- `EV-ECI-01-325`
- `EV-MISC-01-038`
- `EV-MISC-01-040`
- `EV-MISC-01-041`
- `EV-MISC-01-077`
- `MISC-01`

## Reviewer Workspace

### Official Evidence Summary

The linked official evidence entries document the claim recorded for `CLM-010`.

- Official claim: Official procedures specify First Level Checking arrangements, access controls, and engineering checks for EVMs and VVPATs.
- Evidence IDs: `EV-ECI-01-016`, `EV-ECI-01-017`, `EV-ECI-01-053`, `EV-ECI-01-076`, `EV-ECI-01-101`, `EV-ECI-01-102`, `EV-ECI-01-103`, `EV-ECI-01-104`, `EV-ECI-01-105`, `EV-ECI-01-106`, `EV-ECI-01-107`, `EV-ECI-01-108`, `EV-ECI-01-110`, `EV-ECI-01-247`, `EV-ECI-01-258`, `EV-ECI-01-310`, `EV-ECI-01-311`, `EV-ECI-01-315`, `EV-ECI-01-316`, `EV-ECI-01-317`, `EV-ECI-01-318`, `EV-ECI-01-324`, `EV-ECI-01-325`, `EV-ECI-01-340`, `EV-MISC-01-038`, `EV-MISC-01-039`, `EV-MISC-01-040`, `EV-MISC-01-041`, `EV-MISC-01-077`, `EV-MISC-01-078`
- Source IDs: `ECI-01`, `MISC-01`
- Volumes referenced: Volume III, Volume IV

### Independent Technical Evidence

No independent technical evidence is integrated in this compact reviewer section for this claim. The evaluation is limited to the cited repository evidence and the completed reviewer finding supplied for integration.

### Technical Analysis

No additional technical analysis is added in this integration pass. The claim is treated within the descriptive or procedural scope stated in the claim traceability matrix.

### Assurance Assessment

Supported within the stated claim scope. The assurance distinction remains limited: the repository records official documentation and procedural descriptions, but this integration does not independently verify implementation effectiveness, deployment completeness, operational compliance, or resistance to all tampering scenarios.

### Evidence Gaps

No claim-specific evidence gaps were supplied for this compact evaluation beyond the repository validation flags already present in this package, including placeholder references, OCR verification flags, and TODO markers where listed.

### Auditor Questions

No claim-specific auditor questions were supplied for this compact evaluation.

### Preliminary Finding

**Status: Supported**

**Rationale:** The repository evidence package contains official-document evidence for the claim as worded in the claim traceability matrix. This finding supports the presence and traceability of the official claim within the cited source material. It does not convert documented procedure into demonstrated implementation, official assertion into independent verification, architecture into deployment assurance, OTP firmware into firmware authenticity, or procedural controls into proof that tampering is impossible.

### References

Repository references used by this review package:

- `ECI-01`
- `MISC-01`

Supporting evidence entries:

- `EV-ECI-01-016`
- `EV-ECI-01-017`
- `EV-ECI-01-053`
- `EV-ECI-01-076`
- `EV-ECI-01-101`
- `EV-ECI-01-102`
- `EV-ECI-01-103`
- `EV-ECI-01-104`
- `EV-ECI-01-105`
- `EV-ECI-01-106`
- `EV-ECI-01-107`
- `EV-ECI-01-108`
- `EV-ECI-01-110`
- `EV-ECI-01-247`
- `EV-ECI-01-258`
- `EV-ECI-01-310`
- `EV-ECI-01-311`
- `EV-ECI-01-315`
- `EV-ECI-01-316`
- `EV-ECI-01-317`
- `EV-ECI-01-318`
- `EV-ECI-01-324`
- `EV-ECI-01-325`
- `EV-ECI-01-340`
- `EV-MISC-01-038`
- `EV-MISC-01-039`
- `EV-MISC-01-040`
- `EV-MISC-01-041`
- `EV-MISC-01-077`
- `EV-MISC-01-078`

Related report volumes: Volume III, Volume IV

Related findings recorded in repository metadata: `HWA-001`, `MEM-001`, `VVPAT-001`

Related trust assumptions recorded in repository metadata: None identified in repository metadata.

### Editorial Notes

Compact reviewer integration form used for this descriptive or procedural claim. No technical reassessment, claim split, or evidence reinterpretation was performed in this integration pass.

---

# CLM-011 Review Package

## Claim Information

Claim ID: CLM-011

Claim Title: Official procedures specify handling of defective, repaired, replaced, or disposed EVM/VVPAT units.

Official Claim: Official procedures specify handling of defective, repaired, replaced, or disposed EVM/VVPAT units.

Current CTM Status: Not Yet Evaluated

Volumes Referenced: Volume III, Volume IV

## Traceability

Evidence IDs:

- `EV-MISC-02-009`
- `EV-MISC-02-162`
- `EV-MISC-03-185`
- `EV-MISC-03-186`

Source IDs:

- `MISC-02`
- `MISC-03`

Related Findings:

- `MEM-001`

Related Trust Assumptions:

- None explicitly identified in repository metadata.

## Official Evidence

### EV-MISC-02-009

- Evidence ID: `EV-MISC-02-009`
- Source ID: `MISC-02`
- Page Number: 6
- Exact extracted text:

```text
E Dos and Don’ts 45
F Storage of EVMs 46
G Disposal of EVMs 46
H RTC Calibration 49
```

- Repository notes: Section Title: A Prior to the Date of Poll (At the Returning Officer’s Headquarters) 41 ,; Topic: Memory / Storage; Related Findings: MEM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-162

- Evidence ID: `EV-MISC-02-162`
- Source ID: `MISC-02`
- Page Number: 53
- Exact extracted text:

```text
9. Proper ventilation for good air circulation / lighting should be provided for the
‘ building.
10. There should be no seepage of water from ceiling, sidewalls and floor. If required,
tarpaulin covers may be used to protect the boxes.
|
| G. DISPOSAL OF EVMS
(a) After useful life, EVM shall be handed over to disposal agencies (approved
j by the State/Central Pollution Control Board) for suitable disposal. It shall
| be ensured that the Printed Circuit Boards are crushed at the time of
| disposal to prevent unauthorised use.
a af rs P a a ‘
« Z ¥ 1 -
7 ra
```

- Repository notes: Section Title: Page 53; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-185

- Evidence ID: `EV-MISC-03-185`
- Source ID: `MISC-03`
- Page Number: 76
- Exact extracted text:

```text
-FO=
G. DISPOSAL OF EVMS
```

- Repository notes: Section Title: (a) After useful life, EVM must be handed over to disposal agencies {approved by the; Topic: Official Technical / Procedural Claim; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-186

- Evidence ID: `EV-MISC-03-186`
- Source ID: `MISC-03`
- Page Number: 76
- Exact extracted text:

```text
(a) After useful life, EVM must be handed over to disposal agencies {approved by the
State/Central Pollution Control Board) for suitable disposal. It must be ensured that
the Printed Circuit Boards are crushed at the time of disposal to prevent unauthorised
use.
```

- Repository notes: Section Title: (a) After useful life, EVM must be handed over to disposal agencies {approved by the; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

## Source Inventory

### MISC-02

- Source ID: `MISC-02`
- Repository filename: `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf`
- Reference identifier: `MISC-02`
- Reference row: | MISC-02 | Electronic Voting Machine Mk IV Instruction Manual | `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

### MISC-03

- Source ID: `MISC-03`
- Repository filename: `sources/official/EVM Multipost.pdf`
- Reference identifier: `MISC-03`
- Reference row: | MISC-03 | EVM Multipost | `sources/official/EVM Multipost.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

## Relevant Source Extracts

- Official evidence excerpts already present in the repository are included above under `Official Evidence`.
- No separate repository source-excerpt file was identified for this claim.
- Original source reference: `MISC-02` -> `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf`
- Original source reference: `MISC-03` -> `sources/official/EVM Multipost.pdf`

## Cross References

Related claims:

- None explicitly identified in repository metadata.

Related findings:

- `MEM-001`

Related trust assumptions:

- None explicitly identified in repository metadata.

Related appendices:

- None explicitly identified in repository metadata.

Related report sections:

- Volume III: Hardware Architecture Assessment (line 739)
- Volume IV: Trust Model and Security Assumptions (line 1044)

## Repository Validation

Missing evidence:

- None.

Missing source IDs:

- None.

Missing report sections:

- None.

Placeholder references:

- `MISC-02`
- `MISC-03`

OCR verification flags:

- `EV-MISC-02-009`
- `EV-MISC-02-162`
- `EV-MISC-03-185`
- `EV-MISC-03-186`

TODO markers:

- `EV-MISC-02-162`
- `EV-MISC-03-185`
- `EV-MISC-03-186`
- `MISC-02`
- `MISC-03`

## Reviewer Workspace

### Official Evidence Summary

The linked official evidence entries document the claim recorded for `CLM-011`.

- Official claim: Official procedures specify handling of defective, repaired, replaced, or disposed EVM/VVPAT units.
- Evidence IDs: `EV-MISC-02-009`, `EV-MISC-02-162`, `EV-MISC-03-185`, `EV-MISC-03-186`
- Source IDs: `MISC-02`, `MISC-03`
- Volumes referenced: Volume III, Volume IV

### Independent Technical Evidence

No independent technical evidence is integrated in this compact reviewer section for this claim. The evaluation is limited to the cited repository evidence and the completed reviewer finding supplied for integration.

### Technical Analysis

No additional technical analysis is added in this integration pass. The claim is treated within the descriptive or procedural scope stated in the claim traceability matrix.

### Assurance Assessment

Supported within the stated claim scope. The assurance distinction remains limited: the repository records official documentation and procedural descriptions, but this integration does not independently verify implementation effectiveness, deployment completeness, operational compliance, or resistance to all tampering scenarios.

### Evidence Gaps

No claim-specific evidence gaps were supplied for this compact evaluation beyond the repository validation flags already present in this package, including placeholder references, OCR verification flags, and TODO markers where listed.

### Auditor Questions

No claim-specific auditor questions were supplied for this compact evaluation.

### Preliminary Finding

**Status: Supported**

**Rationale:** The repository evidence package contains official-document evidence for the claim as worded in the claim traceability matrix. This finding supports the presence and traceability of the official claim within the cited source material. It does not convert documented procedure into demonstrated implementation, official assertion into independent verification, architecture into deployment assurance, OTP firmware into firmware authenticity, or procedural controls into proof that tampering is impossible.

### References

Repository references used by this review package:

- `MISC-02`
- `MISC-03`

Supporting evidence entries:

- `EV-MISC-02-009`
- `EV-MISC-02-162`
- `EV-MISC-03-185`
- `EV-MISC-03-186`

Related report volumes: Volume III, Volume IV

Related findings recorded in repository metadata: `MEM-001`

Related trust assumptions recorded in repository metadata: None identified in repository metadata.

### Editorial Notes

Compact reviewer integration form used for this descriptive or procedural claim. No technical reassessment, claim split, or evidence reinterpretation was performed in this integration pass.

---

# CLM-012 Review Package

## Claim Information

Claim ID: CLM-012

Claim Title: Official procedures specify training, awareness, and demonstration activities for EVMs and VVPATs.

Official Claim: Official procedures specify training, awareness, and demonstration activities for EVMs and VVPATs.

Current CTM Status: Not Yet Evaluated

Volumes Referenced: Volume II, Volume IV

## Traceability

Evidence IDs:

- `EV-ECI-01-046`

Source IDs:

- `ECI-01`

Related Findings:

- `HWA-001`
- `VVPAT-001`

Related Trust Assumptions:

- None explicitly identified in repository metadata.

## Official Evidence

### EV-ECI-01-046

- Evidence ID: `EV-ECI-01-046`
- Source ID: `ECI-01`
- Page Number: 20
- Exact extracted text:

```text
i. Deputation of fully trained authorized officials by DEO for training and awareness purpose.
ii. No demonstration in an open area to shield VVPATs from direct sunlight.
iii. Keep the Ballot Unit and VVPAT together so that voters can see the printed paper slip in
VVPAT.
iv. Explain the Voters about the process of using EVM with VVPAT and also about the use of
VVPAT with EVM in elections.
```

- Repository notes: Section Title: CHAPTER-5; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

## Source Inventory

### ECI-01

- Source ID: `ECI-01`
- Repository filename: `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Reference identifier: `ECI-01`
- Reference row: | ECI-01 | Manual on Electronic Voting Machine and VVPAT | `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf` | ECI, inferred from filename | TODO | TODO | Metadata not yet verified. |

## Relevant Source Extracts

- Official evidence excerpts already present in the repository are included above under `Official Evidence`.
- No separate repository source-excerpt file was identified for this claim.
- Original source reference: `ECI-01` -> `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`

## Cross References

Related claims:

- None explicitly identified in repository metadata.

Related findings:

- `HWA-001`
- `VVPAT-001`

Related trust assumptions:

- None explicitly identified in repository metadata.

Related appendices:

- None explicitly identified in repository metadata.

Related report sections:

- Volume II: System Architecture and Trust Model (line 329)
- Volume IV: Trust Model and Security Assumptions (line 1044)

## Repository Validation

Missing evidence:

- None.

Missing source IDs:

- None.

Missing report sections:

- None.

Placeholder references:

- `ECI-01`

OCR verification flags:

- None.

TODO markers:

- `ECI-01`

## Reviewer Workspace

### Official Evidence Summary

The linked official evidence entries document the claim recorded for `CLM-012`.

- Official claim: Official procedures specify training, awareness, and demonstration activities for EVMs and VVPATs.
- Evidence IDs: `EV-ECI-01-046`
- Source IDs: `ECI-01`
- Volumes referenced: Volume II, Volume IV

### Independent Technical Evidence

No independent technical evidence is integrated in this compact reviewer section for this claim. The evaluation is limited to the cited repository evidence and the completed reviewer finding supplied for integration.

### Technical Analysis

No additional technical analysis is added in this integration pass. The claim is treated within the descriptive or procedural scope stated in the claim traceability matrix.

### Assurance Assessment

Supported within the stated claim scope. The assurance distinction remains limited: the repository records official documentation and procedural descriptions, but this integration does not independently verify implementation effectiveness, deployment completeness, operational compliance, or resistance to all tampering scenarios.

### Evidence Gaps

No claim-specific evidence gaps were supplied for this compact evaluation beyond the repository validation flags already present in this package, including placeholder references, OCR verification flags, and TODO markers where listed.

### Auditor Questions

No claim-specific auditor questions were supplied for this compact evaluation.

### Preliminary Finding

**Status: Supported**

**Rationale:** The repository evidence package contains official-document evidence for the claim as worded in the claim traceability matrix. This finding supports the presence and traceability of the official claim within the cited source material. It does not convert documented procedure into demonstrated implementation, official assertion into independent verification, architecture into deployment assurance, OTP firmware into firmware authenticity, or procedural controls into proof that tampering is impossible.

### References

Repository references used by this review package:

- `ECI-01`

Supporting evidence entries:

- `EV-ECI-01-046`

Related report volumes: Volume II, Volume IV

Related findings recorded in repository metadata: `HWA-001`, `VVPAT-001`

Related trust assumptions recorded in repository metadata: None identified in repository metadata.

### Editorial Notes

Compact reviewer integration form used for this descriptive or procedural claim. No technical reassessment, claim split, or evidence reinterpretation was performed in this integration pass.

---

# CLM-013 Review Package

## Claim Information

Claim ID: CLM-013

Claim Title: Official procedures specify randomization and allocation of EVMs and VVPATs.

Official Claim: Official procedures specify randomization and allocation of EVMs and VVPATs.

Current CTM Status: Not Yet Evaluated

Volumes Referenced: Volume II, Volume IV

## Traceability

Evidence IDs:

- `EV-ECI-01-031`
- `EV-ECI-01-033`
- `EV-ECI-01-039`
- `EV-ECI-01-058`
- `EV-ECI-01-115`
- `EV-ECI-01-117`
- `EV-ECI-01-118`
- `EV-ECI-01-119`
- `EV-ECI-01-207`
- `EV-ECI-01-214`
- `EV-ECI-01-375`
- `EV-ECI-01-378`
- `EV-ECI-01-379`
- `EV-MISC-01-013`
- `EV-MISC-01-084`
- `EV-MISC-01-085`
- `EV-MISC-01-086`
- `EV-MISC-01-087`
- `EV-MISC-01-089`
- `EV-MISC-01-090`

Source IDs:

- `ECI-01`
- `MISC-01`

Related Findings:

- `HWA-001`
- `MEM-001`
- `VVPAT-001`

Related Trust Assumptions:

- None explicitly identified in repository metadata.

## Official Evidence

### EV-ECI-01-031

- Evidence ID: `EV-ECI-01-031`
- Source ID: `ECI-01`
- Page Number: 15
- Exact extracted text:

```text
CHAPTER – 3
FIRST RANDOMIZATION OF EVM/VVPATs
3.1 Steps for First Randomization to be done by DEO:-
```

- Repository notes: Section Title: Before 1st Randomization, take out 10% EVMs and VVPATs for training and awareness; Topic: VVPAT; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-033

- Evidence ID: `EV-ECI-01-033`
- Source ID: `ECI-01`
- Page Number: 15
- Exact extracted text:

```text
Conduct First Randomization in the presence of the representatives
of recognized political parties
In case of General/Bye- In case of General/ In case of Simultaneous Exceptional cases:
elections to Legislative Bye-elections to Lok Elections to the In case Assembly
Assembly, Allocate Sabha, Allocate EVMs Lok Sabha and State Constituency/Segment
EVMs and VVPATs and VVPATs Assembly Legislative Assembly, is falling in two or
Assembly Constituency- Segment-wise. Allocate EVMs and more districts (Refer
wise. VVPATs Assembly Scenario-4)
Segment-wise (for PC),
as well as, Assembly
Constituency-wise (for
SLA).
```

- Repository notes: Section Title: Before 1st Randomization, take out 10% EVMs and VVPATs for training and awareness; Topic: VVPAT; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-039

- Evidence ID: `EV-ECI-01-039`
- Source ID: `ECI-01`
- Page Number: 17
- Exact extracted text:

```text
a b c c j k
d e f l m
g h I Shaded Area is PC
n o P
q r S
District-C
3.2. Clarification on percentage of EVMs (120%) and VVPATs (130%) to be kept for first
randomization.
(a) Randomize all the CUs and VVPATs available in the district for allocating them to AC/AS
wise. Hence, as far as possible equal percentage of Control Units, allocate to all the ACs/ASs
without retaining any CU at District level.
(b) In case of BUs of EVMs, randomize the number of BUs equivalent to number of CUs for
allocating them to AC/AS wise i.e. the percentage of BUs should be equal to percentage of
CUs at each AC/AS.
```

- Repository notes: Section Title: Page 17; Topic: VVPAT; Hardware Description; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-058

- Evidence ID: `EV-ECI-01-058`
- Source ID: `ECI-01`
- Page Number: 26
- Exact extracted text:

```text
6.1.1 Pre-Poll Storage: After first Randomization of EVMs & VVPATs till dispersal of
polling parties
```

- Repository notes: Section Title: CHAPTER - 6; Topic: VVPAT; Vote Recording / Counting; Memory / Storage; Related Findings: MEM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-115

- Evidence ID: `EV-ECI-01-115`
- Source ID: `ECI-01`
- Page Number: 34
- Exact extracted text:

```text
SECOND RANDOMIZATION OF EVMs/VVPATs
The purpose of Second Randomization is to allocate EVMs/VVPATs randomly to Polling
Stations.
```

- Repository notes: Section Title: SECOND RANDOMIZATION OF EVMs/VVPATs; Topic: VVPAT; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-117

- Evidence ID: `EV-ECI-01-117`
- Source ID: `ECI-01`
- Page Number: 34
- Exact extracted text:

```text
RO will Conduct Second Randomization in the presence of the Contesting Candidates/
their representatives
In case of General/Bye- In case of General/Bye- In case of Simultaneous Exceptional case for
elections to Legislative elections to Lok Sabha, Elections to the General/Bye Election to
Assembly, by RO of the by RO of PC concerned. Lok Sabha and State Lok Sabha: By ARO
AC concerned Legislative Assembly,
by RO of AC (for State
Legislative Assembly)
and by RO of the PC
(for PC election)
```

- Repository notes: Section Title: SECOND RANDOMIZATION OF EVMs/VVPATs; Topic: Testing / Preparation; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-118

- Evidence ID: `EV-ECI-01-118`
- Source ID: `ECI-01`
- Page Number: 34
- Exact extracted text:

```text
RO will fix a date for preparation of EVMs and VVPATs for poll (Candidate Set) after
the last date of withdrawal of candidatures and finalisation of ballot papers under
written intimation to all the contesting candidates at least 48 hours.
```

- Repository notes: Section Title: SECOND RANDOMIZATION OF EVMs/VVPATs; Topic: VVPAT; Testing / Preparation; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-119

- Evidence ID: `EV-ECI-01-119`
- Source ID: `ECI-01`
- Page Number: 34
- Exact extracted text:

```text
After second randomization, provide list of randomized BUs, CUs and VVPATs (Polling
Station-wise allocation) and Reserve units along with the list of 1st Randomisation to
all the candidates and obtain written acknowledgement.
```

- Repository notes: Section Title: SECOND RANDOMIZATION OF EVMs/VVPATs; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-207

- Evidence ID: `EV-ECI-01-207`
- Source ID: `ECI-01`
- Page Number: 60
- Exact extracted text:

```text
votes, these polling stations will be excluded from the random selection of 5 (five) Polling
stations for mandatory verification of VVPAT paper slips count.
14.5.4 Mandatory Verification of VVPAT Slips:
a) The purpose of mandatory counting and matching result of VVPATs and CUs
from 5 randomly selected polling stations is to audit and test if any EVM records
votes differently vis-a-vis the slips printed by the corresponding VVPAT attached to
it. However, there are multiple scenarios where VVPAT slips are not fully removed
```

- Repository notes: Section Title: c) During the round-wise counting of EVMs, if there is any case in which the total; Topic: VVPAT; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-214

- Evidence ID: `EV-ECI-01-214`
- Source ID: `ECI-01`
- Page Number: 63
- Exact extracted text:

```text
f) The paper cards to be used for draw of lots should be four-folded in such a way that
polling station number is not visible.
g) Show each paper card to the candidates/their agents before folding and dropping in the
container.
h) Keep the paper cards in a big container and shake well before picking up 01 (one) slip by
the Returning Officer.
14.7.6 The verification of VVPAT paper slips should be done in a ‘VVPAT Counting Booth’
(VCB), specially prepared for this purpose inside the Counting Hall. The booth should be
enclosed in a wire mesh just like a bank cashier’s cabin so that no VVPAT paper slip can be
accessed by any unauthorized person. One of the Counting tables in the Counting Hall
can be converted into the VCB and can be used for normal counting of round-wise EVM
votes before the count of VVPAT slips as per random selection after the completion of
round- wise EVM counting.
14.7.7 Conduct the Verification count of the VVPAT paper slips of the randomly selected 5 (five)
```

- Repository notes: Section Title: polling stations sequentially i.e. one after another.; Topic: VVPAT; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-375

- Evidence ID: `EV-ECI-01-375`
- Source ID: `ECI-01`
- Page Number: 142
- Exact extracted text:

```text
Mandatory verification of paper slips of VVPAT of 01 randomly
selected polling station
Name of State/UT:…………………………………………………………………………….
No. and Name of Assembly/Parliamentary Constituency:…………………………………
No. and Name of Assembly Segment (in case of PC):……………………………………..
Sl. No. and name of Polling Station:………………………………………………………..
Unique ID of Control Unit:…………………………………………………………………
Unique ID of VVPAT:……………………………………………………………………..
It is certify that testing of counting of paper slips of VVPAT of 01 randomly selected polling
station has been conducted as per the instructions of the Commission.
```

- Repository notes: Section Title: Mandatory verification of paper slips of VVPAT of 01 randomly; Topic: VVPAT; Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-378

- Evidence ID: `EV-ECI-01-378`
- Source ID: `ECI-01`
- Page Number: 143
- Exact extracted text:

```text
Annexure - 29
Mandatory verification of paper slips of VVPAT of 05 randomly
selected polling stations
(To be sent to the Commission through the Zonal Secretary concerned)
Name of State/UT:…………………………………………………………………………….
No. and Name of Assembly/Parliamentary Constituency:…………………………………
No. and Name of Assembly Segment (in case of PC):……………………………………..
Sl. No. and name of Polling Station:………………………………………………………..
1. …………………………………………………………………
2. …………………………………………………………………
3. …………………………………………………………………
4. …………………………………………………………………
5. …………………………………………………………………
It is certify that the entire process of mandatory verification of counting of paper slips of VVPAT
```

- Repository notes: Section Title: of randomly selected 05 polling stations has been conducted under my close and direct oversight; Topic: VVPAT; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-379

- Evidence ID: `EV-ECI-01-379`
- Source ID: `ECI-01`
- Page Number: 143
- Exact extracted text:

```text
of randomly selected 05 polling stations has been conducted under my close and direct oversight
with strict compliance of the Commission’s instructions.
-Signature-
(Name of ECI Observer)
Observer Code:…………………
```

- Repository notes: Section Title: of randomly selected 05 polling stations has been conducted under my close and direct oversight; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-013

- Evidence ID: `EV-MISC-01-013`
- Source ID: `MISC-01`
- Page Number: 9
- Exact extracted text:

```text
STATES & UTs : (Allocate EVMs at
BEL & ECIL : Manufacture District Level and intimate to
required number of EVMs & manufacturers)
deliver to concerned District
```

- Repository notes: Section Title: Procurement of EVMs; Topic: Manufacturing / Firmware; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-084

- Evidence ID: `EV-MISC-01-084`
- Source ID: `MISC-01`
- Page Number: 61
- Exact extracted text:

```text
• Done just before ‘candidate setting’.
• Done after the Announcement
• To allocate EVMs available in an
of Election by the DEO.
AC/AS to polling stations.
• In presence of Representative
• In presence of candidates/election
of political parties list shared.
agents and list shared.
```

- Repository notes: Section Title: 4. RANDOMIZATION; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-085

- Evidence ID: `EV-MISC-01-085`
- Source ID: `MISC-01`
- Page Number: 62
- Exact extracted text:

```text
4. RANDOMIZATION
1st Randomization 2nd Randomization PS1
```

- Repository notes: Section Title: 4. RANDOMIZATION; Topic: Official Technical / Procedural Claim; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-086

- Evidence ID: `EV-MISC-01-086`
- Source ID: `MISC-01`
- Page Number: 63
- Exact extracted text:

```text
4.RANDOMIZATION
THE FOUNDATION OF EVM SECURITY
```

- Repository notes: Section Title: 4.RANDOMIZATION; Topic: Procedural Safeguard / Chain of Custody; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-087

- Evidence ID: `EV-MISC-01-087`
- Source ID: `MISC-01`
- Page Number: 63
- Exact extracted text:

```text
 Till first randomization- no one knows which EVM is going to which
Constituency.
```

- Repository notes: Section Title: 4.RANDOMIZATION; Topic: Official Technical / Procedural Claim; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-089

- Evidence ID: `EV-MISC-01-089`
- Source ID: `MISC-01`
- Page Number: 63
- Exact extracted text:

```text
 Till 2nd Randomization- no one knows which EVM will go to which PS.
```

- Repository notes: Section Title: 4.RANDOMIZATION; Topic: Official Technical / Procedural Claim; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-090

- Evidence ID: `EV-MISC-01-090`
- Source ID: `MISC-01`
- Page Number: 63
- Exact extracted text:

```text
 Added to this is the 3 stage Randomization of polling officials to different
polling stations.
```

- Repository notes: Section Title: 4.RANDOMIZATION; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

## Source Inventory

### ECI-01

- Source ID: `ECI-01`
- Repository filename: `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Reference identifier: `ECI-01`
- Reference row: | ECI-01 | Manual on Electronic Voting Machine and VVPAT | `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf` | ECI, inferred from filename | TODO | TODO | Metadata not yet verified. |

### MISC-01

- Source ID: `MISC-01`
- Repository filename: `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Reference identifier: `MISC-01`
- Reference row: | MISC-01 | Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail | `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

## Relevant Source Extracts

- Official evidence excerpts already present in the repository are included above under `Official Evidence`.
- No separate repository source-excerpt file was identified for this claim.
- Original source reference: `ECI-01` -> `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Original source reference: `MISC-01` -> `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`

## Cross References

Related claims:

- None explicitly identified in repository metadata.

Related findings:

- `HWA-001`
- `MEM-001`
- `VVPAT-001`

Related trust assumptions:

- None explicitly identified in repository metadata.

Related appendices:

- None explicitly identified in repository metadata.

Related report sections:

- Volume II: System Architecture and Trust Model (line 329)
- Volume IV: Trust Model and Security Assumptions (line 1044)

## Repository Validation

Missing evidence:

- None.

Missing source IDs:

- None.

Missing report sections:

- None.

Placeholder references:

- `ECI-01`
- `MISC-01`

OCR verification flags:

- None.

TODO markers:

- `ECI-01`
- `EV-ECI-01-117`
- `EV-ECI-01-379`
- `EV-MISC-01-084`
- `EV-MISC-01-085`
- `EV-MISC-01-086`
- `EV-MISC-01-087`
- `EV-MISC-01-089`
- `EV-MISC-01-090`
- `MISC-01`

## Reviewer Workspace

### Official Evidence Summary

The linked official evidence entries document the claim recorded for `CLM-013`.

- Official claim: Official procedures specify randomization and allocation of EVMs and VVPATs.
- Evidence IDs: `EV-ECI-01-031`, `EV-ECI-01-033`, `EV-ECI-01-039`, `EV-ECI-01-058`, `EV-ECI-01-115`, `EV-ECI-01-117`, `EV-ECI-01-118`, `EV-ECI-01-119`, `EV-ECI-01-207`, `EV-ECI-01-214`, `EV-ECI-01-375`, `EV-ECI-01-378`, `EV-ECI-01-379`, `EV-MISC-01-013`, `EV-MISC-01-084`, `EV-MISC-01-085`, `EV-MISC-01-086`, `EV-MISC-01-087`, `EV-MISC-01-089`, `EV-MISC-01-090`
- Source IDs: `ECI-01`, `MISC-01`
- Volumes referenced: Volume II, Volume IV

### Independent Technical Evidence

No independent technical evidence is integrated in this compact reviewer section for this claim. The evaluation is limited to the cited repository evidence and the completed reviewer finding supplied for integration.

### Technical Analysis

No additional technical analysis is added in this integration pass. The claim is treated within the descriptive or procedural scope stated in the claim traceability matrix.

### Assurance Assessment

Supported within the stated claim scope. The assurance distinction remains limited: the repository records official documentation and procedural descriptions, but this integration does not independently verify implementation effectiveness, deployment completeness, operational compliance, or resistance to all tampering scenarios.

### Evidence Gaps

No claim-specific evidence gaps were supplied for this compact evaluation beyond the repository validation flags already present in this package, including placeholder references, OCR verification flags, and TODO markers where listed.

### Auditor Questions

No claim-specific auditor questions were supplied for this compact evaluation.

### Preliminary Finding

**Status: Supported**

**Rationale:** The repository evidence package contains official-document evidence for the claim as worded in the claim traceability matrix. This finding supports the presence and traceability of the official claim within the cited source material. It does not convert documented procedure into demonstrated implementation, official assertion into independent verification, architecture into deployment assurance, OTP firmware into firmware authenticity, or procedural controls into proof that tampering is impossible.

### References

Repository references used by this review package:

- `ECI-01`
- `MISC-01`

Supporting evidence entries:

- `EV-ECI-01-031`
- `EV-ECI-01-033`
- `EV-ECI-01-039`
- `EV-ECI-01-058`
- `EV-ECI-01-115`
- `EV-ECI-01-117`
- `EV-ECI-01-118`
- `EV-ECI-01-119`
- `EV-ECI-01-207`
- `EV-ECI-01-214`
- `EV-ECI-01-375`
- `EV-ECI-01-378`
- `EV-ECI-01-379`
- `EV-MISC-01-013`
- `EV-MISC-01-084`
- `EV-MISC-01-085`
- `EV-MISC-01-086`
- `EV-MISC-01-087`
- `EV-MISC-01-089`
- `EV-MISC-01-090`

Related report volumes: Volume II, Volume IV

Related findings recorded in repository metadata: `HWA-001`, `MEM-001`, `VVPAT-001`

Related trust assumptions recorded in repository metadata: None identified in repository metadata.

### Editorial Notes

Compact reviewer integration form used for this descriptive or procedural claim. No technical reassessment, claim split, or evidence reinterpretation was performed in this integration pass.

---

# CLM-014 Review Package

## Claim Information

Claim ID: CLM-014

Claim Title: Official procedures specify candidate setting, commissioning, and preparation of EVMs and VVPATs.

Official Claim: Official procedures specify candidate setting, commissioning, and preparation of EVMs and VVPATs.

Current CTM Status: Not Yet Evaluated

Volumes Referenced: Volume II, Volume V

## Traceability

Evidence IDs:

- `EV-ECI-01-120`
- `EV-ECI-01-121`
- `EV-ECI-01-123`
- `EV-ECI-01-124`
- `EV-ECI-01-126`
- `EV-ECI-01-127`
- `EV-ECI-01-128`
- `EV-ECI-01-338`
- `EV-ECI-01-339`
- `EV-MISC-01-093`
- `EV-MISC-01-095`
- `EV-MISC-01-097`
- `EV-MISC-01-099`
- `EV-MISC-01-118`
- `EV-MISC-02-068`
- `EV-MISC-02-092`
- `EV-MISC-03-075`

Source IDs:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

Related Findings:

- `HWA-001`
- `VVPAT-001`

Related Trust Assumptions:

- None explicitly identified in repository metadata.

## Official Evidence

### EV-ECI-01-120

- Evidence ID: `EV-ECI-01-120`
- Source ID: `ECI-01`
- Page Number: 35
- Exact extracted text:

```text
COMMISSIONING OF EVMs (CANDIDATE SET) & VVPATs
8.1 Commissioning of EVMs/VVPATs after the last date of withdrawal of candidatures
```

- Repository notes: Section Title: COMMISSIONING OF EVMs (CANDIDATE SET) & VVPATs; Topic: VVPAT; Testing / Preparation; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-121

- Evidence ID: `EV-ECI-01-121`
- Source ID: `ECI-01`
- Page Number: 35
- Exact extracted text:

```text
b. Commissioning of EVMs/VVPATs is done for all the assembly constituencies/segments in
separate halls.
```

- Repository notes: Section Title: COMMISSIONING OF EVMs (CANDIDATE SET) & VVPATs; Topic: VVPAT; Testing / Preparation; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-123

- Evidence ID: `EV-ECI-01-123`
- Source ID: `ECI-01`
- Page Number: 35
- Exact extracted text:

```text
d. In case of Parliamentary Elections, ARO will supervise the preparation of EVMs for
assembly segment.
```

- Repository notes: Section Title: COMMISSIONING OF EVMs (CANDIDATE SET) & VVPATs; Topic: Testing / Preparation; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-124

- Evidence ID: `EV-ECI-01-124`
- Source ID: `ECI-01`
- Page Number: 35
- Exact extracted text:

```text
a. Large Preparation hall to accommodate EVMs/VVPATs, officers nominated by the DEO,
engineers of concerned manufacturers and representatives of candidates.
```

- Repository notes: Section Title: COMMISSIONING OF EVMs (CANDIDATE SET) & VVPATs; Topic: VVPAT; Testing / Preparation; Manufacturing / Firmware; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-126

- Evidence ID: `EV-ECI-01-126`
- Source ID: `ECI-01`
- Page Number: 35
- Exact extracted text:

```text
g. Commissioning of EVMs and VVPATs pertaining to AS of PC falling in RO headquarters
may be done at ARO level under direct supervision of RO level, in the presence of candidates/
their representatives. Further, the commissioning of EVMs and VVPATs of remaining AS
may be done by the respective ARO in the presence of candidates/their representatives.
```

- Repository notes: Section Title: COMMISSIONING OF EVMs (CANDIDATE SET) & VVPATs; Topic: VVPAT; Testing / Preparation; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-127

- Evidence ID: `EV-ECI-01-127`
- Source ID: `ECI-01`
- Page Number: 35
- Exact extracted text:

```text
a. Only the authorized engineers of BEL/ECIL associate for the commissioning of EVMs/
VVPATs.
```

- Repository notes: Section Title: COMMISSIONING OF EVMs (CANDIDATE SET) & VVPATs; Topic: VVPAT; Testing / Preparation; Manufacturing / Firmware; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-128

- Evidence ID: `EV-ECI-01-128`
- Source ID: `ECI-01`
- Page Number: 35
- Exact extracted text:

```text
b. BEL/ECIL to share the list of engineers with DEO for carrying out task during the
commissioning of EVMs/VVPATs in a district along with their identity card numbers etc.
```

- Repository notes: Section Title: COMMISSIONING OF EVMs (CANDIDATE SET) & VVPATs; Topic: VVPAT; Testing / Preparation; Manufacturing / Firmware; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-338

- Evidence ID: `EV-ECI-01-338`
- Source ID: `ECI-01`
- Page Number: 123
- Exact extracted text:

```text
(Register for Preparation of EVMs)
Name of State/UT:
Name of District:
Name of Assembly/Parliamentary Constituency:
Address of Preparation of EVM hall:
Date:
S. No. Name of Name of Identity Signature of Remarks, if
candidate representative of document No. candidates/ any.
candidates with with date His
party representati
affiliation, if any ve
```

- Repository notes: Section Title: (Register for Preparation of EVMs); Topic: Testing / Preparation; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-339

- Evidence ID: `EV-ECI-01-339`
- Source ID: `ECI-01`
- Page Number: 123
- Exact extracted text:

```text
Note: If a candidate or his representative is absent the proof of due service of notice to the
candidate should be pasted in the register.
(Name and signature of engineers of BEL/ECIL with ID No.) (Name, designation, signature
of officers nominated by District Election Officer)
```

- Repository notes: Section Title: (Register for Preparation of EVMs); Topic: Manufacturing / Firmware; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-093

- Evidence ID: `EV-MISC-01-093`
- Source ID: `MISC-01`
- Page Number: 66
- Exact extracted text:

```text
Arrangements in
When Additional tasks
the Premises of Manpower for
Preparation of during
Preparation of preparation
EVM to be done preparation
EVM
```

- Repository notes: Section Title: Process flow in the commissioning/preparation; Topic: Testing / Preparation; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-095

- Evidence ID: `EV-MISC-01-095`
- Source ID: `MISC-01`
- Page Number: 67
- Exact extracted text:

```text
Commissioning of EVMs/VVPATs to be done after the
last date of withdrawal of Candidature
RO draws schedule for
Commissioning of EVMs/
VVPATs
```

- Repository notes: Section Title: Commissioning of EVMs/VVPATs to be done after the; Topic: VVPAT; Testing / Preparation; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-097

- Evidence ID: `EV-MISC-01-097`
- Source ID: `MISC-01`
- Page Number: 67
- Exact extracted text:

```text
In case of Parliamentary Elections,
ARO will supervise the preparation
of EVMs for assembly segment.
```

- Repository notes: Section Title: Commissioning of EVMs/VVPATs to be done after the; Topic: Testing / Preparation; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-099

- Evidence ID: `EV-MISC-01-099`
- Source ID: `MISC-01`
- Page Number: 69
- Exact extracted text:

```text
 Permission for Entry to hall through Door frame metal detector
(DFMD) on production of Identity card of authorized official/pass
issued by DEO.
 Proper frisking at every entry.
 Neither allow anyone to carry any electronic device inside the hall
nor anybody to take out anything outside the Preparation Hall.
 Commissioning of EVMs and VVPATs pertaining to AS of PC falling in
RO headquarters may be done at ARO level under direct
supervision of RO level, in the presence of candidates/ their
representatives. Further, the commissioning of EVMs and VVPATs of
remaining AS may be done by the respective ARO in the presence
of candidates/their representatives.
```

- Repository notes: Section Title: Page 69; Topic: VVPAT; Testing / Preparation; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-118

- Evidence ID: `EV-MISC-01-118`
- Source ID: `MISC-01`
- Page Number: 79
- Exact extracted text:

```text
RO or one of the AROs will supervise the preparation of EVMs/VVPATs
under videography.
```

- Repository notes: Section Title: RO or one of the AROs will supervise the preparation of EVMs/VVPATs; Topic: VVPAT; Testing / Preparation; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-02-068

- Evidence ID: `EV-MISC-02-068`
- Source ID: `MISC-02`
- Page Number: 25
- Exact extracted text:

```text
| a
|
| CHAPTER - 3
COMMISSIONING OF EVM BY RETURNING OFFICER
| PRELIMINARY
1. Before supplying the EVMs to the Presiding Officers for use at polling stations, the
machines have to be prepared by the Returning Officer for such use. The Returning
Officer has to prepare the machine in the presence of the candidates / agents at
| such place or places and during such hours on such dates prior to the date of poll as
he / she may fix, having regard to the number of machines which have to be so
| prepared, the time required for transporting such machines to the polling stations
and other relevant factors. The Returning Officer shall, at least one week before the ~
| date of poll or, as the case may be, fix the dates on which the preparation of EVMs is
| to be taken up by him / her, give notice of the same in writing to each candidate or
```

- Repository notes: Section Title: . (b) Masking the Candidates’ buttons, which are not required to be used.; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-092

- Evidence ID: `EV-MISC-02-092`
- Source ID: `MISC-02`
- Page Number: 33
- Exact extracted text:

```text
=B6'= f
CHAPTER - 4 i
COMMISSIONING OF EVM BY PRESIDING OFFICEK AT
POLLING STATION ON THE DATE OF POLL
PRELIMINARY
1. Before EVM is put in to actual use at the polling station, further preparations are
necessary. These have to be done by the Presiding Officer at the Polling Stations in the
| presence of the candidates / their election agents or their polling agents. The Presiding
| Officer shali start the preparations about an hour before the time fixed for the
commencement of the poll and polling agents should also, therefore, be present at the
polling station at that time. The preparations, which are required to be made, are
| explained in the following paragraphs.
}
| BALLOT UNIT
```

- Repository notes: Section Title: | 2. The Ballot Unit is already duly prepared in all respects and no further preparations of; Topic: Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-075

- Evidence ID: `EV-MISC-03-075`
- Source ID: `MISC-03`
- Page Number: 39
- Exact extracted text:

```text
SS CS
-32=
CHAPTER - 5
COMMISSIONING OF EVM BY RETURNING OFFICER
PRELIMINARY
.
```

- Repository notes: Section Title: 1. Before supplying the EVMs to the Presiding Officers for use at polling stations, the machines; Topic: Testing / Preparation; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

## Source Inventory

### ECI-01

- Source ID: `ECI-01`
- Repository filename: `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Reference identifier: `ECI-01`
- Reference row: | ECI-01 | Manual on Electronic Voting Machine and VVPAT | `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf` | ECI, inferred from filename | TODO | TODO | Metadata not yet verified. |

### MISC-01

- Source ID: `MISC-01`
- Repository filename: `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Reference identifier: `MISC-01`
- Reference row: | MISC-01 | Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail | `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

### MISC-02

- Source ID: `MISC-02`
- Repository filename: `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf`
- Reference identifier: `MISC-02`
- Reference row: | MISC-02 | Electronic Voting Machine Mk IV Instruction Manual | `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

### MISC-03

- Source ID: `MISC-03`
- Repository filename: `sources/official/EVM Multipost.pdf`
- Reference identifier: `MISC-03`
- Reference row: | MISC-03 | EVM Multipost | `sources/official/EVM Multipost.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

## Relevant Source Extracts

- Official evidence excerpts already present in the repository are included above under `Official Evidence`.
- No separate repository source-excerpt file was identified for this claim.
- Original source reference: `ECI-01` -> `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Original source reference: `MISC-01` -> `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Original source reference: `MISC-02` -> `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf`
- Original source reference: `MISC-03` -> `sources/official/EVM Multipost.pdf`

## Cross References

Related claims:

- None explicitly identified in repository metadata.

Related findings:

- `HWA-001`
- `VVPAT-001`

Related trust assumptions:

- None explicitly identified in repository metadata.

Related appendices:

- None explicitly identified in repository metadata.

Related report sections:

- Volume II: System Architecture and Trust Model (line 329)
- Volume V: Digital Vote Recording Architecture (line 1378)

## Repository Validation

Missing evidence:

- None.

Missing source IDs:

- None.

Missing report sections:

- None.

Placeholder references:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

OCR verification flags:

- `EV-MISC-02-068`
- `EV-MISC-02-092`
- `EV-MISC-03-075`

TODO markers:

- `ECI-01`
- `EV-ECI-01-123`
- `EV-ECI-01-338`
- `EV-MISC-01-093`
- `EV-MISC-01-097`
- `EV-MISC-03-075`
- `MISC-01`
- `MISC-02`
- `MISC-03`

## Reviewer Workspace

### Official Evidence Summary

The linked official evidence entries document the claim recorded for `CLM-014`.

- Official claim: Official procedures specify candidate setting, commissioning, and preparation of EVMs and VVPATs.
- Evidence IDs: `EV-ECI-01-120`, `EV-ECI-01-121`, `EV-ECI-01-123`, `EV-ECI-01-124`, `EV-ECI-01-126`, `EV-ECI-01-127`, `EV-ECI-01-128`, `EV-ECI-01-338`, `EV-ECI-01-339`, `EV-MISC-01-093`, `EV-MISC-01-095`, `EV-MISC-01-097`, `EV-MISC-01-099`, `EV-MISC-01-118`, `EV-MISC-02-068`, `EV-MISC-02-092`, `EV-MISC-03-075`
- Source IDs: `ECI-01`, `MISC-01`, `MISC-02`, `MISC-03`
- Volumes referenced: Volume II, Volume V

### Independent Technical Evidence

No independent technical evidence is integrated in this compact reviewer section for this claim. The evaluation is limited to the cited repository evidence and the completed reviewer finding supplied for integration.

### Technical Analysis

No additional technical analysis is added in this integration pass. The claim is treated within the descriptive or procedural scope stated in the claim traceability matrix.

### Assurance Assessment

Supported within the stated claim scope. The assurance distinction remains limited: the repository records official documentation and procedural descriptions, but this integration does not independently verify implementation effectiveness, deployment completeness, operational compliance, or resistance to all tampering scenarios.

### Evidence Gaps

No claim-specific evidence gaps were supplied for this compact evaluation beyond the repository validation flags already present in this package, including placeholder references, OCR verification flags, and TODO markers where listed.

### Auditor Questions

No claim-specific auditor questions were supplied for this compact evaluation.

### Preliminary Finding

**Status: Supported**

**Rationale:** The repository evidence package contains official-document evidence for the claim as worded in the claim traceability matrix. This finding supports the presence and traceability of the official claim within the cited source material. It does not convert documented procedure into demonstrated implementation, official assertion into independent verification, architecture into deployment assurance, OTP firmware into firmware authenticity, or procedural controls into proof that tampering is impossible.

### References

Repository references used by this review package:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

Supporting evidence entries:

- `EV-ECI-01-120`
- `EV-ECI-01-121`
- `EV-ECI-01-123`
- `EV-ECI-01-124`
- `EV-ECI-01-126`
- `EV-ECI-01-127`
- `EV-ECI-01-128`
- `EV-ECI-01-338`
- `EV-ECI-01-339`
- `EV-MISC-01-093`
- `EV-MISC-01-095`
- `EV-MISC-01-097`
- `EV-MISC-01-099`
- `EV-MISC-01-118`
- `EV-MISC-02-068`
- `EV-MISC-02-092`
- `EV-MISC-03-075`

Related report volumes: Volume II, Volume V

Related findings recorded in repository metadata: `HWA-001`, `VVPAT-001`

Related trust assumptions recorded in repository metadata: None identified in repository metadata.

### Editorial Notes

Compact reviewer integration form used for this descriptive or procedural claim. No technical reassessment, claim split, or evidence reinterpretation was performed in this integration pass.

---

# CLM-015 Review Package

## Claim Information

Claim ID: CLM-015

Claim Title: Official procedures specify symbol loading and custody controls for Symbol Loading Units.

Official Claim: Official procedures specify symbol loading and custody controls for Symbol Loading Units.

Current CTM Status: Not Yet Evaluated

Volumes Referenced: Volume II, Volume IV, Volume V

## Traceability

Evidence IDs:

- `EV-ECI-01-047`
- `EV-ECI-01-048`
- `EV-ECI-01-049`
- `EV-ECI-01-139`
- `EV-ECI-01-142`
- `EV-MISC-01-091`
- `EV-MISC-01-106`
- `EV-MISC-01-117`

Source IDs:

- `ECI-01`
- `MISC-01`

Related Findings:

- `COM-001`
- `HWA-001`
- `VVPAT-001`

Related Trust Assumptions:

- None explicitly identified in repository metadata.

## Official Evidence

### EV-ECI-01-047

- Evidence ID: `EV-ECI-01-047`
- Source ID: `ECI-01`
- Page Number: 21
- Exact extracted text:

```text
v. Maintain a Register to record votes and signatures of all the participants on daily basis in the
demonstration process.
vi. Engineer(s) will only use dummy symbols for ballot paper(s) and VVPAT as mentioned below:
a) For name of candidates- AAA, BBB, CCC, ………and so on;
b) For symbol of candidates- Alpha (α), Beta (β), Gama (γ)…and so on.
Sample:
```

- Repository notes: Section Title: • Engineers will carry out Symbol Loading Unit (SLU) or symbol loading and preparation of; Topic: VVPAT; Vote Recording / Counting; Manufacturing / Firmware; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-048

- Evidence ID: `EV-ECI-01-048`
- Source ID: `ECI-01`
- Page Number: 21
- Exact extracted text:

```text
• Engineers will carry out Symbol Loading Unit (SLU) or symbol loading and preparation of
sample ballot papers.
• At the end of demonstration, clear out the electronic result of the CU & remove the VVPAT
slips from the VVPAT drop box. Further, it has to be ensured that on the next day the same
process is repeated.
• Destruction of VVPAT Printed Slips using paper shredder on daily basis.
A list of avoidable mistakes during training & awareness to be provided to official deputed
for the said purpose:
AVOIDABLE MISTAKES
• Re-loading of Dummy Symbols for 16 candidates (including NOTA) in the 1% VVPATs
used for testing with 4-BUs having 64 dummy symbols (including NOTA). It should be
ensured that VVPAT slips print as per the dummy ballot papers used.
• Irregularity on use of Dummy Symbols. It should be ensured that VVPAT slips are printed
as per dummy ballot papers used.
```

- Repository notes: Section Title: • Engineers will carry out Symbol Loading Unit (SLU) or symbol loading and preparation of; Topic: VVPAT; Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-049

- Evidence ID: `EV-ECI-01-049`
- Source ID: `ECI-01`
- Page Number: 21
- Exact extracted text:

```text
• In case of M3 EVMs, M3 VVPATs should be connected at the time of commissioning of
the EVMs otherwise EVM will not accept a VVPAT at a later stage. Hence, for awareness
purpose candidate setting in M3 EVMs should be done using Ballot Unit and VVPAT.
• Lock paper roll when transporting the VVPAT from one place to another. Otherwise, VVPAT
may go into error mode.
• Do not switch on the VVPAT in broad daylight or directly under a bulb or halogen lamp at
the time of awareness demos as the VVPAT may go into error mode. Hence, ensure that
awareness on EVM and VVPAT shall be done in shaded/closed area.
```

- Repository notes: Section Title: • Engineers will carry out Symbol Loading Unit (SLU) or symbol loading and preparation of; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-139

- Evidence ID: `EV-ECI-01-139`
- Source ID: `ECI-01`
- Page Number: 38
- Exact extracted text:

```text
c) Load allotted Serial numbers, names of candidates and symbols in VVPAT with the help of
engineers using Symbol Loading Unit (SLU). RO/ARO to check the test printout with the
ballot paper in BU & sign & certify the same.
Sealing of paper roll compartment of VVPAT:
SEALING OF PAPER ROLL COMPARTMENT AT THE TIME OF PREPARATION
OF VVPAT
```

- Repository notes: Section Title: c) Load allotted Serial numbers, names of candidates and symbols in VVPAT with the help of; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-142

- Evidence ID: `EV-ECI-01-142`
- Source ID: `ECI-01`
- Page Number: 39
- Exact extracted text:

```text
8.4.4. Safe custody of Symbol Loading Unit:
After completion of commissioning of EVMs and VVPATs, BEL/ECIL Supervisors will hand
over all the SLUs to the concerned DEO. DEO will keep the SLUs received from the BEL/ECIL
Supervisors in their safe custody and return the same to them or engineers authorized by the
BEL/ECIL on the next day after poll i.e. P+1 Day. DEO will ensure that no engineer of BEL/
ECIL or any other person carry the SLU:-
a. On poll day in the field and that all the SLUs are released to BEL/ECIL on P+1 day to enable
them to move to the next AC/AS for next phase.
b. BEL & ECIL will provide the details of SLUs allocated to the team for each AC/AS in
writing to the DEO concerned.
8.4.5. Conduct of higher rate Mock Poll:
a. Checking of VVPATs In 100% VVPATs, one vote to each candidate shall be given to check
that the VVPATs is printing the paper accurately.
b. Mock poll of 1000 votes on 5% randomly selected EVMs as well as VVPATs.
```

- Repository notes: Section Title: c. Tally the electronic result with paper count. Allow Candidates/their representatives to pick; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Manufacturing / Firmware; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-091

- Evidence ID: `EV-MISC-01-091`
- Source ID: `MISC-01`
- Page Number: 64
- Exact extracted text:

```text
5. Commissioning/Preparation
 In presence of candidates/their representatives
 Under Videography
 TV displays for each SLU
 Work to be Done :
• VVPAT: Symbol Loading/Power Pack/Paper Roll/Sealing of Paper Roll
Compartment
• Ballot Unit: Ballot Paper/ Thumb-wheel setting/ Masking/
Sealing with Pink Paper Seal and Address Tags
• Control Unit: Candidate Setting/sealing of Candidate Set and
Power Pack Sections with Address Tags
```

- Repository notes: Section Title: 5. Commissioning/Preparation; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-106

- Evidence ID: `EV-MISC-01-106`
- Source ID: `MISC-01`
- Page Number: 73
- Exact extracted text:

```text
Installation of paper roll Inserting of power pack
Connect a new battery (power pack) to the VVPAT unit and shut the door of
the battery compartment. Do not seal the battery compartment as the
power pack can be replaced in case of low battery. Install a fresh paper roll in
the printer unit as per the procedure mentioned in the user manual
(Annexure-21). Load allotted Serial numbers, names of candidates and
symbols in VVPAT with the help of engineers using Symbol Loading Unit
(SLU). RO/ARO to check the test printout with the ballot paper in BU & sign
and certify the same.
```

- Repository notes: Section Title: PREPARATION OF VVPAT; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Communication; Related Findings: HWA-001, COM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-117

- Evidence ID: `EV-MISC-01-117`
- Source ID: `MISC-01`
- Page Number: 79
- Exact extracted text:

```text
Safe custody of Symbol Loading Unit(SLU):
• BEL & ECIL will provide the list of SLUs allocated to the team for each
AC/AS in writing to the DEO concerned.
• SLUs brought by BEL/ECIL engineers shall be in custody of RO from arrival
in constituency to completion of commissioning.
• After completion of commissioning of EVMs and VVPATs, BEL/ECIL
Supervisors will hand over all the SLUs to the concerned DEO.
• DEO will keep the SLUs received from the BEL/ECIL Supervisors in their
safe custody and return the same to them or engineers authorized by the
BEL/ECIL on the next day after poll i.e. P+1 Day to enable them to move to
the next AC/AS for next phase.
• DEO will ensure that no engineer of BEL/ ECIL or any other person carry the
SLU on poll day in the field.
Supervision of the preparation:
```

- Repository notes: Section Title: RO or one of the AROs will supervise the preparation of EVMs/VVPATs; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Manufacturing / Firmware; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

## Source Inventory

### ECI-01

- Source ID: `ECI-01`
- Repository filename: `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Reference identifier: `ECI-01`
- Reference row: | ECI-01 | Manual on Electronic Voting Machine and VVPAT | `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf` | ECI, inferred from filename | TODO | TODO | Metadata not yet verified. |

### MISC-01

- Source ID: `MISC-01`
- Repository filename: `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Reference identifier: `MISC-01`
- Reference row: | MISC-01 | Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail | `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

## Relevant Source Extracts

- Official evidence excerpts already present in the repository are included above under `Official Evidence`.
- No separate repository source-excerpt file was identified for this claim.
- Original source reference: `ECI-01` -> `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Original source reference: `MISC-01` -> `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`

## Cross References

Related claims:

- None explicitly identified in repository metadata.

Related findings:

- `COM-001`
- `HWA-001`
- `VVPAT-001`

Related trust assumptions:

- None explicitly identified in repository metadata.

Related appendices:

- None explicitly identified in repository metadata.

Related report sections:

- Volume II: System Architecture and Trust Model (line 329)
- Volume IV: Trust Model and Security Assumptions (line 1044)
- Volume V: Digital Vote Recording Architecture (line 1378)

## Repository Validation

Missing evidence:

- None.

Missing source IDs:

- None.

Missing report sections:

- None.

Placeholder references:

- `ECI-01`
- `MISC-01`

OCR verification flags:

- None.

TODO markers:

- `ECI-01`
- `MISC-01`

## Reviewer Workspace

### Official Evidence Summary

The linked official evidence entries document the claim recorded for `CLM-015`.

- Official claim: Official procedures specify symbol loading and custody controls for Symbol Loading Units.
- Evidence IDs: `EV-ECI-01-047`, `EV-ECI-01-048`, `EV-ECI-01-049`, `EV-ECI-01-139`, `EV-ECI-01-142`, `EV-MISC-01-091`, `EV-MISC-01-106`, `EV-MISC-01-117`
- Source IDs: `ECI-01`, `MISC-01`
- Volumes referenced: Volume II, Volume IV, Volume V

### Independent Technical Evidence

No independent technical evidence is integrated in this compact reviewer section for this claim. The evaluation is limited to the cited repository evidence and the completed reviewer finding supplied for integration.

### Technical Analysis

No additional technical analysis is added in this integration pass. The claim is treated within the descriptive or procedural scope stated in the claim traceability matrix.

### Assurance Assessment

Supported within the stated claim scope. The assurance distinction remains limited: the repository records official documentation and procedural descriptions, but this integration does not independently verify implementation effectiveness, deployment completeness, operational compliance, or resistance to all tampering scenarios.

### Evidence Gaps

No claim-specific evidence gaps were supplied for this compact evaluation beyond the repository validation flags already present in this package, including placeholder references, OCR verification flags, and TODO markers where listed.

### Auditor Questions

No claim-specific auditor questions were supplied for this compact evaluation.

### Preliminary Finding

**Status: Supported**

**Rationale:** The repository evidence package contains official-document evidence for the claim as worded in the claim traceability matrix. This finding supports the presence and traceability of the official claim within the cited source material. It does not convert documented procedure into demonstrated implementation, official assertion into independent verification, architecture into deployment assurance, OTP firmware into firmware authenticity, or procedural controls into proof that tampering is impossible.

### References

Repository references used by this review package:

- `ECI-01`
- `MISC-01`

Supporting evidence entries:

- `EV-ECI-01-047`
- `EV-ECI-01-048`
- `EV-ECI-01-049`
- `EV-ECI-01-139`
- `EV-ECI-01-142`
- `EV-MISC-01-091`
- `EV-MISC-01-106`
- `EV-MISC-01-117`

Related report volumes: Volume II, Volume IV, Volume V

Related findings recorded in repository metadata: `COM-001`, `HWA-001`, `VVPAT-001`

Related trust assumptions recorded in repository metadata: None identified in repository metadata.

### Editorial Notes

Compact reviewer integration form used for this descriptive or procedural claim. No technical reassessment, claim split, or evidence reinterpretation was performed in this integration pass.

---

# CLM-016 Review Package

## Claim Information

Claim ID: CLM-016

Claim Title: Official procedures specify polling-station setup, voting compartments, and positioning of EVM/VVPAT components.

Official Claim: Official procedures specify polling-station setup, voting compartments, and positioning of EVM/VVPAT components.

Current CTM Status: Not Yet Evaluated

Volumes Referenced: Volume II, Volume V

## Traceability

Evidence IDs:

- `EV-ECI-01-157`
- `EV-ECI-01-160`
- `EV-ECI-01-162`
- `EV-ECI-01-245`
- `EV-ECI-01-276`
- `EV-ECI-01-277`
- `EV-ECI-01-346`
- `EV-ECI-01-347`
- `EV-MISC-01-016`
- `EV-MISC-01-034`
- `EV-MISC-02-055`
- `EV-MISC-03-066`
- `EV-MISC-03-084`
- `EV-MISC-03-118`

Source IDs:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

Related Findings:

- `HWA-001`
- `VVPAT-001`

Related Trust Assumptions:

- None explicitly identified in repository metadata.

## Official Evidence

### EV-ECI-01-157

- Evidence ID: `EV-ECI-01-157`
- Source ID: `ECI-01`
- Page Number: 44
- Exact extracted text:

```text
CHAPTER – 10
VOTING COMPARTMENT USED IN POLLING STATIONS
To maintain secrecy of vote at the time of poll and uniformity on use of voting compartments,
follow the following instructions for use of Voting Compartment at Polling Stations: –
a. Voting Compartment will be only of corrugated plastic sheet (flex-board) of steel
grey color, which is opaque and reusable. The thickness of corrugated flex board for making
Voting Compartment will be minimum 3 mm.
b. In three folds, each fold having dimension of 24”X24”X30” (Length X Width X Height).
Increased height of 30” is mandatory.
c. Self adhesive stickers on all the three sides of the voting compartments as per
Annexure-20.
d. The height of the table on which the voting compartment should be 30” as per Annexure-20.
e. If more than one BU is used for poll, increase the width of the voting compartment 12” for
each additional BU. Where additional BU is used, arrange it in the manner as per Annexure-20.
```

- Repository notes: Section Title: While placing the EVM in the voting compartment, ensure that the secrecy of voting is not; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-160

- Evidence ID: `EV-ECI-01-160`
- Source ID: `ECI-01`
- Page Number: 44
- Exact extracted text:

```text
NOTE: The size of the voting compartment as specified above includes the use of
VVPAT.
```

- Repository notes: Section Title: While placing the EVM in the voting compartment, ensure that the secrecy of voting is not; Topic: VVPAT; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-162

- Evidence ID: `EV-ECI-01-162`
- Source ID: `ECI-01`
- Page Number: 45
- Exact extracted text:

```text
A. CU – Polling Officer (PO3)
B. BU + VVPAT – Voting Compartment
```

- Repository notes: Section Title: Chapter - 11; Topic: VVPAT; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-245

- Evidence ID: `EV-ECI-01-245`
- Source ID: `ECI-01`
- Page Number: 76
- Exact extracted text:

```text
VVPAT runs on a power pack (Battery) of 22.5 volts. Control Unit is kept with the Presiding
Officer/Polling Officer and Balloting Unit and VVPAT are kept in the voting compartment.
For details, kindly read Status Paper on Electronic Voting Machine and Presentation on EVMs &
VVPATs available in the ECI’s website.
```

- Repository notes: Section Title: CU VVPAT BU; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-276

- Evidence ID: `EV-ECI-01-276`
- Source ID: `ECI-01`
- Page Number: 87
- Exact extracted text:

```text
more than one elector at any polling station on the same day: Provided further that before
any person is permitted to act as the companion of an elector on any day under this rule
that person shall be required to declare that he will keep secret the vote recorded by him on
behalf of the elector and that he has not already acted as the companion of any other elector
at any other polling station on that day
(2) The presiding officer shall keep a record in Form 14A of all cases under this rule.
49Q. Presiding Officer’s entry in the voting compartment during poll.—
```

- Repository notes: Section Title: more than one elector at any polling station on the same day: Provided further that before; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-277

- Evidence ID: `EV-ECI-01-277`
- Source ID: `ECI-01`
- Page Number: 87
- Exact extracted text:

```text
(1) The presiding officer may whenever he considers it necessary so to do, enter the
voting compartment during poll and take such steps as may be necessary to ensure
that the balloting unit is not tampered or interfered with in any way.
(2) If the presiding officer has reason to suspect that an elector who has entered the
voting compartment is tampering or otherwise interfering with the balloting unit
or has remained inside the voting compartment for unduly long period, he shall
enter the voting compartment and take such steps as may be necessary to ensure
the smooth and orderly progress of the poll.
(3) Whenever the presiding officer enters the voting compartment under this rule, he
shall permit the polling agents present to accompany him if they so desire.
```

- Repository notes: Section Title: more than one elector at any polling station on the same day: Provided further that before; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-346

- Evidence ID: `EV-ECI-01-346`
- Source ID: `ECI-01`
- Page Number: 128
- Exact extracted text:

```text
Voting Compartment – Dimensions & Cascading of Balloting Units
ON ONE SIDE - FACING THE WEB CAMERA
```

- Repository notes: Section Title: Voting Compartment – Dimensions & Cascading of Balloting Units; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-347

- Evidence ID: `EV-ECI-01-347`
- Source ID: `ECI-01`
- Page Number: 128
- Exact extracted text:

```text
Hkkjr fuokZpu vk;ksx
ernku dEikVZesaV
ELECTION COMMISSION OF INDIA
VOTING COMPARTMENT
```

- Repository notes: Section Title: Voting Compartment – Dimensions & Cascading of Balloting Units; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-016

- Evidence ID: `EV-MISC-01-016`
- Source ID: `MISC-01`
- Page Number: 11
- Exact extracted text:

```text
EVM (Ballot Unit + Control Unit + VVPAT)
• EVM consists of Ballot Unit, Control Unit
and VVPAT
• Polling Officer presses the Ballot Button
of Control Unit which enable the voter
to cast his vote using Ballot Unit
• When a voter presses a button against
the candidate of his choice in Ballot
Unit, red light glow against candidate of
his choice in Ballot Unit.
• A paper slip showing the serial no,
Ballot VVPAT Control name and the symbol of the
Unit Unit candidate of his choice is generated
and visible for about 7 seconds
```

- Repository notes: Section Title: EVM (Ballot Unit + Control Unit + VVPAT); Topic: VVPAT; Hardware Description; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-034

- Evidence ID: `EV-MISC-01-034`
- Source ID: `MISC-01`
- Page Number: 27
- Exact extracted text:

```text
POLLING STATION LAYOUT
PO 3 with CU
Polling
Agents Voting
Compartment
PO 2
```

- Repository notes: Section Title: POLLING STATION LAYOUT; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-02-055

- Evidence ID: `EV-MISC-02-055`
- Source ID: `MISC-02`
- Page Number: 22
- Exact extracted text:

```text
button against the candidate of his / her choice to record his / her vote for that
candidate. When the voter presses the candidate button to record his / her
vote, the green ‘Ready’ lamp in the Ballot Unit goes OFF, and the corresponding
arrow lamp situated in line with the name and symbol of the candidate glows
```

- Repository notes: Section Title: i. Against each candidate’s name and symbol, there is a blue button, the access; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-066

- Evidence ID: `EV-MISC-03-066`
- Source ID: `MISC-03`
- Page Number: 36
- Exact extracted text:

```text
ee 00S
-29-
CHAPTER - 2
FUNCTION OF BUTTONS/SWITCHES
BALLOT UNIT
Candidates’ Button (Fig. 53)
j 1. Against each candidate’s name and symbol, there is a grey button, the access to which
is through an oval hole in the Ballot Unit. A voter has to press the button against the
candidate of his / her choice to record his / her vote for that candidate. Ne / she has to
press it for all posts of his / her choice. When the voter presses the Candidate button to
record his / her vote, the green ‘Ready’ lamp in the Ballot Unit goes OFF and the
corresponding arrow lamp situated in line with the name and symbol of the candidate
qlows RED. This is a visual indication to the voter that his/ her vote has been recorded
for the candidate of his / her choice. After all posts are selected, a*beep’ sound emanates
```

- Repository notes: Section Title: from the Control Unit informing all present in the polling station that the vole has been; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-084

- Evidence ID: `EV-MISC-03-084`
- Source ID: `MISC-03`
- Page Number: 41
- Exact extracted text:

```text
| 7. Aminimum of one candidate button has to be left between posts and masked.
| (a) The first button of the first BU has to be the first candidate of the first post.
(b) The button next to the last candidate button of the first post has to be masked
(Minimum of one candidate button has to be left blank between posts and masked).
| (c) Ifmore than one BU is used then except for the Register button of the last BU, the
| Register buttons of the other Ballot Units must to be masked.
(d) Ifeach post is configured in different Ballot Unit, the candidate buttons that are not —
to be used in Ballot Units must to be masked.
|
|
|
'
```

- Repository notes: Section Title: 6. After the ballot paper is firmly fixed and the ballot paper screen is pressed fit on the upper; Topic: Hardware Description; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-118

- Evidence ID: `EV-MISC-03-118`
- Source ID: `MISC-03`
- Page Number: 55
- Exact extracted text:

```text
Candidate button to record his / her vote, the green ‘Ready’ lamp in the Ballot Unit
goes OFF and the corresponding arrow lamp situated in line with the name and
symbol of the candidate glows RED. This is a visual indication to the voter that his/
her vote has been recorded for the candidate of his / her choice. After all posts are
selected, a‘beep’ sound emanates from the Control Unit informing all present in
the polling station that the vote has been recorded. The candidate lamp is ON and
a ‘beep’ sound is heard for 5 seconds. After the completion of the voting process,
‘Busy’ lamp on the CU goes OFF.
(d) Ifthe voter does not vote for all the posts then he/she has to press the ‘REGISTER’
button.
```

- Repository notes: Section Title: agents present at the polling station that no votes are already recorded in the machine.; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

## Source Inventory

### ECI-01

- Source ID: `ECI-01`
- Repository filename: `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Reference identifier: `ECI-01`
- Reference row: | ECI-01 | Manual on Electronic Voting Machine and VVPAT | `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf` | ECI, inferred from filename | TODO | TODO | Metadata not yet verified. |

### MISC-01

- Source ID: `MISC-01`
- Repository filename: `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Reference identifier: `MISC-01`
- Reference row: | MISC-01 | Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail | `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

### MISC-02

- Source ID: `MISC-02`
- Repository filename: `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf`
- Reference identifier: `MISC-02`
- Reference row: | MISC-02 | Electronic Voting Machine Mk IV Instruction Manual | `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

### MISC-03

- Source ID: `MISC-03`
- Repository filename: `sources/official/EVM Multipost.pdf`
- Reference identifier: `MISC-03`
- Reference row: | MISC-03 | EVM Multipost | `sources/official/EVM Multipost.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

## Relevant Source Extracts

- Official evidence excerpts already present in the repository are included above under `Official Evidence`.
- No separate repository source-excerpt file was identified for this claim.
- Original source reference: `ECI-01` -> `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Original source reference: `MISC-01` -> `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Original source reference: `MISC-02` -> `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf`
- Original source reference: `MISC-03` -> `sources/official/EVM Multipost.pdf`

## Cross References

Related claims:

- None explicitly identified in repository metadata.

Related findings:

- `HWA-001`
- `VVPAT-001`

Related trust assumptions:

- None explicitly identified in repository metadata.

Related appendices:

- None explicitly identified in repository metadata.

Related report sections:

- Volume II: System Architecture and Trust Model (line 329)
- Volume V: Digital Vote Recording Architecture (line 1378)

## Repository Validation

Missing evidence:

- None.

Missing source IDs:

- None.

Missing report sections:

- None.

Placeholder references:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

OCR verification flags:

- `EV-MISC-02-055`
- `EV-MISC-03-066`
- `EV-MISC-03-084`
- `EV-MISC-03-118`

TODO markers:

- `ECI-01`
- `EV-ECI-01-157`
- `EV-ECI-01-276`
- `EV-ECI-01-347`
- `EV-MISC-01-034`
- `MISC-01`
- `MISC-02`
- `MISC-03`

## Reviewer Workspace

### Official Evidence Summary

The linked official evidence entries document the claim recorded for `CLM-016`.

- Official claim: Official procedures specify polling-station setup, voting compartments, and positioning of EVM/VVPAT components.
- Evidence IDs: `EV-ECI-01-157`, `EV-ECI-01-160`, `EV-ECI-01-162`, `EV-ECI-01-245`, `EV-ECI-01-276`, `EV-ECI-01-277`, `EV-ECI-01-346`, `EV-ECI-01-347`, `EV-MISC-01-016`, `EV-MISC-01-034`, `EV-MISC-02-055`, `EV-MISC-03-066`, `EV-MISC-03-084`, `EV-MISC-03-118`
- Source IDs: `ECI-01`, `MISC-01`, `MISC-02`, `MISC-03`
- Volumes referenced: Volume II, Volume V

### Independent Technical Evidence

No independent technical evidence is integrated in this compact reviewer section for this claim. The evaluation is limited to the cited repository evidence and the completed reviewer finding supplied for integration.

### Technical Analysis

No additional technical analysis is added in this integration pass. The claim is treated within the descriptive or procedural scope stated in the claim traceability matrix.

### Assurance Assessment

Supported within the stated claim scope. The assurance distinction remains limited: the repository records official documentation and procedural descriptions, but this integration does not independently verify implementation effectiveness, deployment completeness, operational compliance, or resistance to all tampering scenarios.

### Evidence Gaps

No claim-specific evidence gaps were supplied for this compact evaluation beyond the repository validation flags already present in this package, including placeholder references, OCR verification flags, and TODO markers where listed.

### Auditor Questions

No claim-specific auditor questions were supplied for this compact evaluation.

### Preliminary Finding

**Status: Supported**

**Rationale:** The repository evidence package contains official-document evidence for the claim as worded in the claim traceability matrix. This finding supports the presence and traceability of the official claim within the cited source material. It does not convert documented procedure into demonstrated implementation, official assertion into independent verification, architecture into deployment assurance, OTP firmware into firmware authenticity, or procedural controls into proof that tampering is impossible.

### References

Repository references used by this review package:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

Supporting evidence entries:

- `EV-ECI-01-157`
- `EV-ECI-01-160`
- `EV-ECI-01-162`
- `EV-ECI-01-245`
- `EV-ECI-01-276`
- `EV-ECI-01-277`
- `EV-ECI-01-346`
- `EV-ECI-01-347`
- `EV-MISC-01-016`
- `EV-MISC-01-034`
- `EV-MISC-02-055`
- `EV-MISC-03-066`
- `EV-MISC-03-084`
- `EV-MISC-03-118`

Related report volumes: Volume II, Volume V

Related findings recorded in repository metadata: `HWA-001`, `VVPAT-001`

Related trust assumptions recorded in repository metadata: None identified in repository metadata.

### Editorial Notes

Compact reviewer integration form used for this descriptive or procedural claim. No technical reassessment, claim split, or evidence reinterpretation was performed in this integration pass.

---

# CLM-017 Review Package

## Claim Information

Claim ID: CLM-017

Claim Title: Official procedures specify poll-day mock poll, actual poll, clearing, close, and post-poll operating steps.

Official Claim: Official procedures specify poll-day mock poll, actual poll, clearing, close, and post-poll operating steps.

Current CTM Status: Not Yet Evaluated

Volumes Referenced: Volume II, Volume V

## Traceability

Evidence IDs:

- `EV-ECI-01-022`
- `EV-ECI-01-051`
- `EV-ECI-01-122`
- `EV-ECI-01-129`
- `EV-ECI-01-156`
- `EV-ECI-01-161`
- `EV-ECI-01-163`
- `EV-ECI-01-165`
- `EV-ECI-01-166`
- `EV-ECI-01-167`
- `EV-ECI-01-205`
- `EV-ECI-01-209`
- `EV-ECI-01-210`
- `EV-ECI-01-253`
- `EV-ECI-01-254`
- `EV-ECI-01-319`
- `EV-ECI-01-320`
- `EV-ECI-01-321`
- `EV-ECI-01-322`
- `EV-ECI-01-345`
- `EV-ECI-01-348`
- `EV-ECI-01-351`
- `EV-ECI-01-357`
- `EV-ECI-01-360`
- `EV-ECI-01-368`
- `EV-ECI-01-369`
- `EV-ECI-01-370`
- `EV-ECI-01-373`
- `EV-ECI-01-388`
- `EV-ECI-01-389`
- `EV-ECI-01-391`
- `EV-ECI-01-395`
- `EV-ECI-01-396`
- `EV-MISC-01-003`
- `EV-MISC-01-092`
- `EV-MISC-01-094`
- `EV-MISC-01-096`
- `EV-MISC-01-100`
- `EV-MISC-01-109`
- `EV-MISC-01-111`
- `EV-MISC-01-125`
- `EV-MISC-01-137`
- `EV-MISC-01-140`
- `EV-MISC-02-005`
- `EV-MISC-02-010`
- `EV-MISC-02-064`
- `EV-MISC-02-114`
- `EV-MISC-03-006`
- `EV-MISC-03-068`
- `EV-MISC-03-117`

Source IDs:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

Related Findings:

- `HWA-001`
- `MEM-001`
- `VVPAT-001`

Related Trust Assumptions:

- None explicitly identified in repository metadata.

## Official Evidence

### EV-ECI-01-022

- Evidence ID: `EV-ECI-01-022`
- Source ID: `ECI-01`
- Page Number: 12
- Exact extracted text:

```text
 Check response of all switches and carry out tests prescribed by the manufacturers as per
the SOP to confirm all the components of the EVM are original by engineers
 Ensure opening of Plastic Cabinet of BU & CU by the authorized engineers in the
presence of representatives of political parties at the time of FLC and show PCB and
other components to them and certify the same in Annexure-5.
 1 vote for each of the 16 candidate buttons and observation of result and clearing of
mock poll data for each EVM (BU+CU)
 In case of VVPAT, mock poll of 6 votes against each candidate button and tally with the
electronic count and VVPAT paper slips for each VVPAT.
 Paste Green FLC OK stickers on the FLC-OK machines and Red FLC Reject stickers
on the FLC-Reject machines and ensure signatures of engineers of BEL/ECIL and FLC
Supervisor.
d) Conduct of Mock Poll:
• In addition to above, Mock poll in 5% of randomly selected EVMs (i.e. 1200 votes in
```

- Repository notes: Section Title: e. No entrance of engineers, technicians or other technical staff except authorised engineers/; Topic: VVPAT; Hardware Description; Testing / Preparation; Vote Recording / Counting; Manufacturing / Firmware; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-051

- Evidence ID: `EV-ECI-01-051`
- Source ID: `ECI-01`
- Page Number: 22
- Exact extracted text:

```text
with representatives of political parties with acknowledgment.
 Add the Training and Awareness EVMs/VVPATs to poll day reserve, if required, only after
following process of FLC, randomization and Candidate Setting in the presence of political
parties/contesting candidates/their agents.
TRAINING OF MASTER TRAINERS, POLLING PERSONNEL, COUNTING
PERSONNEL AND STORAGE PERSONNEL:
• Presiding Officers, Polling Officers, Returning Officer, Assistant Returning Officers, Sector
Officers and Counting Personnel must be given hands-on-training related to their role/duties
on use of EVMs with VVPATs.
• Every official to get an opportunity to operate the EVM with VVPAT system and understand
the process of recording the vote using VVPAT.
• Separate training to be given on counting of printed paper slips from the VVPAT system and
tallying the count of VVPAT paper slips with the count of the Control Unit.
• A copy of VVPAT brochure (Annexure-13) should be given to all officers during training
```

- Repository notes: Section Title: • Do not repeatedly switch ON and OFF the VVPAT as it will deplete the battery as well as; Topic: VVPAT; Hardware Description; Testing / Preparation; Vote Recording / Counting; Memory / Storage; Related Findings: HWA-001, MEM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-122

- Evidence ID: `EV-ECI-01-122`
- Source ID: `ECI-01`
- Page Number: 35
- Exact extracted text:

```text
c. Written intimation to all the candidates about the schedule for their presence to oversee the
commissioning and actively participate in the mock poll process and take their signatures on
the register maintained as per Annexure-16.
```

- Repository notes: Section Title: COMMISSIONING OF EVMs (CANDIDATE SET) & VVPATs; Topic: Testing / Preparation; Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-129

- Evidence ID: `EV-ECI-01-129`
- Source ID: `ECI-01`
- Page Number: 36
- Exact extracted text:

```text
d. Separate team for each EVM in which 1000 votes are cast during mock poll.
```

- Repository notes: Section Title: c. Allow authorized engineers/technical staff of BEL and ECIL only to enter the preparation; Topic: Testing / Preparation; Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-156

- Evidence ID: `EV-ECI-01-156`
- Source ID: `ECI-01`
- Page Number: 43
- Exact extracted text:

```text
NOTE: Instruct the polling parties for not testing the VVPAT at the time of dispersal
and before mock poll at polling station under any circumstance.
```

- Repository notes: Section Title: NOTE: Instruct the polling parties for not testing the VVPAT at the time of dispersal; Topic: VVPAT; Testing / Preparation; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-161

- Evidence ID: `EV-ECI-01-161`
- Source ID: `ECI-01`
- Page Number: 45
- Exact extracted text:

```text
Chapter - 11
POLL DAY
11.1. Layout of polling station
```

- Repository notes: Section Title: Chapter - 11; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-163

- Evidence ID: `EV-ECI-01-163`
- Source ID: `ECI-01`
- Page Number: 46
- Exact extracted text:

```text
11.3. RESPONSIBILITIES OF DEO & PRESIDING OFFICER ON POLL DAY
In order to ensure that the conduct of the Presiding Officers and other polling staff complies
with secrecy of votes, the following instructions shall be strictly adhered to: -
11.3.1. SUPPLY OF DUMMY BALLOT PAPER TO PRESIDING OFFICER
a) Supply a printed sample of EVM Balloting unit pasted on a cardboard (real size) to all the
Presiding Officers along with other polling materials at the time of dispatch.
b) While printing such model ballot, ensure that only dummy name and dummy symbols that
are not in use, are used and not any real names or symbols and print in colour so that ‘blue
button’ ‘green light’ and ‘red light’ etc. are clearly represented.
11.3.2. RESPONSIBILITIES OF PRESIDING OFFICER
Presiding Officers are responsible for the conduct of the poll in the polling station and they must
have a sound knowledge of the voting procedures.
a) Whenever any voter asks for help or expresses inability to vote using EVM, explain to the
voter the voting process using the cardboard model of the EVM ballot in such a manner that
```

- Repository notes: Section Title: 11.3. RESPONSIBILITIES OF DEO & PRESIDING OFFICER ON POLL DAY; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-165

- Evidence ID: `EV-ECI-01-165`
- Source ID: `ECI-01`
- Page Number: 46
- Exact extracted text:

```text
11.3.3. RESPONSIBILITIES OF POLLING OFFICER-I
Before the first voter signs in Form 17A (Register of Voters), the Polling Officer-I shall check
with the Presiding Officer and record in INK in Form 17A that “Total in the Control Unit
checked and found to be Zero”.
```

- Repository notes: Section Title: 11.3. RESPONSIBILITIES OF DEO & PRESIDING OFFICER ON POLL DAY; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-166

- Evidence ID: `EV-ECI-01-166`
- Source ID: `ECI-01`
- Page Number: 47
- Exact extracted text:

```text
3. Place BU & VVPAT in actual Voting Compartment. These should not be moved after mock poll.
```

- Repository notes: Section Title: 11.4. MOCK POLL ON THE DAY OF POLL; Topic: VVPAT; Testing / Preparation; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-167

- Evidence ID: `EV-ECI-01-167`
- Source ID: `ECI-01`
- Page Number: 47
- Exact extracted text:

```text
7. Show that VVPAT is empty
```

- Repository notes: Section Title: 11.4. MOCK POLL ON THE DAY OF POLL; Topic: VVPAT; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-205

- Evidence ID: `EV-ECI-01-205`
- Source ID: `ECI-01`
- Page Number: 60
- Exact extracted text:

```text
c) During the round-wise counting of EVMs, if there is any case in which the total
votes polled in CU does not match the record of votes in Form 17-C, it is an
indication that the Close-Result-Clear (CRC) protocol after mock poll was not
followed in this polling station during the actual poll.
d) RO/ARO must explain the exact details and reasons for such a scenario to the
contesting candidates/election agents/counting agents present in the counting hall.
e) In all cases falling under (b) and (c) above, Count the corresponding VVPATs for
these polling stations after completing all counting rounds with CUs.
14.5.2 After the completion of all regular rounds of Control Unit counting, the following
procedure to be followed:
A. For State Assembly Elections:
i. If the winning margin is more than the total votes polled in all such polling stations, declare
the result without these polling stations as these polling stations will not be considered for
the counting.
```

- Repository notes: Section Title: c) During the round-wise counting of EVMs, if there is any case in which the total; Topic: VVPAT; Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-209

- Evidence ID: `EV-ECI-01-209`
- Source ID: `ECI-01`
- Page Number: 61
- Exact extracted text:

```text
as per Rule 56D(4)(b) of the Conduct of Elections Rules, 1961. Amend the result
sheet and announce final result accordingly.
e) A thorough analysis/enquiry will be conducted in due course in all cases where the
VVPAT slip count failed to tally with the electronic result of the CU and determine
the exact reasons- technological, procedural, systemic, human error or lapses in
compliance.
f) The serial no. of all EVMs used for polling must be counter checked by counting
agents and a certificate to this extent to be obtained from them at the time of counting.
14.6 Candidate Demanding VVPAT PAPER SLIPS COUNTING under Rule 56D
After announcement of result sheet entries, any candidate, their election agent or their counting
agents may apply in writing to the RO for counting the printed VVPAT paper slips in any or all
polling stations. If such application is received, the RO should pass a speaking order on whether
the VVPAT paper slips should be counted. If the RO decides to allow the counting of the VVPAT
paper slips of any or all polling stations, such decision of the RO must be recorded in writing
```

- Repository notes: Section Title: from the VVPAT after mock poll or CRC not done in CU after mock poll or other; Topic: VVPAT; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-210

- Evidence ID: `EV-ECI-01-210`
- Source ID: `ECI-01`
- Page Number: 61
- Exact extracted text:

```text
along with the reasons thereof. The RO should give due consideration to the following:
14.6.1 Whether the total number of votes polled in that polling station is greater or lesser than the
margin of votes between winning candidate and candidate demanding the counting.
14.6.2 Whether EVM had a problem and was replaced at that polling station during poll
14.6.3 Whether there was any complaint about VVPAT not printing or complaints by any voter
under Rule 49MA in that polling station during the poll.
14.7 MANDATORY VERIFICATION OF VVPAT PAPER SLIPS:
Mandatory verification of VVPAT paper slips of randomly selected 05 (five) polling stations must
be conducted in all General and Bye Elections to the House of the People and State Legislative
```

- Repository notes: Section Title: from the VVPAT after mock poll or CRC not done in CU after mock poll or other; Topic: VVPAT; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-253

- Evidence ID: `EV-ECI-01-253`
- Source ID: `ECI-01`
- Page Number: 79
- Exact extracted text:

```text
P = Poll day
C = Counting day
STANDARD SCHEDULE FOR BYE-ELECTION
```

- Repository notes: Section Title: P = Poll day; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-254

- Evidence ID: `EV-ECI-01-254`
- Source ID: `ECI-01`
- Page Number: 79
- Exact extracted text:

```text
PROCESS TIME SCHEDULE
1 2
Assessment of EVMs/VVPATs by CEO V+1
Ordering of consumables LOI V+1
FLC start V+15
FLC completion V+30
```

- Repository notes: Section Title: P = Poll day; Topic: VVPAT; Testing / Preparation; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-319

- Evidence ID: `EV-ECI-01-319`
- Source ID: `ECI-01`
- Page Number: 107
- Exact extracted text:

```text
(Mock Poll certification during FLC of VVPATs)
Date:……………..
Name of State/UT:
Name of District:
Address of hall:
It is certified that the results of the printed ballot slips of VVPATs (list of unique ID of
VVPATs attached) have been tallied with the electronic result of the respective Control
Units. There are no discrepancies between the electronic count of the Control Units and count
of printed ballot paper slips of VVPATs.
S.No. Name of Name of Identity Signature of Remarks, if
National/State representative of document representative any.
Party political party No. with date
with party
affiliation
```

- Repository notes: Section Title: (Mock Poll certification during FLC of VVPATs); Topic: VVPAT; Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-320

- Evidence ID: `EV-ECI-01-320`
- Source ID: `ECI-01`
- Page Number: 107
- Exact extracted text:

```text
Name of Engineers of BEL/ECIL (Signature)
1.
2.
3.
(Signature)………………………………………………………………….
Name of FLC-Supervisor……………………………………………..
Designation………………………………………………………………..
```

- Repository notes: Section Title: (Mock Poll certification during FLC of VVPATs); Topic: Testing / Preparation; Manufacturing / Firmware; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-321

- Evidence ID: `EV-ECI-01-321`
- Source ID: `ECI-01`
- Page Number: 108
- Exact extracted text:

```text
Annexure - 7
(Mock Poll Random Selection During FLC)
Date: ……………..
Name of State/UT:
Name of District:
Address of hall:
It is certified that I have been allowed to pick machines (EVMs as well as VVPATs) randomly
for the purpose of mock-poll.
Sl. Name of Name of Identity Signature of Remarks, if
No. National/State representative of document representative any.
Party political party with No. with date
party affiliation
```

- Repository notes: Section Title: Page 108; Topic: VVPAT; Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-322

- Evidence ID: `EV-ECI-01-322`
- Source ID: `ECI-01`
- Page Number: 109
- Exact extracted text:

```text
Annexure - 8
(Mock Poll by Representatives of Political Parties during FLC)
Date:……………..
Name of State/UT:
Name of District:
Address of hall:
It is certified that I have done mock poll on…. .................................................................. EVMs
along with VVPATs and I am fully satisfied with the functioning of EVMs.
S. No. Name of Name of Identity Signature of Remarks, if
National/ representative of document No. representative any.
State Party political party with with date
party affiliation
```

- Repository notes: Section Title: Page 109; Topic: VVPAT; Testing / Preparation; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-345

- Evidence ID: `EV-ECI-01-345`
- Source ID: `ECI-01`
- Page Number: 127
- Exact extracted text:

```text
Name of representative Identity Signature
Name of Remark,
S.No. of candidate with party document of candidate/his
candidate if any.
affiliation, if any No. with date representative
```

- Repository notes: Section Title: (Mock Poll certification during Preparation of EVMs); Topic: Official Technical / Procedural Claim; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-348

- Evidence ID: `EV-ECI-01-348`
- Source ID: `ECI-01`
- Page Number: 131
- Exact extracted text:

```text
PRESIDING OFFICER’S REPORT
PART-I : MOCK POLL
(TO BE FILLED BEFORE COMMENCEMENT OF ACTUAL POLL)
1. Name of the constituency (in block letters): To be pre-printed
2. Date of poll: To be pre-printed
3. Number and Name of the polling station:
4. (a) Details of Electronic Voting Machine and VVPAT used-
(BU- Balloting Unit, CU- Control Unit and VVPAT- Voter Verifiable Paper Audit
```

- Repository notes: Section Title: (b) Following polling agents witness the replacement process:; Topic: VVPAT; Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-351

- Evidence ID: `EV-ECI-01-351`
- Source ID: `ECI-01`
- Page Number: 132
- Exact extracted text:

```text
5. Mock poll details –
(a) Conduct of mock poll and verification of mock poll data
S. Name of Number Number Number Result Signature
No. the of votes of votes of VVPAT displayed in of polling
Candidate cast displayed printed CU & Printed agents
during in CU on Paper slips Paper Slips with party
mock poll checking the against count tallied abbreviation
result candidates with each
other (YES/
NO)
1.
2.
3.
NOTA
```

- Repository notes: Section Title: 5. Mock poll details –; Topic: VVPAT; Testing / Preparation; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-357

- Evidence ID: `EV-ECI-01-357`
- Source ID: `ECI-01`
- Page Number: 134
- Exact extracted text:

```text
PRESIDING OFFICER’S REPORT
PART-II : EVM/VVPAT REPLACEMENT
(TO BE FILLED DURING POLL & AFTER COMPLETION OF POLL
DEPENDING ON CASE/SITUATION)
Name of election:……………………………………………….. (to be pre-printed)
No. and Name of AC/AS: …………………………………….. (to be pre-printed)
No. and Name of PC: ………………………………………….. (to be pre-printed)
Polling Station No:………………………………………………………………
(a) Replacement of EVM and VVPAT during actual poll process
```

- Repository notes: Section Title: S. No. Particulars BU CU VVPAT; Topic: VVPAT; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-360

- Evidence ID: `EV-ECI-01-360`
- Source ID: `ECI-01`
- Page Number: 135
- Exact extracted text:

```text
PRESIDING OFFICER’S REPORT
PART-III : POWER PACK REPLACEMENT IN CU
(TO BE FILLED DURING MOCK POLL, POLL & AFTER COMPLETION OF
POLL DEPENDING ON CASE/SITUATION)
```

- Repository notes: Section Title: Page 135; Topic: Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-368

- Evidence ID: `EV-ECI-01-368`
- Source ID: `ECI-01`
- Page Number: 139
- Exact extracted text:

```text
(Report on getting result data from Control Unit whose CLOSE button was not
pressed by Presiding Officer at the end of poll)
Name of State/UT :
Name of District :
Name of election :
Number & Name of Assembly/Parliamentary Constituency :
Date of Counting :
It is certified that the result has been obtained from the following Control Unit(s) after pressing
CLOSE button in the presence of the contesting candidates/their counting agents. The result
of the election has been declared taking into consideration the result from this machine as well.
Sl. Polling Unique ID No. of No. of votes polled in the
Detailed Report
No. Station No. Control Unit Control Unit as per Form 17C
```

- Repository notes: Section Title: (Report on getting result data from Control Unit whose CLOSE button was not; Topic: Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-369

- Evidence ID: `EV-ECI-01-369`
- Source ID: `ECI-01`
- Page Number: 139
- Exact extracted text:

```text
Final statement showing votes polled by the winning and runner up candidates
S.No. Name of candidate Party affiliation, if any Votes polled
```

- Repository notes: Section Title: (Report on getting result data from Control Unit whose CLOSE button was not; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-370

- Evidence ID: `EV-ECI-01-370`
- Source ID: `ECI-01`
- Page Number: 140
- Exact extracted text:

```text
(Report on discrepancy in total votes shown in the Control Unit whose
CLOSE button was not pressed by Presiding Officer at the end of
poll and as mentioned in Form 17-C)
Name of State/UT:
Name of District:
Name of election:
Number & Name of Assembly/Parliamentary Constituency:
Date of Counting:
It is certified that the discrepancy has been noticed in the total votes polled in the following
Control Unit(s), after pressing TOTAL button of the Control Unit and comparing it with the
total votes polled mentioned in Form17-C.
```

- Repository notes: Section Title: (Report on discrepancy in total votes shown in the Control Unit whose; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-373

- Evidence ID: `EV-ECI-01-373`
- Source ID: `ECI-01`
- Page Number: 141
- Exact extracted text:

```text
(Report on discrepancy in total votes shown in the Control Unit whose
CLOSE button was not pressed by Presiding Officer at the end of poll and
as mentioned in Form 17-C)
Name of State/UT:
Name of District:
Name of election:
Number & Name of Assembly/Parliamentary Constituency:
Date of Counting:
It is certified that the discrepancy has been noticed in the total votes polled in the following
Control Unit(s), after pressing TOTAL button of the Control Unit and comparing it with the
total votes polled mentioned in Form17-C.
Sl. Polling Unique ID No. No. of votes polled No. of votes
No. Station of Control Unit displayed by Control polled in the Remarks
No. Unit on pressing TOTAL Control Unit as
```

- Repository notes: Section Title: (Report on discrepancy in total votes shown in the Control Unit whose; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-388

- Evidence ID: `EV-ECI-01-388`
- Source ID: `ECI-01`
- Page Number: 149
- Exact extracted text:

```text
It has been confirmed that no EP/Court Case is pending with regard to election _____
(Name of Election).
I hereby nominate Smt./Sh………………………………………..(name and designation),
Officer incharge responsible
to shred VVPAT Paper slips pertaining to mock poll and actual poll_________( Name of
election).
```

- Repository notes: Section Title: Appointment of Officer for shredding VVPAT slips; Topic: VVPAT; Testing / Preparation; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-389

- Evidence ID: `EV-ECI-01-389`
- Source ID: `ECI-01`
- Page Number: 149
- Exact extracted text:

```text
The Officer shall submit a certificate that all VVPAT paper slips pertaining to mock poll and
actual
poll of ………………………..(name of election) have been shredded by using Paper Shredding
Machine in
his/her presence, within 7 days of issuing of this order.
```

- Repository notes: Section Title: Appointment of Officer for shredding VVPAT slips; Topic: VVPAT; Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-391

- Evidence ID: `EV-ECI-01-391`
- Source ID: `ECI-01`
- Page Number: 150
- Exact extracted text:

```text
I, further certify that all the VVPAT paper slips pertaining to mock poll and actual poll
of ………………………. (name of election, if any), which are involved in Election
Petition……………….. or Court Case, have been kept, as per the Commission’s instructions.
```

- Repository notes: Section Title: I, further certify that all the VVPAT paper slips pertaining to mock poll and actual poll; Topic: VVPAT; Testing / Preparation; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-395

- Evidence ID: `EV-ECI-01-395`
- Source ID: `ECI-01`
- Page Number: 152
- Exact extracted text:

```text
(To be filled on Poll day)
(a) At the time of mock poll on poll day
Sl. No. and Unique ID of units replaced Unique ID of units provided Sign of the
No. name of at polling station to polling station Presiding
Polling Officer
Station
```

- Repository notes: Section Title: (To be filled on Poll day); Topic: Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-396

- Evidence ID: `EV-ECI-01-396`
- Source ID: `ECI-01`
- Page Number: 152
- Exact extracted text:

```text
Unique Unique Unique Unique Unique Unique
ID of ID of ID of ID of ID of ID of
BU CU VVPAT BU CU VVPAT
```

- Repository notes: Section Title: (To be filled on Poll day); Topic: VVPAT; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-003

- Evidence ID: `EV-MISC-01-003`
- Source ID: `MISC-01`
- Page Number: 3
- Exact extracted text:

```text
Different Phases of Elections
This phase starts generally one year / 6 months before the
elections and extends up to the date of the announcement
of elections. This phase is characterized by Election
Pre-Election Planning and Electoral Roll preparation
Phase
02 This phase is the most important phase which starts from the
Election date of the announcement, runs through the poll day, and
Phase ends on the conclusion of counting.
Post Election
Phase
```

- Repository notes: Section Title: Page 3; Topic: Testing / Preparation; Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-092

- Evidence ID: `EV-MISC-01-092`
- Source ID: `MISC-01`
- Page Number: 65
- Exact extracted text:

```text
5. Commissioning/Preparation
 Mock poll with one vote to each candidate with CU, BU and
VVPAT
 High rate mock poll with 1000 votes in randomly selected 5%
EVMs and VVPATs by the representative of political parties/
candidates and verification.
 Replacement of particular BU, CU and VVPAT in case of non-
functioning of any of these units
 Shredding of VVPAT slips during commissioning on daily basis in
presence of RO/ARO
 Pasting of ‘Reserve’ stickers on reserve units
```

- Repository notes: Section Title: 5. Commissioning/Preparation; Topic: VVPAT; Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-094

- Evidence ID: `EV-MISC-01-094`
- Source ID: `MISC-01`
- Page Number: 66
- Exact extracted text:

```text
a) Checking of d) Conduct of
b) Preparation of c) Candidate
Balloting Higher Rate of
VVPAT Setting in CU
Units(BUs) Mock Poll
```

- Repository notes: Section Title: Process flow in the commissioning/preparation; Topic: VVPAT; Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-096

- Evidence ID: `EV-MISC-01-096`
- Source ID: `MISC-01`
- Page Number: 67
- Exact extracted text:

```text
Written intimation to all the candidates
about the schedule for their presence to
oversee the commissioning and actively
participate in the mock poll process and
take their signatures on the register.
```

- Repository notes: Section Title: Commissioning of EVMs/VVPATs to be done after the; Topic: Testing / Preparation; Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-100

- Evidence ID: `EV-MISC-01-100`
- Source ID: `MISC-01`
- Page Number: 70
- Exact extracted text:

```text
Manpower for preparation
1. Only the authorized engineers of BEL/ECIL associate for
the commissioning of EVMs/ VVPATs.
2. BEL/ECIL to share the list of engineers with DEO for
carrying out task during the commissioning of
EVMs/VVPATs in a district along with their identity card
numbers etc.
3. Allow authorized engineers/technical staff of BEL and ECIL
only to enter the preparation hall.
4. Separate team for each EVM in which 1000 votes are cast
during mock poll.
```

- Repository notes: Section Title: Manpower for preparation; Topic: VVPAT; Testing / Preparation; Vote Recording / Counting; Manufacturing / Firmware; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-109

- Evidence ID: `EV-MISC-01-109`
- Source ID: `MISC-01`
- Page Number: 75
- Exact extracted text:

```text
Press the Close button and wait till POLL CLOSED is displayed
```

- Repository notes: Section Title: EVM – Candidates Setting; Topic: Hardware Description; Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-111

- Evidence ID: `EV-MISC-01-111`
- Source ID: `MISC-01`
- Page Number: 75
- Exact extracted text:

```text
Thereafter, press Clear button and wait till END is displayed
```

- Repository notes: Section Title: EVM – Candidates Setting; Topic: Hardware Description; Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-125

- Evidence ID: `EV-MISC-01-125`
- Source ID: `MISC-01`
- Page Number: 86
- Exact extracted text:

```text
Poll Day Report from PrO on EVMs & VVPATs
A. Part – I Mock Poll Certificate *
B. Part – II Replacement of Power Pack of the Control Unit
C. Part – III Pressing of Close Button after Completion of Poll Certificate *
D. Part –IV EVM/VVPAT Replacement Report (if Replaced During Mock Poll)
E. Part – V EVM/VVPAT Replacement Report (if Replaced During Actual Poll)
```

- Repository notes: Section Title: Poll Day Report from PrO on EVMs & VVPATs; Topic: VVPAT; Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-137

- Evidence ID: `EV-MISC-01-137`
- Source ID: `MISC-01`
- Page Number: 95
- Exact extracted text:

```text
EXAMPLES OF CRITICAL MISTAKES
Mock-Poll on Poll Day
```

- Repository notes: Section Title:  Not pressing the CLOSE button of CU after mock-poll.; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-140

- Evidence ID: `EV-MISC-01-140`
- Source ID: `MISC-01`
- Page Number: 95
- Exact extracted text:

```text
 Do not position the VVPAT near an open window or directly under
a bulb or halogen lamp.
```

- Repository notes: Section Title:  Not pressing the CLOSE button of CU after mock-poll.; Topic: VVPAT; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-02-005

- Evidence ID: `EV-MISC-02-005`
- Source ID: `MISC-02`
- Page Number: 5
- Exact extracted text:

```text
| I Preliminary 26
2 Ballot Unit 26
5-8 Control Unit 26
| 9 Mock Poll 28
10-13 Actual Poli 52
|
,
is
}
```

- Repository notes: Section Title: Page 5; Topic: Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-010

- Evidence ID: `EV-MISC-02-010`
- Source ID: `MISC-02`
- Page Number: 7
- Exact extracted text:

```text
AEBREVIATIONS
BEL : Bharat Electronics Ltd.
BU : Ballot Unit
CU : Control Unit
DO: Data Interface
ECCI: Election Commission of India
EGIL. : Electronics Corporation of India Ltd. . s
EVM : Electronic Voting Machine
FOr ¢ Polling Date
PDY : Poll Day
PET: Poll End Time ;
PST: Poll Start Time
RTC: Real Time Clock
f
```

- Repository notes: Section Title: Page 7; Topic: Hardware Description; Vote Recording / Counting; Manufacturing / Firmware; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-064

- Evidence ID: `EV-MISC-02-064`
- Source ID: `MISC-02`
- Page Number: 23
- Exact extracted text:

```text
it - ”
| :
| - 16 -
| ‘Ready’ lamp in the Ballot Unit will start glowing upto the time the voter
| presses the Candidate button on the Ballot Unit. The button will again become
operational for the next voter only when the earlier voter has recorded
his / her vote.
Total Button (Fig. 11)
7. The ‘Total’ button, when pressed, will show the Battery status, Current Date
and Time, the number of candidates and the total number of votes recorded till
then (this button may be pressed at any time after a voter has recorded
his / her vote or before the ‘Ballot’ button is pressed to enable him / her to
record his / her vote, but not when the ‘Busy’ lamp is ON).
| Close Button (Fig. 9)
```

- Repository notes: Section Title: * Total number of votes polled; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-114

- Evidence ID: `EV-MISC-02-114`
- Source ID: `MISC-02`
- Page Number: 40
- Exact extracted text:

```text
forefinger and obtaining his / her signature / thumb impression in the Register of
Voters have been completed with regard to the first voter, the voter concerned has to
be allowed for recording his / her vote. For that purpose, press the ‘Ballot’ button on
Ballot section of the Control Unit which would make the Ballot Unit ready for recording
‘ of the vote by that voter as has been explained in Para 9 (a) of this Chapter.
CAUTION : Confirm the recording of votes by the machine duly pressing the
‘Total’ button after completion of first or second voter.
fo an
Repeat that procedure in the case of every subsequent voter. It should be ensured that
only one voter goes inside the voting compartment to vote. Special care should be
) taken to ensure that a voter goes in that compartment in the same order in which
his / her name has been entered in the ‘Register of Voters’. Also ensure that the
' ‘Ballot’ button is pressed only when the earlier voter has come out of the voting
compartment. At any time, if the total number of votes polied has to be ascertained
```

- Repository notes: Section Title: 12. Now the EVM is ready in all respects for use in actual poll. i; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-006

- Evidence ID: `EV-MISC-03-006`
- Source ID: `MISC-03`
- Page Number: 6
- Exact extracted text:

```text
1 Preliminary 45
2 Ballot Unit 4S
3-8 Control Unit 45
9 Mock Poll 48
10-15 Actual Poll fo Fo
14-15 Procedure during Poll 55
16-19 Procedure at the Close of Poil 56
```

- Repository notes: Section Title: 2-3 Ballot Unit 52; Topic: Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-068

- Evidence ID: `EV-MISC-03-068`
- Source ID: `MISC-03`
- Page Number: 36
- Exact extracted text:

```text
candidate / last candidate for each post / polling station and ward number. For details,
} refer Para 15 of Chapter-3.
Clear Button (Fig. 10)
7 5. The ‘Clear’ button is required to be pressed before the start ofa poll for clearing the
machine and showing that no votes are already recorded in favour of any candidate in all
posts. For details, refer Paras 7 and 9 of Chapter-4.
```

- Repository notes: Section Title: from the Control Unit informing all present in the polling station that the vole has been; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-117

- Evidence ID: `EV-MISC-03-117`
- Source ID: `MISC-03`
- Page Number: 55
- Exact extracted text:

```text
agents present at the polling station that no votes are already recorded in the machine.
MOCK POLL
9. After demonstrating as above that no votes are already recorded in the machine, a mock
poll should be held by recording some votes. For that purpose, perform the following
operations :
| (a) Press the ‘Ballot’ button on the Ballot section of the Control Unit. On pressing the
‘Ballot’ button, ‘Busy’ lamp in the Display Section will glow RED. Simultaneously,
the ‘Ready’ lamp on the Ballot Unit will also start glowing GREEN.
| (b) Askany polling agent to press, according to his / her choice, any of the Candidate’s
| button on the Ballot Unit for all the posts.
(c) Against each candidate’s name and symbol, there is a grey button, the access to
which is through an oval hole in the Ballot Unit. A voter has to press the button
; against the candidate of his / her choice to record his / her vote for that candidate.
He / she has to press it for all posts of his / her choice. When the voter presses the
```

- Repository notes: Section Title: agents present at the polling station that no votes are already recorded in the machine.; Topic: Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

## Source Inventory

### ECI-01

- Source ID: `ECI-01`
- Repository filename: `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Reference identifier: `ECI-01`
- Reference row: | ECI-01 | Manual on Electronic Voting Machine and VVPAT | `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf` | ECI, inferred from filename | TODO | TODO | Metadata not yet verified. |

### MISC-01

- Source ID: `MISC-01`
- Repository filename: `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Reference identifier: `MISC-01`
- Reference row: | MISC-01 | Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail | `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

### MISC-02

- Source ID: `MISC-02`
- Repository filename: `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf`
- Reference identifier: `MISC-02`
- Reference row: | MISC-02 | Electronic Voting Machine Mk IV Instruction Manual | `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

### MISC-03

- Source ID: `MISC-03`
- Repository filename: `sources/official/EVM Multipost.pdf`
- Reference identifier: `MISC-03`
- Reference row: | MISC-03 | EVM Multipost | `sources/official/EVM Multipost.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

## Relevant Source Extracts

- Official evidence excerpts already present in the repository are included above under `Official Evidence`.
- No separate repository source-excerpt file was identified for this claim.
- Original source reference: `ECI-01` -> `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Original source reference: `MISC-01` -> `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Original source reference: `MISC-02` -> `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf`
- Original source reference: `MISC-03` -> `sources/official/EVM Multipost.pdf`

## Cross References

Related claims:

- None explicitly identified in repository metadata.

Related findings:

- `HWA-001`
- `MEM-001`
- `VVPAT-001`

Related trust assumptions:

- None explicitly identified in repository metadata.

Related appendices:

- None explicitly identified in repository metadata.

Related report sections:

- Volume II: System Architecture and Trust Model (line 329)
- Volume V: Digital Vote Recording Architecture (line 1378)

## Repository Validation

Missing evidence:

- None.

Missing source IDs:

- None.

Missing report sections:

- None.

Placeholder references:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

OCR verification flags:

- `EV-MISC-02-005`
- `EV-MISC-02-010`
- `EV-MISC-02-064`
- `EV-MISC-02-114`
- `EV-MISC-03-006`
- `EV-MISC-03-068`
- `EV-MISC-03-117`

TODO markers:

- `ECI-01`
- `EV-ECI-01-122`
- `EV-ECI-01-129`
- `EV-ECI-01-161`
- `EV-ECI-01-253`
- `EV-ECI-01-345`
- `EV-ECI-01-369`
- `EV-MISC-01-003`
- `EV-MISC-01-096`
- `EV-MISC-01-109`
- `EV-MISC-01-111`
- `EV-MISC-01-137`
- `MISC-01`
- `MISC-02`
- `MISC-03`

## Reviewer Workspace

### Official Evidence Summary

The linked official evidence entries document the claim recorded for `CLM-017`.

- Official claim: Official procedures specify poll-day mock poll, actual poll, clearing, close, and post-poll operating steps.
- Evidence IDs: `EV-ECI-01-022`, `EV-ECI-01-051`, `EV-ECI-01-122`, `EV-ECI-01-129`, `EV-ECI-01-156`, `EV-ECI-01-161`, `EV-ECI-01-163`, `EV-ECI-01-165`, `EV-ECI-01-166`, `EV-ECI-01-167`, `EV-ECI-01-205`, `EV-ECI-01-209`, `EV-ECI-01-210`, `EV-ECI-01-253`, `EV-ECI-01-254`, `EV-ECI-01-319`, `EV-ECI-01-320`, `EV-ECI-01-321`, `EV-ECI-01-322`, `EV-ECI-01-345`, `EV-ECI-01-348`, `EV-ECI-01-351`, `EV-ECI-01-357`, `EV-ECI-01-360`, `EV-ECI-01-368`, `EV-ECI-01-369`, `EV-ECI-01-370`, `EV-ECI-01-373`, `EV-ECI-01-388`, `EV-ECI-01-389`, `EV-ECI-01-391`, `EV-ECI-01-395`, `EV-ECI-01-396`, `EV-MISC-01-003`, `EV-MISC-01-092`, `EV-MISC-01-094`, `EV-MISC-01-096`, `EV-MISC-01-100`, `EV-MISC-01-109`, `EV-MISC-01-111`, `EV-MISC-01-125`, `EV-MISC-01-137`, `EV-MISC-01-140`, `EV-MISC-02-005`, `EV-MISC-02-010`, `EV-MISC-02-064`, `EV-MISC-02-114`, `EV-MISC-03-006`, `EV-MISC-03-068`, `EV-MISC-03-117`
- Source IDs: `ECI-01`, `MISC-01`, `MISC-02`, `MISC-03`
- Volumes referenced: Volume II, Volume V

### Independent Technical Evidence

No independent technical evidence is integrated in this compact reviewer section for this claim. The evaluation is limited to the cited repository evidence and the completed reviewer finding supplied for integration.

### Technical Analysis

No additional technical analysis is added in this integration pass. The claim is treated within the descriptive or procedural scope stated in the claim traceability matrix.

### Assurance Assessment

Supported within the stated claim scope. The assurance distinction remains limited: the repository records official documentation and procedural descriptions, but this integration does not independently verify implementation effectiveness, deployment completeness, operational compliance, or resistance to all tampering scenarios.

### Evidence Gaps

No claim-specific evidence gaps were supplied for this compact evaluation beyond the repository validation flags already present in this package, including placeholder references, OCR verification flags, and TODO markers where listed.

### Auditor Questions

No claim-specific auditor questions were supplied for this compact evaluation.

### Preliminary Finding

**Status: Supported**

**Rationale:** The repository evidence package contains official-document evidence for the claim as worded in the claim traceability matrix. This finding supports the presence and traceability of the official claim within the cited source material. It does not convert documented procedure into demonstrated implementation, official assertion into independent verification, architecture into deployment assurance, OTP firmware into firmware authenticity, or procedural controls into proof that tampering is impossible.

### References

Repository references used by this review package:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

Supporting evidence entries:

- `EV-ECI-01-022`
- `EV-ECI-01-051`
- `EV-ECI-01-122`
- `EV-ECI-01-129`
- `EV-ECI-01-156`
- `EV-ECI-01-161`
- `EV-ECI-01-163`
- `EV-ECI-01-165`
- `EV-ECI-01-166`
- `EV-ECI-01-167`
- `EV-ECI-01-205`
- `EV-ECI-01-209`
- `EV-ECI-01-210`
- `EV-ECI-01-253`
- `EV-ECI-01-254`
- `EV-ECI-01-319`
- `EV-ECI-01-320`
- `EV-ECI-01-321`
- `EV-ECI-01-322`
- `EV-ECI-01-345`
- `EV-ECI-01-348`
- `EV-ECI-01-351`
- `EV-ECI-01-357`
- `EV-ECI-01-360`
- `EV-ECI-01-368`
- `EV-ECI-01-369`
- `EV-ECI-01-370`
- `EV-ECI-01-373`
- `EV-ECI-01-388`
- `EV-ECI-01-389`
- `EV-ECI-01-391`
- `EV-ECI-01-395`
- `EV-ECI-01-396`
- `EV-MISC-01-003`
- `EV-MISC-01-092`
- `EV-MISC-01-094`
- `EV-MISC-01-096`
- `EV-MISC-01-100`
- `EV-MISC-01-109`
- `EV-MISC-01-111`
- `EV-MISC-01-125`
- `EV-MISC-01-137`
- `EV-MISC-01-140`
- `EV-MISC-02-005`
- `EV-MISC-02-010`
- `EV-MISC-02-064`
- `EV-MISC-02-114`
- `EV-MISC-03-006`
- `EV-MISC-03-068`
- `EV-MISC-03-117`

Related report volumes: Volume II, Volume V

Related findings recorded in repository metadata: `HWA-001`, `MEM-001`, `VVPAT-001`

Related trust assumptions recorded in repository metadata: None identified in repository metadata.

### Editorial Notes

Compact reviewer integration form used for this descriptive or procedural claim. No technical reassessment, claim split, or evidence reinterpretation was performed in this integration pass.

---

# CLM-018 Review Package

## Claim Information

Claim ID: CLM-018

Claim Title: Official procedures specify replacement protocols for non-functioning BU, CU, or VVPAT units.

Official Claim: Official procedures specify replacement protocols for non-functioning BU, CU, or VVPAT units.

Current CTM Status: Not Yet Evaluated

Volumes Referenced: Volume III, Volume V

## Traceability

Evidence IDs:

- `EV-ECI-01-006`
- `EV-ECI-01-008`
- `EV-ECI-01-010`
- `EV-ECI-01-027`
- `EV-ECI-01-029`
- `EV-ECI-01-030`
- `EV-ECI-01-041`
- `EV-ECI-01-042`
- `EV-ECI-01-068`
- `EV-ECI-01-069`
- `EV-ECI-01-070`
- `EV-ECI-01-071`
- `EV-ECI-01-090`
- `EV-ECI-01-091`
- `EV-ECI-01-093`
- `EV-ECI-01-095`
- `EV-ECI-01-190`
- `EV-ECI-01-193`
- `EV-ECI-01-195`
- `EV-ECI-01-327`
- `EV-ECI-01-328`
- `EV-ECI-01-329`
- `EV-ECI-01-349`
- `EV-ECI-01-358`
- `EV-ECI-01-399`
- `EV-ECI-01-400`
- `EV-MISC-01-080`
- `EV-MISC-01-122`
- `EV-MISC-01-126`
- `EV-MISC-01-141`
- `EV-MISC-02-052`
- `EV-MISC-02-153`
- `EV-MISC-03-167`
- `EV-MISC-03-171`
- `EV-MISC-03-177`

Source IDs:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

Related Findings:

- `COM-001`
- `HWA-001`
- `MEM-001`
- `VVPAT-001`

Related Trust Assumptions:

- None explicitly identified in repository metadata.

## Official Evidence

### EV-ECI-01-006

- Evidence ID: `EV-ECI-01-006`
- Source ID: `ECI-01`
- Page Number: 6
- Exact extracted text:

```text
19 Annexure-19 Mock Poll certification during preparation of EVMs 127
20 Annexure-20 Voting compartment - Dimensions & Cascading of Balloting Units 128-130
21 Annexure-21 Presiding Officer’s Report 131-135
22 Annexure-22 Handling of CU-BU-VVPAT failiures/errors during poll
preparation of Polling Officials fault handling suggestions
23 Annexure-23 Form of Declaration by Elector 137
24 Annexure-24 Check List of Additional item of Polling Materials to be provided to
the Polling Party
25 Annexure-25 Report on getting result data from CU whoes CLOSE button was
not pressed by PO at the end of poll
26 Annexure-26 Report on discrepancy in total votes shown in the CU whose
CLOSE button was not pressed by PO at the end of poll and as 140
mentioned in Form 17-C (wining margin is more)
27 Annexure-27 Report on discrepancy in total votes shown in the CU whose
```

- Repository notes: Section Title: 6 Annexure-6 Mock Poll certification during FLC of VVPATs 107; Topic: VVPAT; Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-008

- Evidence ID: `EV-ECI-01-008`
- Source ID: `ECI-01`
- Page Number: 6
- Exact extracted text:

```text
37 Annexure-37 Certificate - All the unused reserve EVMs and VVPATs and
Defective unpolled EVMs & VVPATs
```

- Repository notes: Section Title: 6 Annexure-6 Mock Poll certification during FLC of VVPATs 107; Topic: VVPAT; Testing / Preparation; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-010

- Evidence ID: `EV-ECI-01-010`
- Source ID: `ECI-01`
- Page Number: 7
- Exact extracted text:

```text
Sl. No. Chapter No Contents Page No.
STORAGE OF EVMs & VVPATs AND OPENING OF
EVM WAREHOUSE & MOVEMENT OF EVMs & VVPATs
1 Chapter - 1 8-9
– DURING NON-ELECTION PERIOD AND DURING
EMERGENCY
2 Chapter - 2 FIRST LEVEL CHECKING (FLC) OF EVMs & VVPATs 10-14
3 Chapter - 3 FIRST RANDOMIZATION OF EVMs & VVPATs 15-18
4 Chapter - 4 REPAIRING OF DEFECTIVE EVMs & VVPATs 19
5 Chapter - 5 TRAINING AND AWARENESS OF EVMs & VVPATs 20-23
```

- Repository notes: Section Title: Page 7; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Testing / Preparation; Memory / Storage; Related Findings: MEM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-027

- Evidence ID: `EV-ECI-01-027`
- Source ID: `ECI-01`
- Page Number: 14
- Exact extracted text:

```text
• If any EVM is found defective, keep aside and send back to factory within 7 days of
completion of FLC.
• Club dispatches from more than one district to economize transport.
2.8 Supervision of FLC:
• Under direct and close supervision of DEO.
• Ensure supervision and arrangements for FLC as per ECI instructions under FLC supervisor
(officer not below the rank of Additional/Dy. DEO) and submit a certificate in Annexure-10
to the CEO through DEO.
• Daily inspection of venue and process of FLC by DEO.
• DEO/CEO to monitor through web cast.
• If webcasting is not feasible due to connectivity issue then CCTV coverage shall be done for
monitoring and recording purpose with the approval of the CEO concerned.
• Set up Control Room at CEO & DEO offices for monitoring.
• Conduct surprise inspections for FLC process and send the reports to the Commission.
```

- Repository notes: Section Title: • If any EVM is found defective, keep aside and send back to factory within 7 days of; Topic: Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Communication; Manufacturing / Firmware; Related Findings: HWA-001, COM-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-029

- Evidence ID: `EV-ECI-01-029`
- Source ID: `ECI-01`
- Page Number: 14
- Exact extracted text:

```text
For First Level Checking (FLC) purpose, the requirement of EVMs and VVPATs shall be
200% of number of polling stations of the Assembly Constituency.
```

- Repository notes: Section Title: • If any EVM is found defective, keep aside and send back to factory within 7 days of; Topic: VVPAT; Testing / Preparation; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-030

- Evidence ID: `EV-ECI-01-030`
- Source ID: `ECI-01`
- Page Number: 14
- Exact extracted text:

```text
For First Level Checking (FLC) purpose, the requirement of EVMs shall be 125% and
VVPATs shall be 135% of the number of polling stations.
```

- Repository notes: Section Title: • If any EVM is found defective, keep aside and send back to factory within 7 days of; Topic: VVPAT; Testing / Preparation; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-041

- Evidence ID: `EV-ECI-01-041`
- Source ID: `ECI-01`
- Page Number: 19
- Exact extracted text:

```text
CHAPTER - 4
REPAIRING OF DEFECTIVE EVMs & VVPATs
The defective EVMs are sent to the factory of the manufacturers concerned of the EVMs/
VVPATs, namely, BEL & ECIL for necessary repairs.
Strictly follow the following protocol for defective EVMs/VVPATs: -
1. Send FLC rejected EVMs/VVPATs to the manufacturers for repair within 7 days of
completion of FLC in that district. The CEO will coordinate and club defective Machines of
multiple districts for dispatching to the factory.
2. No movement of EVMs/VVPATs (defective or defect-free) during the period from
commencement of Candidate setting to the Counting day. Only transportation of
EVMs/VVPATs required for use in poll in subsequent phases is allowed under intimation
to the political parties/candidates.
3. Store all Defective EVMs/VVPATs not used in the poll in a separate room/warehouses,
preferably in a separate campus and never with working EVM/VVPATs.
```

- Repository notes: Section Title: CHAPTER - 4; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Memory / Storage; Manufacturing / Firmware; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-042

- Evidence ID: `EV-ECI-01-042`
- Source ID: `ECI-01`
- Page Number: 19
- Exact extracted text:

```text
4. POST ELECTION REPAIRS: After election, send all the defective EVMs & VVPATs to
the respective factory for repairs.
5. After repairs are carried out, BEL/ECIL to follow exactly the same testing protocol for all
repaired machines as for new EVMs/VVPATs.
6. The manufacturers shall not return the repaired EVMs/VVPATs to the respective State/UT
and keep these repaired EVMs/VVPATs in the factory. CEOs/DEOs are not required to
take back the EVMs/VVPATs sent to the factory for repairs. Further allocation of these
repaired EVMs/VVPATs will be done by the Commission only.
7. The manufacturers will furnish a report of the repaired EVM/VVPAT to the Commission.
Expenditure on Repairing of defective EVMs/VVPATs: Sender State will bear the payment
for repairing of all defective EVMs & VVPATs. The States/UTs where no specific Head for
meeting the expenses on repairs/maintenance of EVMs & VVPATs exist they may create
necessary sub head viz. “Maintenance of EVMs” for the purpose in consultation with the State
Government.
```

- Repository notes: Section Title: CHAPTER - 4; Topic: VVPAT; Hardware Description; Testing / Preparation; Manufacturing / Firmware; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-068

- Evidence ID: `EV-ECI-01-068`
- Source ID: `ECI-01`
- Page Number: 27
- Exact extracted text:

```text
• Fabricated steel/iron/wooden multi-layer storage rack for storing polled EVMs & VVPATs
(including defective polled) as per ECI specifications
```

- Repository notes: Section Title: • Keep polled EVMs and VVPATs (including defective polled) in multiple strong rooms,; Topic: VVPAT; Testing / Preparation; Vote Recording / Counting; Memory / Storage; Related Findings: MEM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-069

- Evidence ID: `EV-ECI-01-069`
- Source ID: `ECI-01`
- Page Number: 27
- Exact extracted text:

```text
• Single Entry / Exit with all other doors/windows sealed with brick masonry / concrete.
```

- Repository notes: Section Title: • Keep polled EVMs and VVPATs (including defective polled) in multiple strong rooms,; Topic: Procedural Safeguard / Chain of Custody; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-070

- Evidence ID: `EV-ECI-01-070`
- Source ID: `ECI-01`
- Page Number: 27
- Exact extracted text:

```text
• Two tier security arrangements round the clock. Innermost perimeter by CPAF and outer
perimeter by State Armed Police.
```

- Repository notes: Section Title: • Keep polled EVMs and VVPATs (including defective polled) in multiple strong rooms,; Topic: Procedural Safeguard / Chain of Custody; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-071

- Evidence ID: `EV-ECI-01-071`
- Source ID: `ECI-01`
- Page Number: 27
- Exact extracted text:

```text
• Separate Log book for authorized officials (including Observers, DEOs or SPs) crossing the
second security ring i.e. the middle perimeter under Videography.
```

- Repository notes: Section Title: • Keep polled EVMs and VVPATs (including defective polled) in multiple strong rooms,; Topic: Procedural Safeguard / Chain of Custody; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-090

- Evidence ID: `EV-ECI-01-090`
- Source ID: `ECI-01`
- Page Number: 29
- Exact extracted text:

```text
C. After ascertaining the position of EP/court cases from the court concerned,
(a) Within 10 days, send all the defective EVMs/VVPAT (along with list containing unique
ID of BU/CU/VVPAT) to BEL/ECIL, which are not involved in any EP/court cases.
```

- Repository notes: Section Title: • DEOs are custodian of EVMs and VVPATs.; Topic: VVPAT; Testing / Preparation; Manufacturing / Firmware; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-091

- Evidence ID: `EV-ECI-01-091`
- Source ID: `ECI-01`
- Page Number: 30
- Exact extracted text:

```text
(b) Do not open the Strong Room in which the defective EVMs/VVPAT pertaining to any
EP/court case are kept. After final disposal of the EP/Court case, send the defective
EVMs for repairs to the respective factories within one month.
```

- Repository notes: Section Title: (b) Do not open the Strong Room in which the defective EVMs/VVPAT pertaining to any; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Testing / Preparation; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-093

- Evidence ID: `EV-ECI-01-093`
- Source ID: `ECI-01`
- Page Number: 30
- Exact extracted text:

```text
E. Take following action if EP filed: -
(i) If the EVMs are the subject of the EP, the EVMs/VVPATs used at all Polling Stations
in the constituency continue to be in the safe custody of the DEO, till the EP is finally
disposed of by the Courts.
```

- Repository notes: Section Title: (b) Do not open the Strong Room in which the defective EVMs/VVPAT pertaining to any; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-095

- Evidence ID: `EV-ECI-01-095`
- Source ID: `ECI-01`
- Page Number: 30
- Exact extracted text:

```text
(iii) If EVMs & VVPATs are not subject of EP, move an application to the concerned court
for taking out the EVMs/VVPATs from the strong room for any future election or any
other purpose.
(iv) Follow the procedure for segregating the EVMs not involved in any EP/court case from
the EVMs involved in EP/Court case stored at one place: -
(a) Give a notice informing the opening of Strong Room having EVMs involved in EP/
Court Case to the petitioners/respondents of the EP/Court Case and the representatives
of all political parties in writing at least 72 hours in advance, requesting them to remain
present at the time of opening of strong room.
(b) Open the strong room in the presence of the DEO, Petitioners/respondents of the EP/
Court case and representatives of Political Parties.
(c) Segregate and take out the EVMs not involved in any EP/Court Case from the EVMs
involved in EP/Court Case from the strong room under videography and provide a
prepared list of taken out EVMs to the petitioner/respondent of the EP/court case and
```

- Repository notes: Section Title: (b) Do not open the Strong Room in which the defective EVMs/VVPAT pertaining to any; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Memory / Storage; Related Findings: MEM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-190

- Evidence ID: `EV-ECI-01-190`
- Source ID: `ECI-01`
- Page Number: 55
- Exact extracted text:

```text
STORAGE OF POLLED AND UN-POLLED EVMS &
VVPATS AFTER POLL
Four categories of EVMs and VVPATs
1. Category ‘A’ - Polled EVMs & VVPATs
2. Category ‘B’ - Defective Polled EVMs & VVPATs
3. Category ‘C’ - Defective Un-polled EVMs & VVPATs
4. Category ‘D’ - Unused Reserve EVMs & VVPATs
Three categories of strong rooms:
1. Polled strong room (Store category ‘A’ & ‘B’)
2. Defective un-polled strong room (Store category ‘C’), not in the vicinity of AC/AS
strong room
3. Reserve strong room(Store category ‘D’), not in the vicinity of AC/AS strong room
```

- Repository notes: Section Title: CHAPTER- 12; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Memory / Storage; Related Findings: MEM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-193

- Evidence ID: `EV-ECI-01-193`
- Source ID: `ECI-01`
- Page Number: 56
- Exact extracted text:

```text
Store Category ‘C’ in Un-polled Strong Room
1. Paste un-polled sticker on defective Machines carrying cases for technical evaluation and
repair of the same by the manufacturer, after completion of election.
2. Store category ‘C’ separately in a separate room other than the polled strong room.
```

- Repository notes: Section Title: Store Category ‘C’ in Un-polled Strong Room; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Manufacturing / Firmware; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-195

- Evidence ID: `EV-ECI-01-195`
- Source ID: `ECI-01`
- Page Number: 56
- Exact extracted text:

```text
Storage of Defective un-polled EVM-VVPAT (Category-C) and Un-used reserve
(Category-D)
• In case of State Legislative Assembly Election
(a) Store Category-C EVMs-VVPATs of all Assembly Constituencies in respective District
Headquarters.
(b) Store Category-D EVMs-VVPATs of all Assembly Constituencies in a single warehouse
with proper categorization of AC with temporary partition.
• In case of election(s) to the Parliamentary Constituency (ies)/Lok Sabha
(a) Store Category-C EVMs-VVPATs of all Assembly Segments at District warehouse.
(b) Store Category-D EVMs-VVPATs of all Assembly Segments in a single warehouse with
proper categorization of AS within Parliamentary Constituency.
• Categories C & D EVMs-VVPATs are deposited at the same time when all polled EVMs-
VVPATs (Category-A) and polled defective EVMs-VVPATs (Category-B) are stored in the
strong room under written intimation to candidates and proper videography. Candidates may
```

- Repository notes: Section Title: Store Category ‘C’ in Un-polled Strong Room; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Memory / Storage; Related Findings: MEM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-327

- Evidence ID: `EV-ECI-01-327`
- Source ID: `ECI-01`
- Page Number: 112
- Exact extracted text:

```text
(Certificate on completion of FLC process)
Name of State/UT:
Name of District:
Address of FLC hall:
Date:…………………..
It is certified that FLC process has been completed on..........................................................................
(date) as per
instructions of the Commission on First Level Checking of EVMs and VVPATs. I personally
inspected FLC on following dates:
The status of EVMs and VVPATs after completion of FLC is as under:
```

- Repository notes: Section Title: The defective EVMs and VVPATs shall be shifted to the manufacturer (BEL/ECIL) on…; Topic: VVPAT; Testing / Preparation; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-328

- Evidence ID: `EV-ECI-01-328`
- Source ID: `ECI-01`
- Page Number: 112
- Exact extracted text:

```text
Name Available in the District FLC Ok Quantity FLC Reject Quantity
of
District BU CU VVPAT BU CU VVPAT BU CU VVPAT
```

- Repository notes: Section Title: The defective EVMs and VVPATs shall be shifted to the manufacturer (BEL/ECIL) on…; Topic: VVPAT; Testing / Preparation; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-329

- Evidence ID: `EV-ECI-01-329`
- Source ID: `ECI-01`
- Page Number: 112
- Exact extracted text:

```text
The defective EVMs and VVPATs shall be shifted to the manufacturer (BEL/ECIL) on…
i.e.within7days from the date of completion of FLC process in the district.
(Name and Signature of District Election Officer)
```

- Repository notes: Section Title: The defective EVMs and VVPATs shall be shifted to the manufacturer (BEL/ECIL) on…; Topic: VVPAT; Testing / Preparation; Manufacturing / Firmware; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-349

- Evidence ID: `EV-ECI-01-349`
- Source ID: `ECI-01`
- Page Number: 131
- Exact extracted text:

```text
Signature of
Sector Officers
S. No. Particulars BU CU VVPAT
in case of
replacement
Unique ID of units given at the time
of dispersal
(a) Tick (√) which one found non-
functional during mock poll
(b) Reason for non-functioning
(mention error/code noticed in CU)
Unique ID of unit(s) given as
replacement during mock poll
```

- Repository notes: Section Title: (b) Following polling agents witness the replacement process:; Topic: VVPAT; Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-358

- Evidence ID: `EV-ECI-01-358`
- Source ID: `ECI-01`
- Page Number: 134
- Exact extracted text:

```text
S. No. Particulars BU CU VVPAT
(a) Unique ID of unit(s) found non-functional during
1 actual poll
(b) Time of occurrence of defects
(c) No. of votes recorded in the Control Unit by the
time the unit(s) got non-functional
(d) Reason for non-functioning
(mention error/code noticed in CU)
(e) Unique ID of new unit(s) provided as replacement
(f) Time of re-starting poll
2 Remarks, if any
```

- Repository notes: Section Title: S. No. Particulars BU CU VVPAT; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-399

- Evidence ID: `EV-ECI-01-399`
- Source ID: `ECI-01`
- Page Number: 153
- Exact extracted text:

```text
It is certified that I have received the unused/defective unused EVMs and VVPATs as
mentioned above from the Sector Officer (Name)
(Signature)
Name of RO/ ARO
```

- Repository notes: Section Title: (c) At the time of deposition of EVMs and VVPATs at Reception Centre; Topic: VVPAT; Testing / Preparation; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-400

- Evidence ID: `EV-ECI-01-400`
- Source ID: `ECI-01`
- Page Number: 154
- Exact extracted text:

```text
CERTIFICATE
I ………… (name), Returning Officer of …………….. (No. and name of AC/PC)
of……………… (district) in…….. (State/UT) for the election to ……………………….
(General/Bye-election to AC/PC) hereby certify that all the unused reserve EVMs and VVPATs
and defective unpolled EVMs and VVPATs in respect of my AC/PC have been received from all
the Sector Officer, the number tallied and accounted for and all these units have been safely stored
in the earmarked strong-rooms, as per the extant instruction of the Commission.
(Signature)
Name of RO
Date:
Place:
```

- Repository notes: Section Title: Page 154; Topic: VVPAT; Hardware Description; Testing / Preparation; Vote Recording / Counting; Memory / Storage; Related Findings: HWA-001, MEM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-080

- Evidence ID: `EV-MISC-01-080`
- Source ID: `MISC-01`
- Page Number: 58
- Exact extracted text:

```text
 Defective Units
o No electronic repair of EVMs/VVPATs to be done during FLC
o Defective units to be send back to factory within 7 days
```

- Repository notes: Section Title: 2. First Level Checking; Topic: VVPAT; Hardware Description; Testing / Preparation; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-122

- Evidence ID: `EV-MISC-01-122`
- Source ID: `MISC-01`
- Page Number: 82
- Exact extracted text:

```text
Poll Day
 Start of Mock Poll before 90 minutes in presence of atleast two
polling agents.
 If No/only one polling agent present, wait for 15 minutes.
 Atleast 50 votes and 1 vote to each candidate/NOTA
 Sealing of CU and VVPAT after mock poll
 Pressing of CLOSE BUTTON after completion of Poll
 Sealing of BU/CU/VVPAT in respective carrying case after poll
 Replacement Protocol
o Respective Unit during Mock Poll
o Entire Set (BU+CU+VVPAT) in case of Non-functional of BU or CU
and VVPAT only in case of Non-functional of VVPAT
o Handling of critical situations- no beep sound, no paper cutting,
49MA etc.
```

- Repository notes: Section Title: Poll Day; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-126

- Evidence ID: `EV-MISC-01-126`
- Source ID: `MISC-01`
- Page Number: 87
- Exact extracted text:

```text
REPLACEMENT OF EVM-VVPAT DURING ACTUAL POLL
• In case BU or CU not functioning, replace the whole set of BU, CU and VVPAT. In case of
replacement of whole set, mock poll shall again be conducted by casting of 01 vote to each
contesting candidate including NOTA. Follow mock poll process.
• In case CU shows Error “Replace VVPAT”, switch OFF the CU and replace VVPAT. No MOCK POLL
is required.
• In case CU shows Error “Replace Power Pack of VVPAT”, switch OFF the CU and replace only
Power Pack of VVPAT. No MOCK POLL is required.
• In case CU shows Error “Replace Power Pack of CU”, switch OFF the CU and replace only
Power Pack of CU and seal the power pack compartment of CU. No MOCK POLL is
required.
```

- Repository notes: Section Title: REPLACEMENT OF EVM-VVPAT DURING MOCK POLL; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-141

- Evidence ID: `EV-MISC-01-141`
- Source ID: `MISC-01`
- Page Number: 96
- Exact extracted text:

```text
EXAMPLES OF CRITICAL MISTAKES
During Poll
 Conducting mock poll, in case of replacement of VVPAT only as Mock poll is
not required to be conducted in case of only VVPAT being replaced.
 In case of non-functioning of CU or BU replacing only CU or BU. In such case
both BU and CU along with VVPAT shall be replaced.
 Non-pressing of CLOSE Button after completion of Poll.
 Damaging any seal of BU/CU/VVPAT.
```

- Repository notes: Section Title: Page 96; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-02-052

- Evidence ID: `EV-MISC-02-052`
- Source ID: `MISC-02`
- Page Number: 21
- Exact extracted text:

```text
(c) Short interrupted ‘beeps’ to draw attention to any malfunctioning,
disconnection and errors, etc. i
(d) A beep of 4 seconds when a button is pressed out of sequence.
Hl (e) A beep of 14 seconds when the voting data is being cleared.
|
```

- Repository notes: Section Title: Time Initializer Unit provided to the Commission (Procedure; Topic: Hardware Description; Vote Recording / Counting; Communication; Related Findings: COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-153

- Evidence ID: `EV-MISC-02-153`
- Source ID: `MISC-02`
- Page Number: 51
- Exact extracted text:

```text
| b) When ‘Clear’ button is Result of the previous EVM accepts ‘Clear’ button
pressed, poll is not seen. only when the result of the
: previous poll is seen, at least
once. Hence press ‘Result’
| button.
| c) When ‘Ballot’ button is ‘Close’ button is pressed This button will become
HI pressed. to close the poll and effective only when the
| hence no further polling previous result is seen and
| is possible. the EVM is cleared
I d) When ‘Result’ button The polling is not closed Close the poll by pressing the
7 is pressed. by pressing the ‘Close’ ‘Close’ button before pressing
; button. ‘Result’.
| 4A. Display showing ‘ERROR’ Control Unit is defective Replace the Control Unit with
and a beep sound and not fit for use. the good one and report to
```

- Repository notes: Section Title: | b) When ‘Clear’ button is Result of the previous EVM accepts ‘Clear’ button; Topic: Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-167

- Evidence ID: `EV-MISC-03-167`
- Source ID: `MISC-03`
- Page Number: 72
- Exact extracted text:

```text
when the EVMis switched fixed properlyorislow. — properly or replace the battery
‘ON’. (power pack) with a new one,
2. No ‘beep’ sound and The Control Unit is Replace the Control Unit with
| display indication when defective and not fit the good one and report to BEL.
the EVM is switched ‘ON’, __ for use.
| i
```

- Repository notes: Section Title: | intact and show the seal to the candidates / agents.; Topic: Hardware Description; Testing / Preparation; Manufacturing / Firmware; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-171

- Evidence ID: `EV-MISC-03-171`
- Source ID: `MISC-03`
- Page Number: 73
- Exact extracted text:

```text
4. Display showing ‘ERROR’ Control Unitis defective Replace the Control Unit with
and a beep sound is heard. and not fit for use. good one and report to BEL.
```

- Repository notes: Section Title: a) When ‘Cand. Set’ ‘Ballot’ or ‘Close’ button EVM accepts ‘Cand. Set’ button; Topic: Hardware Description; Testing / Preparation; Manufacturing / Firmware; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-177

- Evidence ID: `EV-MISC-03-177`
- Source ID: `MISC-03`
- Page Number: 74
- Exact extracted text:

```text
10. CUdisplays ’TRNG NOT CU is defective and not Replace the CU with good one
CONNEC TE TI’ or fit for use. and report to BEL.
"“TNOPERAT IVE”.
```

- Repository notes: Section Title: the ‘Ballot’ Button.; Topic: Testing / Preparation; Manufacturing / Firmware; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

## Source Inventory

### ECI-01

- Source ID: `ECI-01`
- Repository filename: `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Reference identifier: `ECI-01`
- Reference row: | ECI-01 | Manual on Electronic Voting Machine and VVPAT | `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf` | ECI, inferred from filename | TODO | TODO | Metadata not yet verified. |

### MISC-01

- Source ID: `MISC-01`
- Repository filename: `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Reference identifier: `MISC-01`
- Reference row: | MISC-01 | Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail | `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

### MISC-02

- Source ID: `MISC-02`
- Repository filename: `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf`
- Reference identifier: `MISC-02`
- Reference row: | MISC-02 | Electronic Voting Machine Mk IV Instruction Manual | `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

### MISC-03

- Source ID: `MISC-03`
- Repository filename: `sources/official/EVM Multipost.pdf`
- Reference identifier: `MISC-03`
- Reference row: | MISC-03 | EVM Multipost | `sources/official/EVM Multipost.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

## Relevant Source Extracts

- Official evidence excerpts already present in the repository are included above under `Official Evidence`.
- No separate repository source-excerpt file was identified for this claim.
- Original source reference: `ECI-01` -> `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Original source reference: `MISC-01` -> `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Original source reference: `MISC-02` -> `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf`
- Original source reference: `MISC-03` -> `sources/official/EVM Multipost.pdf`

## Cross References

Related claims:

- None explicitly identified in repository metadata.

Related findings:

- `COM-001`
- `HWA-001`
- `MEM-001`
- `VVPAT-001`

Related trust assumptions:

- None explicitly identified in repository metadata.

Related appendices:

- None explicitly identified in repository metadata.

Related report sections:

- Volume III: Hardware Architecture Assessment (line 739)
- Volume V: Digital Vote Recording Architecture (line 1378)

## Repository Validation

Missing evidence:

- None.

Missing source IDs:

- None.

Missing report sections:

- None.

Placeholder references:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

OCR verification flags:

- `EV-MISC-02-052`
- `EV-MISC-02-153`
- `EV-MISC-03-167`
- `EV-MISC-03-171`
- `EV-MISC-03-177`

TODO markers:

- `ECI-01`
- `EV-ECI-01-070`
- `EV-ECI-01-071`
- `MISC-01`
- `MISC-02`
- `MISC-03`

## Reviewer Workspace

### Official Evidence Summary

The linked official evidence entries document the claim recorded for `CLM-018`.

- Official claim: Official procedures specify replacement protocols for non-functioning BU, CU, or VVPAT units.
- Evidence IDs: `EV-ECI-01-006`, `EV-ECI-01-008`, `EV-ECI-01-010`, `EV-ECI-01-027`, `EV-ECI-01-029`, `EV-ECI-01-030`, `EV-ECI-01-041`, `EV-ECI-01-042`, `EV-ECI-01-068`, `EV-ECI-01-069`, `EV-ECI-01-070`, `EV-ECI-01-071`, `EV-ECI-01-090`, `EV-ECI-01-091`, `EV-ECI-01-093`, `EV-ECI-01-095`, `EV-ECI-01-190`, `EV-ECI-01-193`, `EV-ECI-01-195`, `EV-ECI-01-327`, `EV-ECI-01-328`, `EV-ECI-01-329`, `EV-ECI-01-349`, `EV-ECI-01-358`, `EV-ECI-01-399`, `EV-ECI-01-400`, `EV-MISC-01-080`, `EV-MISC-01-122`, `EV-MISC-01-126`, `EV-MISC-01-141`, `EV-MISC-02-052`, `EV-MISC-02-153`, `EV-MISC-03-167`, `EV-MISC-03-171`, `EV-MISC-03-177`
- Source IDs: `ECI-01`, `MISC-01`, `MISC-02`, `MISC-03`
- Volumes referenced: Volume III, Volume V

### Independent Technical Evidence

No independent technical evidence is integrated in this compact reviewer section for this claim. The evaluation is limited to the cited repository evidence and the completed reviewer finding supplied for integration.

### Technical Analysis

No additional technical analysis is added in this integration pass. The claim is treated within the descriptive or procedural scope stated in the claim traceability matrix.

### Assurance Assessment

Supported within the stated claim scope. The assurance distinction remains limited: the repository records official documentation and procedural descriptions, but this integration does not independently verify implementation effectiveness, deployment completeness, operational compliance, or resistance to all tampering scenarios.

### Evidence Gaps

No claim-specific evidence gaps were supplied for this compact evaluation beyond the repository validation flags already present in this package, including placeholder references, OCR verification flags, and TODO markers where listed.

### Auditor Questions

No claim-specific auditor questions were supplied for this compact evaluation.

### Preliminary Finding

**Status: Supported**

**Rationale:** The repository evidence package contains official-document evidence for the claim as worded in the claim traceability matrix. This finding supports the presence and traceability of the official claim within the cited source material. It does not convert documented procedure into demonstrated implementation, official assertion into independent verification, architecture into deployment assurance, OTP firmware into firmware authenticity, or procedural controls into proof that tampering is impossible.

### References

Repository references used by this review package:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

Supporting evidence entries:

- `EV-ECI-01-006`
- `EV-ECI-01-008`
- `EV-ECI-01-010`
- `EV-ECI-01-027`
- `EV-ECI-01-029`
- `EV-ECI-01-030`
- `EV-ECI-01-041`
- `EV-ECI-01-042`
- `EV-ECI-01-068`
- `EV-ECI-01-069`
- `EV-ECI-01-070`
- `EV-ECI-01-071`
- `EV-ECI-01-090`
- `EV-ECI-01-091`
- `EV-ECI-01-093`
- `EV-ECI-01-095`
- `EV-ECI-01-190`
- `EV-ECI-01-193`
- `EV-ECI-01-195`
- `EV-ECI-01-327`
- `EV-ECI-01-328`
- `EV-ECI-01-329`
- `EV-ECI-01-349`
- `EV-ECI-01-358`
- `EV-ECI-01-399`
- `EV-ECI-01-400`
- `EV-MISC-01-080`
- `EV-MISC-01-122`
- `EV-MISC-01-126`
- `EV-MISC-01-141`
- `EV-MISC-02-052`
- `EV-MISC-02-153`
- `EV-MISC-03-167`
- `EV-MISC-03-171`
- `EV-MISC-03-177`

Related report volumes: Volume III, Volume V

Related findings recorded in repository metadata: `COM-001`, `HWA-001`, `MEM-001`, `VVPAT-001`

Related trust assumptions recorded in repository metadata: None identified in repository metadata.

### Editorial Notes

Compact reviewer integration form used for this descriptive or procedural claim. No technical reassessment, claim split, or evidence reinterpretation was performed in this integration pass.

---

# CLM-019 Review Package

## Claim Information

Claim ID: CLM-019

Claim Title: Official procedures specify sealing controls for BU, CU, VVPAT, paper-roll, candidate-set, and result sections.

Official Claim: Official procedures specify sealing controls for BU, CU, VVPAT, paper-roll, candidate-set, and result sections.

Current CTM Status: Not Yet Evaluated

Volumes Referenced: Volume III, Volume IV

## Traceability

Evidence IDs:

- `EV-ECI-01-014`
- `EV-ECI-01-078`
- `EV-ECI-01-132`
- `EV-ECI-01-133`
- `EV-ECI-01-134`
- `EV-ECI-01-135`
- `EV-ECI-01-136`
- `EV-ECI-01-137`
- `EV-ECI-01-168`
- `EV-ECI-01-169`
- `EV-ECI-01-173`
- `EV-ECI-01-174`
- `EV-ECI-01-176`
- `EV-ECI-01-177`
- `EV-ECI-01-178`
- `EV-ECI-01-179`
- `EV-ECI-01-180`
- `EV-ECI-01-189`
- `EV-ECI-01-197`
- `EV-ECI-01-235`
- `EV-ECI-01-265`
- `EV-ECI-01-270`
- `EV-ECI-01-271`
- `EV-ECI-01-281`
- `EV-ECI-01-291`
- `EV-ECI-01-292`
- `EV-ECI-01-307`
- `EV-ECI-01-309`
- `EV-ECI-01-323`
- `EV-ECI-01-341`
- `EV-ECI-01-353`
- `EV-ECI-01-354`
- `EV-ECI-01-355`
- `EV-ECI-01-356`
- `EV-ECI-01-385`
- `EV-MISC-01-023`
- `EV-MISC-01-024`
- `EV-MISC-01-025`
- `EV-MISC-01-026`
- `EV-MISC-01-043`
- `EV-MISC-01-076`
- `EV-MISC-01-101`
- `EV-MISC-01-102`
- `EV-MISC-01-103`
- `EV-MISC-01-104`
- `EV-MISC-01-105`
- `EV-MISC-01-123`
- `EV-MISC-01-124`
- `EV-MISC-02-004`
- `EV-MISC-02-025`
- `EV-MISC-02-027`
- `EV-MISC-02-028`
- `EV-MISC-02-031`
- `EV-MISC-02-032`
- `EV-MISC-02-034`
- `EV-MISC-02-035`
- `EV-MISC-02-070`
- `EV-MISC-02-071`
- `EV-MISC-02-072`
- `EV-MISC-02-074`
- `EV-MISC-02-075`
- `EV-MISC-02-078`
- `EV-MISC-02-079`
- `EV-MISC-02-080`
- `EV-MISC-02-094`
- `EV-MISC-02-096`
- `EV-MISC-02-100`
- `EV-MISC-02-106`
- `EV-MISC-02-107`
- `EV-MISC-02-111`
- `EV-MISC-02-112`
- `EV-MISC-02-123`
- `EV-MISC-02-129`
- `EV-MISC-02-130`
- `EV-MISC-02-135`
- `EV-MISC-02-136`
- `EV-MISC-02-141`
- `EV-MISC-02-143`
- `EV-MISC-03-005`
- `EV-MISC-03-025`
- `EV-MISC-03-026`
- `EV-MISC-03-028`
- `EV-MISC-03-031`
- `EV-MISC-03-079`
- `EV-MISC-03-081`
- `EV-MISC-03-083`
- `EV-MISC-03-087`
- `EV-MISC-03-088`
- `EV-MISC-03-089`
- `EV-MISC-03-108`
- `EV-MISC-03-125`
- `EV-MISC-03-127`
- `EV-MISC-03-140`
- `EV-MISC-03-141`
- `EV-MISC-03-151`
- `EV-MISC-03-152`
- `EV-MISC-03-153`
- `EV-MISC-03-161`
- `EV-MISC-03-163`

Source IDs:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

Related Findings:

- `HWA-001`
- `MEM-001`
- `VVPAT-001`

Related Trust Assumptions:

- None explicitly identified in repository metadata.

## Official Evidence

### EV-ECI-01-014

- Evidence ID: `EV-ECI-01-014`
- Source ID: `ECI-01`
- Page Number: 9
- Exact extracted text:

```text
closing of EVM-warehouse.
• Allow Political Parties Representatives to remain present during opening and closing of the
warehouse.
• Conduct of videography is mandatory.
• In case of exigencies like flood or fire etc, if videography is not feasible, video of opening/
closing of warehouse shall be made through mobile.
• In case of exigencies like flood or fire the CEO/DEO may shift the EVMs/VVPATs under
intimation to the Commission and also take post facto approval.
• Maintain details of EVMs/VVPATs in a Master Stock Register (MSR) for every district as per
format in Annexure –1.
1.1.5 Monthly/Quarterly Inspection of warehouse by the DEO
• Monthly inspection of sealed warehouse every month and submit inspection report by 5th
day of subsequent month to the CEO concerned in Annexure-2.
• Quarterly inspection report of opening and checking the warehouse for its internal condition
```

- Repository notes: Section Title: 1.1.3 Custody of Warehouse Keys: DEO to remain over all in-charge of the safe custody; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Testing / Preparation; Memory / Storage; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-078

- Evidence ID: `EV-ECI-01-078`
- Source ID: `ECI-01`
- Page Number: 28
- Exact extracted text:

```text
• Sub-rules (1A) and (2)(cc) of Rule 92 of the Conduct of Elections Rules 1961 – Keep
all voting machines and the printed paper slips sealed under the provisions of rule 57
C of the said Rule in the custody of concerned DEO.
```

- Repository notes: Section Title: 6.1.4 Protocol for Polled EVMs:; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-132

- Evidence ID: `EV-ECI-01-132`
- Source ID: `ECI-01`
- Page Number: 36
- Exact extracted text:

```text
After firm fixation of the ballot paper followed by Ballot Paper Screen on the upper side of top
cover, seal the screen by passing the thread through two holes using address tag showing the
particulars of election with seal of the RO.
```

- Repository notes: Section Title: c. Allow authorized engineers/technical staff of BEL and ECIL only to enter the preparation; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-133

- Evidence ID: `EV-ECI-01-133`
- Source ID: `ECI-01`
- Page Number: 36
- Exact extracted text:

```text
After unmasking candidate buttons, seal the upper cover of the BU by thread passed through
holes on the top and bottom end at right side using address tags showing the particulars of
the election with the seal of the RO.
```

- Repository notes: Section Title: c. Allow authorized engineers/technical staff of BEL and ECIL only to enter the preparation; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-134

- Evidence ID: `EV-ECI-01-134`
- Source ID: `ECI-01`
- Page Number: 37
- Exact extracted text:

```text
In addition, seal BU with special “pink paper seal” affixed on lower portion of BU so that
no candidate button or name of symbol is hidden.
```

- Repository notes: Section Title: (c) Sealing of plastic cabinet of BU with pink paper seal; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-135

- Evidence ID: `EV-ECI-01-135`
- Source ID: `ECI-01`
- Page Number: 37
- Exact extracted text:

```text
(d) Sealing of Candidate Set Section and Battery Section of CU with thread & address
tag
```

- Repository notes: Section Title: (c) Sealing of plastic cabinet of BU with pink paper seal; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-136

- Evidence ID: `EV-ECI-01-136`
- Source ID: `ECI-01`
- Page Number: 37
- Exact extracted text:

```text
After Candidate set, seal cover of the Candidate Set Section of CU by passing a thread
through hole provided on the right side using address tags showing the particulars of the
election with the seal of the RO.
```

- Repository notes: Section Title: (c) Sealing of plastic cabinet of BU with pink paper seal; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-137

- Evidence ID: `EV-ECI-01-137`
- Source ID: `ECI-01`
- Page Number: 37
- Exact extracted text:

```text
8.4.2 PREPARATION OF VVPAT- Rule 49B [4(c) (i) – (iii)] of the Conduct of
Elections Rules, 1961
```

- Repository notes: Section Title: (c) Sealing of plastic cabinet of BU with pink paper seal; Topic: VVPAT; Testing / Preparation; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-168

- Evidence ID: `EV-ECI-01-168`
- Source ID: `ECI-01`
- Page Number: 47
- Exact extracted text:

```text
16. Keep mock poll VVPAT slips in Black Envelope or biodegradable opaque plastic pouch and then
Plastic Box and seal the box with Pink Paper Seal
```

- Repository notes: Section Title: 11.4. MOCK POLL ON THE DAY OF POLL; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-169

- Evidence ID: `EV-ECI-01-169`
- Source ID: `ECI-01`
- Page Number: 48
- Exact extracted text:

```text
17. Switch OFF the CU and Seal the CU with Green Paper Seal, Special Tag, Address Tag and Outer
Paper Strip Seal
```

- Repository notes: Section Title: 17. Switch OFF the CU and Seal the CU with Green Paper Seal, Special Tag, Address Tag and Outer; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-173

- Evidence ID: `EV-ECI-01-173`
- Source ID: `ECI-01`
- Page Number: 49
- Exact extracted text:

```text
11.8. VARIOUS TYPES OF SEALS USED FOR SEALING EVMs & VVPATs
```

- Repository notes: Section Title: 11.8. VARIOUS TYPES OF SEALS USED FOR SEALING EVMs & VVPATs; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-174

- Evidence ID: `EV-ECI-01-174`
- Source ID: `ECI-01`
- Page Number: 49
- Exact extracted text:

```text
11.9. SEALING OF EVMs & VVPATs ON POLL DAY
A. AT THE POLLING STATIONS ON POLL DAY AFTER MOCK POLL
(i) Sealing of plastic box having mock poll printed ballot slips with Pink Paper Seal
```

- Repository notes: Section Title: 11.8. VARIOUS TYPES OF SEALS USED FOR SEALING EVMs & VVPATs; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-176

- Evidence ID: `EV-ECI-01-176`
- Source ID: `ECI-01`
- Page Number: 50
- Exact extracted text:

```text
Then, keep the envelope in the special plastic box provided for the purpose. Seal the plastic
box with a Pink Paper Seal placed all around in such a manner that opening of the box shall
not be possible without breaking the seal.
(ii) Sealing of EVMs after Mock poll and before starting actual poll on poll day
After mock poll and clearing mock poll data, switch off the Control Unit for sealing Result
Section of the CU.
```

- Repository notes: Section Title: After the mock poll, Presiding Officer removes all the printed paper (ballot) slips from the; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-177

- Evidence ID: `EV-ECI-01-177`
- Source ID: `ECI-01`
- Page Number: 50
- Exact extracted text:

```text
Fixing of Green Paper Seal and closing of inner compartment
Affix Green paper seal on the inner side of door of Result Section and close the door in such
a manner that the two ends of the paper seal project outwards from the sides of the inner
compartment.
```

- Repository notes: Section Title: After the mock poll, Presiding Officer removes all the printed paper (ballot) slips from the; Topic: Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-178

- Evidence ID: `EV-ECI-01-178`
- Source ID: `ECI-01`
- Page Number: 51
- Exact extracted text:

```text
Seal the inner door of the Result Section by passing a thread through hole provided on
the left side using Special Tag showing the particulars of the election with the seal of the
Presiding Officer.
```

- Repository notes: Section Title: (iii) Sealing of inner door compartment (inner Result Section) with Special Tag; Topic: Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-179

- Evidence ID: `EV-ECI-01-179`
- Source ID: `ECI-01`
- Page Number: 51
- Exact extracted text:

```text
(iv) Sealing of outer door Result Section of CU with thread seal using Address Tag and
Outer Paper Strip Seal (or ABCD Seal)
```

- Repository notes: Section Title: (iii) Sealing of inner door compartment (inner Result Section) with Special Tag; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-180

- Evidence ID: `EV-ECI-01-180`
- Source ID: `ECI-01`
- Page Number: 51
- Exact extracted text:

```text
Press the outer cover of the CU and seal by passing a thread through hole provided on
the left side using Address Tag showing the particulars of the election with the seal of the
Presiding Officer.
Thereafter, Outer Paper Strip Seal (ABCD seal) is used to get glued to the Green paper seal.
```

- Repository notes: Section Title: (iii) Sealing of inner door compartment (inner Result Section) with Special Tag; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-189

- Evidence ID: `EV-ECI-01-189`
- Source ID: `ECI-01`
- Page Number: 54
- Exact extracted text:

```text
6. Deposit all the sealed EVMs and VVPATs and election records to the Returning Officer, at
the reception/collection centre, as per the prescribed procedure.
```

- Repository notes: Section Title: 6. Deposit all the sealed EVMs and VVPATs and election records to the Returning Officer, at; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-197

- Evidence ID: `EV-ECI-01-197`
- Source ID: `ECI-01`
- Page Number: 57
- Exact extracted text:

```text
CHAPTER – 13
USE OF EVM/VVPAT IN CASE OF RE-POLL
In case of re-poll:
1. Draw EVMs/VVPATs from the reserve list and inform their numbers to the candidates/
agents in writing.
2. Ensure that the address tag on the EVMs/VVPATs clearly mentions that EVMs/VVPATs
are for use in the re-poll indicating the date and PS number.
3. Paste “Re-poll EVM/VVPAT” pre-printed sticker on the EVMs/VVPATs and on their
carrying cases.
4. After re-poll, re-open the strong room in presence of the candidates/ their agents and
observer for storage of the re-polled EVMs.
5. Place re-polled EVMs/VVPATs together with the old EVMs/VVPATs which were used
earlier in the original poll. Paste “TO BE COUNTED’ sticker with bold print at the time of
placing the ‘Re-poll EVM’ in the strong room
```

- Repository notes: Section Title: 6. Paste ‘NOT TO BE COUNTED’ sticker with bold print on the old EVMs/VVPATs, to; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Memory / Storage; Related Findings: MEM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-235

- Evidence ID: `EV-ECI-01-235`
- Source ID: `ECI-01`
- Page Number: 70
- Exact extracted text:

```text
(c) Petitioner(s) and Respondents(s) of the EP shall be allowed to follow the vehicles carrying
EVMs/VVPATs.
(d) EVMs and VVPATs shall be stored in separate strong room, under double-lock system, in
the presence of District Election Officer and Petitioner(s)/Respondent(s) of the EP.
(f) The strong room shall be sealed in the presence of District Election Officer and Petitioner(s)/
Respondent(s) of the EP and Petitioner(s)/Respondent(s) shall also be allowed to put their
own seals.
(g) The entire process shall be videographed.
• Where reason for not vacating education institute cited is lack of space the Chief Electoral
Officer shall review and certify that all other warehouses, including the option of hiring
warehouses, has been explored and still there is no space available anywhere in the entire
district to store these EVMs/VVPATs.
```

- Repository notes: Section Title: Page 70; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Memory / Storage; Related Findings: HWA-001, MEM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-265

- Evidence ID: `EV-ECI-01-265`
- Source ID: `ECI-01`
- Page Number: 83
- Exact extracted text:

```text
(a) fix the label containing the names and symbol of the contesting candidates in the balloting
unit and secure that unit with his seal and the seals of such of the contesting candidates or
their election agents present as are desirous of affixing the same;
(b) set the number of contesting candidates and close the candidate set section in the control unit
and secure it with his seal and the seals of such of the contesting candidates or their election
agents present as are desirous of affixing the same;
```

- Repository notes: Section Title: a control unit and a balloting unit and shall be of such designs as may be approved by the; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Manufacturing / Firmware; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-270

- Evidence ID: `EV-ECI-01-270`
- Source ID: `ECI-01`
- Page Number: 85
- Exact extracted text:

```text
roll in a register of voters in Form 17A.
(b) Obtain the signature or the thumb impression of the elector on the said register of votes;
and
(c) Mark the name of the elector in the marked copy of the electoral roll to indicate that he has
been allowed to vote:
(d) Give details of the document produced by the elector in proof of his/her identification.]
Provided that no elector shall be allowed to vote unless he has his signature or thumb
impression on the register of voters.
(2) Notwithstanding anything contained in sub-rule (2) of rule 2, it shall be necessary for any
presiding officer or polling officer or any other officer to attest the thumb impression of the
elector on the register of voters.
49M. Maintenance of secrecy of voting by electors within the polling station and voting
procedures. —
(1) Every elector who has been permitted to vote under rule 49L shall maintain secrecy of voting
```

- Repository notes: Section Title: presiding officer shall affix his own signature on the paper seal and obtain thereon the; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-271

- Evidence ID: `EV-ECI-01-271`
- Source ID: `ECI-01`
- Page Number: 85
- Exact extracted text:

```text
within the polling station and for that purpose observe the voting procedure hereinafter laid
down.
(2) Immediately on being permitted to vote the elector shall proceed to the presiding officer
or the polling officer in-charge of the control unit of the voting machine who shall, by
pressing the appropriate button on the control unit, activate the balloting unit; for recording
of elector’s vote.
```

- Repository notes: Section Title: presiding officer shall affix his own signature on the paper seal and obtain thereon the; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-281

- Evidence ID: `EV-ECI-01-281`
- Source ID: `ECI-01`
- Page Number: 88
- Exact extracted text:

```text
49U. Sealing of other packets.—
(1) The presiding officer shall then make into separate packet,—
(a) the marked copy of the electoral roll;
(b) the register of voters in Form 17A;
(c) the cover containing the tendered ballot papers and the list in Form 17B;
(d) the list of challenged votes; and
(e) any other papers directed by the Election Commission to be kept in a sealed packet.
(2) Each packet shall be sealed with the seal of the presiding officer and with the seal either
of the candidate or of his election agent or of his polling agent who may be present at the
polling station and may desire to affix his seal thereon.
```

- Repository notes: Section Title: Provided that all electors present at the polling station before it is closed shall be; Topic: Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-291

- Evidence ID: `EV-ECI-01-291`
- Source ID: `ECI-01`
- Page Number: 92
- Exact extracted text:

```text
(a) ballot paper shall be construed as including a reference to such voting machine; 91
(b) any rule shall be construed as a reference to the corresponding rule in Chapter II of Part IV
or, as the case may be, to rule 55C or 56C or 57C].
92. Custody of ballot boxes and papers relating to election-
(1A) All voting machines used at an election shall be kept in the custody of the concerned
district election officer.
(2) The district election officer shall keep in safe custody-
(cc) the printed paper slips sealed under the provisions of rule 57C.
(dd) The packets containing registers of voters in Form 17A
[93. Production and inspection of election papers.—
(1) While in the custody of the district election officer or, as the case may be, the returning
officer—
(a) the packets of unused ballot papers with counterfoils attached thereto;
(b) the packets of used ballot papers whether valid, tendered or rejected;
```

- Repository notes: Section Title: (a) ballot paper shall be construed as including a reference to such voting machine; 91; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-292

- Evidence ID: `EV-ECI-01-292`
- Source ID: `ECI-01`
- Page Number: 92
- Exact extracted text:

```text
(c) the packets of the counterfoils of used ballot papers;
(cc) the printed paper slips sealed under the provisions of rule 57C.
(d) the packets of the marked copy of the electoral roll or, as the case may be, the list maintained
under sub-section (1) or sub-section (2) of section 152; and
[(dd) the packets containing registers of voters in form 17-A;]
(e) the packets of the declarations by electors and the attestation of their signatures; shall not
be opened and their contents shall not be inspected by, or produced before, any person or
authority except under the order of a competent court.
[1A) The control units sealed under the provisions of rule 57C and kept in the custody of the
district election officer shall not be opened and shall not be inspected by, or produced before,
any person or authority except under the orders of a competent court.]
(2) Subject to such conditions and to the payment of such fee as the Election Commission may
direct, —
(a) all other papers relating to the election shall be open to public inspection; and
```

- Repository notes: Section Title: (a) ballot paper shall be construed as including a reference to such voting machine; 91; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-307

- Evidence ID: `EV-ECI-01-307`
- Source ID: `ECI-01`
- Page Number: 101
- Exact extracted text:

```text
Annexure - 2
Form No. ECI/EVM/WH/INSP/01
Certificate of monthly/quarterly inspection of EVM-VVPAT Warehouse(s)
I, hereby, certify that as per the Commission’s instruction, I personally visited the EVM-VVPAT
warehouse(s) and I am satisfied with the arrangements as under:
S.No. Particulars Inspection Report
1 EVM-VVPAT warehouse is at (a) District Headquarters
(b) Tehsil Headquarters
(c) Other (specify the same)
2 How many entry point(s) is/are there in EVM-VVPAT
warehouse?
3 What type of lock system is observed in EVM-VVPAT
warehouse
4 Other doors and windows, if any, in the warehouse, are
```

- Repository notes: Section Title: sealed with which material; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Memory / Storage; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-309

- Evidence ID: `EV-ECI-01-309`
- Source ID: `ECI-01`
- Page Number: 101
- Exact extracted text:

```text
9 Kindly attach Photographs of inspection of warehouse(s)
10 Check for dampness/water logging/rodents/any other
abnormality etc. during quarterly inspection.
```

- Repository notes: Section Title: sealed with which material; Topic: Procedural Safeguard / Chain of Custody; Memory / Storage; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-323

- Evidence ID: `EV-ECI-01-323`
- Source ID: `ECI-01`
- Page Number: 110
- Exact extracted text:

```text
(Sealing of Control Unit of EVMs using Pink Paper Seal)
Name of State/UT:
Name of District:
Address of FLC hall:
Date:
It is certified that the sealing of the Control Units using Pink Paper Seals has been done in my
presence. I have put my signature on the Pink Paper Seals after sealing of the Control Units and
I am satisfied with the sealing of the Control Units.
Sl.No. Unique ID No. of Control Unit Pink Paper Seal Number
```

- Repository notes: Section Title: (Sealing of Control Unit of EVMs using Pink Paper Seal); Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-341

- Evidence ID: `EV-ECI-01-341`
- Source ID: `ECI-01`
- Page Number: 125
- Exact extracted text:

```text
Part-II
(Register for Sealing of Balloting Unit of EVMs using Pink Paper Seal) Name of
State/UT:
Name of District:
Address of FLC hall:
Date:
It is certified that the sealing of the Balloting Units using Pink Paper Seals has been done in my
presence. I have put my signature on the Pink Paper Seals after sealing of the Balloting Units and
I am satisfied with the sealing of the Balloting Units.
Sl. No. Unique ID No. of Balloting Unit Pink Paper Seal Number
```

- Repository notes: Section Title: Part-II; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-353

- Evidence ID: `EV-ECI-01-353`
- Source ID: `ECI-01`
- Page Number: 133
- Exact extracted text:

```text
(h) Mock poll VVPAT slips stamped with ‘MOCK POLL SLIP’ and sealed in black envelope/
biodegradable opaque plastic pouch and then sealed in plastic box with Pink Paper Slip (Yes/
No)
(i) Following witness Mock Poll and certify that mock votes tallied and that the mock votes
erased from CU after mock poll:
S. No. Name of Polling Agent Name of Name of Can- Signature of Polling
Party didate Agent
```

- Repository notes: Section Title: (h) Mock poll VVPAT slips stamped with ‘MOCK POLL SLIP’ and sealed in black envelope/; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-354

- Evidence ID: `EV-ECI-01-354`
- Source ID: `ECI-01`
- Page Number: 133
- Exact extracted text:

```text
Name and signature of the Presiding Officer
(k) It is, hereby, certify that before commencement of actual poll, ‘ TOTAL’ button of the
Control Unit has been pressed in the presence of all polling officials to ensure that ‘Total
Vote is 0’. Tick the appropriate observation:
```

- Repository notes: Section Title: (h) Mock poll VVPAT slips stamped with ‘MOCK POLL SLIP’ and sealed in black envelope/; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-355

- Evidence ID: `EV-ECI-01-355`
- Source ID: `ECI-01`
- Page Number: 133
- Exact extracted text:

```text
(i) Control Unit shows total vote ‘0’
OR
(ii) Control Unit shows total vote more than ‘0’ (means mock poll votes not cleared), hence,
clear the mock poll data.
(Signature of Presiding Officer)
```

- Repository notes: Section Title: (h) Mock poll VVPAT slips stamped with ‘MOCK POLL SLIP’ and sealed in black envelope/; Topic: Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-356

- Evidence ID: `EV-ECI-01-356`
- Source ID: `ECI-01`
- Page Number: 133
- Exact extracted text:

```text
Following witness the above process and certify that mock votes erased from the Control Unit
and mock poll VVPAT slips removed from the VVPAT before start of actual poll:
```

- Repository notes: Section Title: (h) Mock poll VVPAT slips stamped with ‘MOCK POLL SLIP’ and sealed in black envelope/; Topic: VVPAT; Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-385

- Evidence ID: `EV-ECI-01-385`
- Source ID: `ECI-01`
- Page Number: 147
- Exact extracted text:

```text
1. Paper seals supplied for use: Total No……………… 1…………..............….
Sl.No. from……………. To…………..............….
2. Paper seals used: Total No……………… 2…………..............….
Sl.No. from……………. To …………..............….
3. Unused paper seals returned to
Returning Officer: Total No……………… 3…………..............….
Sl.No. from……………. To…………..............….
4. Damaged paper seal, if any: Total No……………… 4…………..............….
Sl.No. from……………. To…………..............….
```

- Repository notes: Section Title: 1. Paper seals supplied for use: Total No……………… 1…………..............….; Topic: Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-023

- Evidence ID: `EV-MISC-01-023`
- Source ID: `MISC-01`
- Page Number: 19
- Exact extracted text:

```text
EVM – Control Unit – Candidate Set Section
Power Pack Compartment
Candidate Set
Power pack Section Door
Section Door
```

- Repository notes: Section Title: EVM – Control Unit – Candidate Set Section; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-024

- Evidence ID: `EV-MISC-01-024`
- Source ID: `MISC-01`
- Page Number: 19
- Exact extracted text:

```text
Candidate
Latch Set Button
Plug for
Power Pack
```

- Repository notes: Section Title: EVM – Control Unit – Candidate Set Section; Topic: Hardware Description; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-025

- Evidence ID: `EV-MISC-01-025`
- Source ID: `MISC-01`
- Page Number: 20
- Exact extracted text:

```text
EVM – Control Unit – Result Section
Close Result Clear
Button Button Button
```

- Repository notes: Section Title: EVM – Control Unit – Result Section; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-026

- Evidence ID: `EV-MISC-01-026`
- Source ID: `MISC-01`
- Page Number: 20
- Exact extracted text:

```text
Holes to Inner
Inner
pass thread Compartment Print Button
Latches
for sealing Door
```

- Repository notes: Section Title: EVM – Control Unit – Result Section; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-043

- Evidence ID: `EV-MISC-01-043`
- Source ID: `MISC-01`
- Page Number: 32
- Exact extracted text:

```text
Polling Parties
 After receiving EVMs & election materials, polling parties
move to their designated polling station under security
 Before actual poll, Mock-poll is conducted in the polling
station in the presence of polling agents of the contesting
candidates.
 After Mock-poll, data of mock poll is cleared and Result
section is sealed with green paper seal, tags & thread.
 After completion of poll, EVMs are escorted back to strong
room.
 Polled EVMs are stored under 24 X 7 security.
```

- Repository notes: Section Title: Polling Parties; Topic: Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Memory / Storage; Related Findings: HWA-001, MEM-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-076

- Evidence ID: `EV-MISC-01-076`
- Source ID: `MISC-01`
- Page Number: 56
- Exact extracted text:

```text
Sealing of CU Cabinet with Pink Paper Seal - Copy to political parties & to
candidates after last date of withdrawal). To keep a copy at the time of
commissioning.
```

- Repository notes: Section Title: 2. First Level Checking; Topic: Procedural Safeguard / Chain of Custody; Testing / Preparation; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-101

- Evidence ID: `EV-MISC-01-101`
- Source ID: `MISC-01`
- Page Number: 71
- Exact extracted text:

```text
Checking of Balloting Units (BUs)
Opening of outer cover of BUs by BEL/ECIL Engineers to examine and certify as in Annexure-17 that all components of BUs are
original and show to the candidates/their representatives. Separately issue detailed instructions for checking of BU by BEL and ECIL
for their respective machines and the list of equipments to carry within the preparation hall.
1. Sealing of ballot paper screen of BU with thread and address tag
```

- Repository notes: Section Title: Checking of Balloting Units (BUs); Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Manufacturing / Firmware; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-102

- Evidence ID: `EV-MISC-01-102`
- Source ID: `MISC-01`
- Page Number: 71
- Exact extracted text:

```text
After firm fixation of the ballot paper followed by Ballot Paper Screen on the upper side of top cover, seal the screen by passing
the thread through two holes using address tag showing the particulars of election with seal of the RO.
Be ensure to put a cello tape on the address tag inside the acrylic screen otherwise address tag will spill on to the Ballot
Buttons.
2. Sealing of plastic cabinet of BU with thread and address tag
```

- Repository notes: Section Title: Checking of Balloting Units (BUs); Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-103

- Evidence ID: `EV-MISC-01-103`
- Source ID: `MISC-01`
- Page Number: 71
- Exact extracted text:

```text
After unmasking candidate buttons, seal the upper cover of the BU by thread passed through holes on the top and bottom end at
right side using address tags showing the particulars of the election with the seal of the RO.
```

- Repository notes: Section Title: Checking of Balloting Units (BUs); Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-104

- Evidence ID: `EV-MISC-01-104`
- Source ID: `MISC-01`
- Page Number: 72
- Exact extracted text:

```text
Seal BU with special “pink paper seal” affixed on upper & lower portion of BU so that no candidate button or
name of symbol is hidden.
```

- Repository notes: Section Title: 3.Sealing of plastic cabinet of BU with pink paper seal; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-105

- Evidence ID: `EV-MISC-01-105`
- Source ID: `MISC-01`
- Page Number: 72
- Exact extracted text:

```text
After Candidate set, seal cover of the Candidate Set Section of CU by passing a thread through
hole provided on the both sides using address tags showing the particulars of the election with the
seal of the RO.
```

- Repository notes: Section Title: 3.Sealing of plastic cabinet of BU with pink paper seal; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-123

- Evidence ID: `EV-MISC-01-123`
- Source ID: `MISC-01`
- Page Number: 84
- Exact extracted text:

```text
Sealing of Result Section of the Control Unit
with Green Paper Seal after mock poll
```

- Repository notes: Section Title: Sealing of Result Section of the Control Unit; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-124

- Evidence ID: `EV-MISC-01-124`
- Source ID: `MISC-01`
- Page Number: 85
- Exact extracted text:

```text
Sealing of black envelope containing mock poll
stamped VVPAT slips with Pink Paper Seal
```

- Repository notes: Section Title: Sealing of black envelope containing mock poll; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-02-004

- Evidence ID: `EV-MISC-02-004`
- Source ID: `MISC-02`
- Page Number: 5
- Exact extracted text:

```text
1 Preliminary 18 |
" 23 Ballot Unit 18 |
4 Opening of Ballot Paper Screen 19 |
5-6 Fixing of Ballot Paper 20
7 Masking of Candidates’ Buttons 20 i
8 Setting of Slide Switch 21
9 Sealing of Ballot Unit 22
10 Control Unit 22
11 Power Pack Installation 22
12 Setting the Number of Contesting Candidates 25 .
13 Sealing the ‘Cand. Set’ Compartment 25
| . 14-15 Sealing the Candidate Set Section 25
| CHAPTER-4& COMMISSIONING OF EVM BY PRESIDING OFFICER AT
| POLLING STATION ON THE DATE OF POLL
```

- Repository notes: Section Title: Page 5; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-025

- Evidence ID: `EV-MISC-02-025`
- Source ID: `MISC-02`
- Page Number: 13
- Exact extracted text:

```text
sie
(a) The stand of the Ballot Unit can be held in the open condition by moving the stand
away from the base of the Ballot Unit.
(b) A 9-pin socket is provided at the bottom side of the Ballot Unit (Fig. 5(A)) for
cascading the Ballot Units (in case of more than 16 contesting candidates).
“ geen e : eseeees- Ci SLIDE SWITCH
SEALING Se
De ee fe DIT
pas daa sceasaate kane cas daa READY LAMP
| a it iF iris ur it a, Be Bl A
| rir a ren
} BOTTOM
q
i} CANDIDATES’
```

- Repository notes: Section Title: Page 13; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-027

- Evidence ID: `EV-MISC-02-027`
- Source ID: `MISC-02`
- Page Number: 14
- Exact extracted text:

```text
| My
CONTROL UNIT
17. The Control Unit controls the polling process. It is operated by the Presiding Officer or
| the First Polling Officer.
18. Top portion of the Control Unit consists of 4 sections (Fig. 6 and Fig. 7) :
: (a) Display Section,
(b) Candidate Set Section,
| (c) Result Section and
| ; DISPLAY c
(d) Ballot Section SECTION
%-———» ‘BUSY’ LAMP
‘ON’ LAMP <———@ ,
SAREE : SS RESULT SECTION
SET SECTION KS
```

- Repository notes: Section Title: Page 14; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-028

- Evidence ID: `EV-MISC-02-028`
- Source ID: `MISC-02`
- Page Number: 14
- Exact extracted text:

```text
ro)
. eee
CLOSE ELAR : ——_— BALLOT SECTION
- rg
Yo.
: Bo
FIG. 6 Front view of Control Unit
| sf
| F g 3
a : 8
tng oe
PROVISION FOR | RESULT SECTION |
THREAD SEAL LATCH
| CANDIDATE SET
```

- Repository notes: Section Title: Page 14; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-031

- Evidence ID: `EV-MISC-02-031`
- Source ID: `MISC-02`
- Page Number: 15
- Exact extracted text:

```text
\
| CANDIDATE SET
INNER DOOR
‘e ues a OUTER DOOR FOR
t e. POWER PACK &
See een ee aamaieaiimmeanasaaauanasell | CANDIDATE SET SECTION
ON Busy
Electi¢n Cammission of| India i
LATCH = CAND. SET BUTTON
PLUG <——___— POWER PACK COMPARTMENT
FIG. 8 View of Candidate Set Section
: Rs oi Busy ae : "
\ ‘ 2 o ae
i\ eiectio" commi sion
```

- Repository notes: Section Title: THREAD SEAL; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-032

- Evidence ID: `EV-MISC-02-032`
- Source ID: `MISC-02`
- Page Number: 15
- Exact extracted text:

```text
THREAD SEAL
FIG. 8(A) View of Candidate Set Section with
power pack and thread seal provision
```

- Repository notes: Section Title: THREAD SEAL; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-034

- Evidence ID: `EV-MISC-02-034`
- Source ID: `MISC-02`
- Page Number: 16
- Exact extracted text:

```text
; re . nak
r oe ® PRINT BUTTON
LATCH «— =) =
| ‘i 3
| | Fionn! bet
{
FIG. 9 View of outer compartment of Result Section
22. The door of the inner compartment has two elliptical apertures through which buttons
marked ‘Result’ and ‘Print’ are seen. The inner door can be opened by inserting the
| thumb and a finger through the two apertures above the ‘Result’ and ‘Print’ buttons
and then pressing the inner latches simultaneously, slightly inwards. In no case,
this inner door should be forced open without releasing the latches in the
manner described above, to avoid any damage to this most vital compartment.
On opening the door of the inner compartment by inserting forefinger and thumb
```

- Repository notes: Section Title: through the holes which are marked ‘Result’ and ‘Print’ and pressing the latches and; Topic: Hardware Description; Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-035

- Evidence ID: `EV-MISC-02-035`
- Source ID: `MISC-02`
- Page Number: 16
- Exact extracted text:

```text
through the holes which are marked ‘Result’ and ‘Print’ and pressing the latches and
pulling the cover up, there will be seen on its inner side a frame around the two
apertures for fixing green paper seal. This will also reveal three sub-sections with
two yellow buttons marked ‘Result’ and ‘Print’ and a white ‘Clear’ button. The
description of this para refers to Fig. 10.
FRAMES FOR
PAPER SEAL .
BUTTON i ae INNER LATCHES
| PROVISION a Se oe
| FOR THREAD gee > : INNER COMPARTMENT
SEAL y *" Ss “el pie —_—_»> COVER
PRINT y eo ene —_______» CLEARBUTTON
BUTTON rs 5
| Bt
```

- Repository notes: Section Title: through the holes which are marked ‘Result’ and ‘Print’ and pressing the latches and; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-070

- Evidence ID: `EV-MISC-02-070`
- Source ID: `MISC-02`
- Page Number: 25
- Exact extracted text:

```text
. (b) Masking the Candidates’ buttons, which are not required to be used.
(c) Setting the slide switch at the appropriate position, i.e., 1, 2, 3 or 4, as the .
| case may be, according to the number of such units which are to be used
. depending upon the number of candidates and the sequence in which they are
f to be used, and
; (d) Sealing the unit.
| ;
A= a: PROVISION FOR THREAD SEAL
| a eree - LATCHES TO BE PRESSED IN
| FIG. 14 View of Latches
}
i
SS a ee rete
```

- Repository notes: Section Title: . (b) Masking the Candidates’ buttons, which are not required to be used.; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-071

- Evidence ID: `EV-MISC-02-071`
- Source ID: `MISC-02`
- Page Number: 26
- Exact extracted text:

```text
-19-
OPENING OF BALLOT PAPER SCKEEN
4. Open the ballot paper screen, which is a transparent acrylic sheet, hinged to the top
cover on the extreme left side. The release latches of the screen are inside of the
top cover (Fig. 15). By pressing the latches simultaneously, first slightly towards
right and then pushing them downwards, the ballot Paper screen will become free
for opening onthe upper side of the top cover (Fig, 16). While opening the screen, t
care should be taken to ensure that it is not damaged.
:
RELEASE LATCH oo ag ates |
OF BALLOT PAPER a: eat ae ae
PLASTIC PINS WITH Wee ee on i
HOLES (USED FOR oS ee eo ; li
THREADED SEALING ‘Oc ee ee f
```

- Repository notes: Section Title: OF BALLOT PAPER ‘ee i; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-072

- Evidence ID: `EV-MISC-02-072`
- Source ID: `MISC-02`
- Page Number: 26
- Exact extracted text:

```text
OF BALLOT PAPER ‘ee i
SCREEN) —- » ie {
RELEASE LATCH « reed ea =— i
OF BALLOT PAPER br ie i i
SCREEN 2c pr erresaoobege: 4 ecmeeesneone i
ty aie seston Pe J
FIG. 15 Inside view of Top Cover
PROVISION FOR t
caitlin iz ™ : ae THREAD SEAL
; RELEASE LATCHES OF .
BALLOT PAPER SCREEN
' : BALLOT PAPER SCREEN |
al Sle ‘ : Bonet eas |
Le a Ne a
```

- Repository notes: Section Title: OF BALLOT PAPER ‘ee i; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-074

- Evidence ID: `EV-MISC-02-074`
- Source ID: `MISC-02`
- Page Number: 27
- Exact extracted text:

```text
6. After the ballot paper has been firmly fixed and the ballot paper screen has been
pressed fit on the upper side of the top cover, the screen is to be sealed on the inner j
side of the top cover. This is to be done by passing the thread through the two holes
```

- Repository notes: Section Title: | FIXING OF BALLOT PAPER :; Topic: Procedural Safeguard / Chain of Custody; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-075

- Evidence ID: `EV-MISC-02-075`
- Source ID: `MISC-02`
- Page Number: 27
- Exact extracted text:

```text
. on the prescribed address tag showing the particulars of the election with the seal of the
Returning Officer.
MASKING OF CANDIDATES’ BUTTONS
7. If the number of candidates on the ballot paper is less than 16, the white masking
tabs should be moved onto the Candidates’ buttons that are not to be used.
```

- Repository notes: Section Title: | FIXING OF BALLOT PAPER :; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-078

- Evidence ID: `EV-MISC-02-078`
- Source ID: `MISC-02`
- Page Number: 29
- Exact extracted text:

```text
®@ @ @
FIG. 19 Slide switch set to position ‘1’, ‘2’, ‘3° or ‘4’
| SEALING OF BALLOT UNIT
9. Close the Ballot Unit by bringing the top cover back to its original position. Pass two
| threads, through the holes at the top and bottom provided for the Purpose and seal
each thread with the Returning Officer’s seal.
NOTE : While sealing take care that direct flame does not corhe in contact
iH with the Ballot Unit and the molten wax does not fall on any part
of the machine..
il
CONTROL UNIT
|
10. The Control Unit is to be prepared by the Returning Officer by :
j (a) Installing the power pack,
```

- Repository notes: Section Title: (b) Setting the number of contesting candidates,; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-079

- Evidence ID: `EV-MISC-02-079`
- Source ID: `MISC-02`
- Page Number: 29
- Exact extracted text:

```text
i (c) Sealing the ‘Cand. Set’ button compartment and ;
(d) Sealing the Candidate Set section.
```

- Repository notes: Section Title: (b) Setting the number of contesting candidates,; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-080

- Evidence ID: `EV-MISC-02-080`
- Source ID: `MISC-02`
- Page Number: 29
- Exact extracted text:

```text
11. Open the outer door of the Candidate Set section by pressing slightly inward the
_— latch provided on the left side. Install the power pack specially supplied by mating
i the socket of the power pack to the plug. Ensure that the power pack is pressed
tight (Fig. 20) and (Fig 8(A)).
| The status of the battery is displayed when the unit is switched ‘ON’ and also on
```

- Repository notes: Section Title: (b) Setting the number of contesting candidates,; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-094

- Evidence ID: `EV-MISC-02-094`
- Source ID: `MISC-02`
- Page Number: 33
- Exact extracted text:

```text
| 12 (a) of Chapter-3.
(b) Put the power switch to ‘ON’ position. Now the EVM is ‘ON’. It will give a beep
sound and ‘ON’ lamp (Fig. 6) on the Display section of the Control Unit will glow
GREEN continuously.
; (c) Close the rear side compartment.
5. After the above mentioned steps, the Presiding Officer should open the cover of the
Result section by pressing slightly inwards the latch provided on the left side.
a. CC Ee anes ei
```

- Repository notes: Section Title: | 2. The Ballot Unit is already duly prepared in all respects and no further preparations of; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-096

- Evidence ID: `EV-MISC-02-096`
- Source ID: `MISC-02`
- Page Number: 34
- Exact extracted text:

```text
=
TOTAL POLLED
VOTES
CANDIDATE -@}
VOTES -@B
CANDIDATE -Be2
VMOTES -@
| CANDIDATE-B3
VOTES -@
CANDIDATE -B84
VOTES -@
CANDIDATE -@S
PUTES —- &
```

- Repository notes: Section Title: 6. Thereafter, the door of the inner compartment of the Result Section should be opened; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-100

- Evidence ID: `EV-MISC-02-100`
- Source ID: `MISC-02`
- Page Number: 36
- Exact extracted text:

```text
Unit and the machine is now ready to receive next vote.
(d) Repeat the process explained in the preceding Paras 9 (a), (b) and (c) for :
recording one or more votes for each of the remaining candidates. Keep a
careful account of the votes so recorded in respect of each candidate.
(e) When the votes are being so recorded, press the ‘Total’ button on the Ballot
section to verify at any time that the votes recorded in the machine tally with the
number of votes which have been polled upto that stage.
NOTE : ‘Total’ button should be pressed only after the vote has been \
recorded for any candidate and the ‘Busy’ lamp in the Display
section is OFF.
() | At the end of the mock poll, press the ‘Close’ button in the Result section. On the
‘Close’ button being so pressed, the panel in the Display section will show the
following information sequentially :
Te t2@-@l -7 1
```

- Repository notes: Section Title: Page 36; Topic: Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-106

- Evidence ID: `EV-MISC-02-106`
- Source ID: `MISC-02`
- Page Number: 39
- Exact extracted text:

```text
|
= 59
ACTUAL POLL
10. EVM can now be used for actual poll.
11. However, before the commencement of actual poll, the ‘Result’ section should
be sealed.
| NOTE : Power switch should be OFF during sealing process.
|
| After switching ‘OFF’ the Control Unit, perform the following operations :
(a) Fixing of green paper seal and closing of inner compartment :
```

- Repository notes: Section Title: (i) This seal has been printed specially by the Election Commission of; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-107

- Evidence ID: `EV-MISC-02-107`
- Source ID: `MISC-02`
- Page Number: 39
- Exact extracted text:

```text
(i) This seal has been printed specially by the Election Commission of
India on security paper serially numbered, as in the case of currency
notes at the India Security Press, Nasik. One paper seal has to be
```

- Repository notes: Section Title: (i) This seal has been printed specially by the Election Commission of; Topic: Procedural Safeguard / Chain of Custody; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-111

- Evidence ID: `EV-MISC-02-111`
- Source ID: `MISC-02`
- Page Number: 39
- Exact extracted text:

```text
INNER DOOR
FIG. 21 Fixing of green paper seal
```

- Repository notes: Section Title: (i) This seal has been printed specially by the Election Commission of; Topic: Procedural Safeguard / Chain of Custody; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-112

- Evidence ID: `EV-MISC-02-112`
- Source ID: `MISC-02`
- Page Number: 40
- Exact extracted text:

```text
3 33-
(b) Closing of Result section :
(i) The outer cover of the Result section has to be pressed for closing this
section. Before pressing the outer cover, fold the open ends of the green
paper seals neatly, in such a manner that no part of the paper seals protrudes
from either side of the cover. After pressing the outer cover, the Result
section should be sealed by passing a thread through the two holes provided
for the purpose on the jieft side of the outer cover and putting a thread seal
| with the seal of the Presiding Officer.
i]
(ii) Take care that direct flame does not come in contact with the Unit and
| molten wax does not fall on any part of the machine. !
Now use the A B C D long paper strip seal with self-adhesive at A B C D
portions to get glued to the green seal strip. This has to be learned practically. |
```

- Repository notes: Section Title: 12. Now the EVM is ready in all respects for use in actual poll. i; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-123

- Evidence ID: `EV-MISC-02-123`
- Source ID: `MISC-02`
- Page Number: 43
- Exact extracted text:

```text
(b) While sealing, take care that direct flame does not come in contact with carrying
cases and the molten wax does not fall on any part of the machine.
```

- Repository notes: Section Title: Page 43; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-129

- Evidence ID: `EV-MISC-02-129`
- Source ID: `MISC-02`
- Page Number: 45
- Exact extracted text:

```text
5. Pierce the green paper seal over the ‘Result’ button. Press ‘Result’ button.
6. On ‘Result’ button being pressed, the total number of votes recorded for each
candidate at the polling station shall be displayed automatically in the ‘Display
Panel’ in the following sequence :
COMPUTING This will be displayed when the Result
a RE SUL T button is pressed for the first time only.
ie POL, PE SUL.
| POT !6-8:-87
PST 89-54-24
PET 15-32-!2 |
SL NO-HaGagS
it CANDIDATES |
TOTAL POLLED
VOTES — 2b
```

- Repository notes: Section Title: 5. Pierce the green paper seal over the ‘Result’ button. Press ‘Result’ button.; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-130

- Evidence ID: `EV-MISC-02-130`
- Source ID: `MISC-02`
- Page Number: 45
- Exact extracted text:

```text
| CANDIDATE -@!
| VOTES -':B
```

- Repository notes: Section Title: 5. Pierce the green paper seal over the ‘Result’ button. Press ‘Result’ button.; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-135

- Evidence ID: `EV-MISC-02-135`
- Source ID: `MISC-02`
- Page Number: 47
- Exact extracted text:

```text
. 9. After the result has been noted, close the cover of Result section. Reseal it in the
manner explained in Para 11 (b) of Chapter-4 with the seal of the Returning Officer and
the candidates / their agents who are desirous of affixing their seals.
```

- Repository notes: Section Title: the ‘Result’ button for the first time the display sequence starts with ‘COMPUTING; Topic: Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-136

- Evidence ID: `EV-MISC-02-136`
- Source ID: `MISC-02`
- Page Number: 47
- Exact extracted text:

```text
10. Remove the seal of the Candidate Set section and open its outer door. Remove the
power pack. Close the outer door and reseal the Candidate Set section.
```

- Repository notes: Section Title: the ‘Result’ button for the first time the display sequence starts with ‘COMPUTING; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-141

- Evidence ID: `EV-MISC-02-141`
- Source ID: `MISC-02`
- Page Number: 48
- Exact extracted text:

```text
. 8. Seal the ‘Cand. Set’ button
compartment.
9. Seal the Candidate Set Section.
10. Put the unit in its carrying case.
oo eSsSSSSSSSSSSSSSssSsSs
a SD
```

- Repository notes: Section Title: . 8. Seal the ‘Cand. Set’ button; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-143

- Evidence ID: `EV-MISC-02-143`
- Source ID: `MISC-02`
- Page Number: 49
- Exact extracted text:

```text
the door over the inner compartment of
Result section.
| | 9. Seal the inner compartment of the Result
| section with thread.
| 10. Seal Result section and switch the unit
‘ON’.
ee, eee
| (b) During Poll
```

- Repository notes: Section Title: 1. Press the ‘Total’ button and ensure that the total number of votes polled is zero.; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-005

- Evidence ID: `EV-MISC-03-005`
- Source ID: `MISC-03`
- Page Number: 6
- Exact extracted text:

```text
2-3 Ballot Unit 52
4a Opening of Ballot Paper Screen 33
5-6 Fixing of Ballot Paper 33
7 Masking of Candidates” Buttons 34
8 Setting of Thumbwheel Switch 35
Ss Battery (Power Pack) Installation in Ballot Unit 36
10 Sealing of Ballot Unit 56
il Control Unit 36
12 Battery {Power Pack) Installation in Control Unit 37
13 Setting the Number of Contesting Candidates 38
14 Sealing the Battery (Power Pack) Section 44
15-16 Sealing the Candidate Set Section 44 ,
| ; CHAPTER-4 COMMISSIONING OF EVM BY PRESIDING OFFICER AT
POLLING STATION ON THE DATE OF POLL
```

- Repository notes: Section Title: 2-3 Ballot Unit 52; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-025

- Evidence ID: `EV-MISC-03-025`
- Source ID: `MISC-03`
- Page Number: 14
- Exact extracted text:

```text
—_— —
a Hs
CONTROL UNIT
22. The Control Unit controls the polling process. It is operated by the Presiding Officer or
the First Polling Officer.
25. Top portion of the Control Unit consists of 5 sections (Fig. 6 and Fig. 7) :
{a} Display Section
(b) Battery Pack Section
(c) Candidate Set Section
(d) Result Section
{e) Ballot Section
; DISPLAY SECTION
we | Se ‘BUSY’ LAMP
ate | alin 1
```

- Repository notes: Section Title: cms Boge is Po CANDIDATE SET SECTION; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-026

- Evidence ID: `EV-MISC-03-026`
- Source ID: `MISC-03`
- Page Number: 14
- Exact extracted text:

```text
cms Boge is Po CANDIDATE SET SECTION
(POWER PACK) ee er RESULT SECTION
iN ee . BALLOT BUTTON
CLOSE FLAP oo on
SS «aS BALLOT SECTION
FIG. 6 - Front view of Control Unit
(POWER PACK) | 2 &™ | ff. he | a Cc te |
; PROVISION — PROVISION |
FOR FOR CANDIDATE SET
THREAD SEAL RESULT THREAD SEAL = SECTION COVER
SECTION
COVER
FIG. 7 - Side view of Control Unit
ee
```

- Repository notes: Section Title: cms Boge is Po CANDIDATE SET SECTION; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-028

- Evidence ID: `EV-MISC-03-028`
- Source ID: `MISC-03`
- Page Number: 15
- Exact extracted text:

```text
ge ll CO SECTION
| Ae [anime nents a Eee
| BATTERY (POWER PACK) COMPARTMENT :
| FIG. 8 - View of Battery (Power Pack) section
es UT HN ort ree CUM OOO oo
Bese at atl ea eee
| & * eee =
| (POWER PACK) a meee _ oe a
PROVISION FOR *——* 9 ao ee age |
| THREAD SEAL Bl Gees a
| 5 Siate Flector Commission Hanns =
FIG. 8(A) - View of Battery (Power Pack) section with battery (power pack)
| and thread seal provision
```

- Repository notes: Section Title: Page 15; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-031

- Evidence ID: `EV-MISC-03-031`
- Source ID: `MISC-03`
- Page Number: 17
- Exact extracted text:

```text
—— rrr EE > = oe ee ee ee ee a ee
TT
-10-
FRAMES FOR
PAPER SEAL
PROVISION + @ yo —> INNER LATCHES
SEAL aS pee ea
ian EB INNER COMPARTMENT
PRINT ee Pe ere CLEAR if on COVER
FIG. 10 - View of inner compartment of Result section
29. Inthe Sallot section, two grey coloured buttons, namely, ‘Total’ & ‘Ballot’ as indicated
and an opening for Buzzer are available as shown in Fig. il.
ae Ses may a EEE — = OPENING FOR
FIG. 11 - View of Ballot Section of Control Unit :
```

- Repository notes: Section Title: 30. The rear side portion of the Control Unit has a compartment with a cover. This cover is; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-079

- Evidence ID: `EV-MISC-03-079`
- Source ID: `MISC-03`
- Page Number: 39
- Exact extracted text:

```text
| (a) Inserting the ballot paper.
(b) Masking the Candidates’ buttons, which are not required to be used.
(c) Setting the thumbwheel switch (as explained in Para 18 of Chapter-1).
(a) Sealing the unit,
2 = PROVISION FOR THREAD SEAL
eS = LATCHES TO BE PRESSED IN
FIG. 14 - View of Latches
1 — —- —_ .
```

- Repository notes: Section Title: 1. Before supplying the EVMs to the Presiding Officers for use at polling stations, the machines; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-081

- Evidence ID: `EV-MISC-03-081`
- Source ID: `MISC-03`
- Page Number: 40
- Exact extracted text:

```text
Hates sey FOR oe ee eC |
THREADED SEALING epee = os 2
OF BALLOT PAPER ees SE ee eu a
RELEASE LATCH OF = eS :
BALLOT PAPER a ae
FIG. 15 - Inside view of Top Cover |
PROVISION FOR 2
es ee THREAD SEAL |
pee RUA CL REE GES RELEASE LATCHES
SCREEN © ee ee OF BALLOT PATER
eRe ere ieee | ee,
[
FIG. 16 - View of Upper Side of Top Cover
FIXING OF BALLOT PAPER
```

- Repository notes: Section Title: 5. ‘Place the ballot paper in the space provided for the purpose on the upper side of the top; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-083

- Evidence ID: `EV-MISC-03-083`
- Source ID: `MISC-03`
- Page Number: 41
- Exact extracted text:

```text
6. After the ballot paper is firmly fixed and the ballot paper screen is pressed fit on the upper
side of the top cover, the screen is to be sealed on the inner side of the top cover. This
is done by passing the thread through the two holes on the screen specially provided for
the purpose (Fig. 15) and by putting the thread seal on the prescribed address tag
showing the particulars of the election with the seal of the Returning Officer.
```

- Repository notes: Section Title: 6. After the ballot paper is firmly fixed and the ballot paper screen is pressed fit on the upper; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-087

- Evidence ID: `EV-MISC-03-087`
- Source ID: `MISC-03`
- Page Number: 43
- Exact extracted text:

```text
a ee ————— ee eee
-36-
BATTERY (POWER PACK) INST. ‘ALLATION IN BALLOT UNIT
9. Open the door of the Battery (power pack) section at the bottom of the Ballot Unit by
pressing slightly the latch provided on the bottom side. Install the Battery (power pack)
specially supplied by mating the socket of the Battery (power pack) to the plug. Ensure
that the Battery (power pack) is pressed tight (Fig. 20). The battery (power packs) have
to be installed only in the 5'*and 9" Ballot Units.
| fini’
FIG. 20 - Installing the battery (power pack) in Ballot Unit
SEALING OF BALLOT UNIT
10. Close the Ballot Unit by bringing the top cover pack to its original position. Pass the two
threads, through the holes al the top and bottom provided for the purpose and seal each
thread with the Returning Officer's seal.
```

- Repository notes: Section Title: NOTE: While sealing take care that direct flame does not come in contact; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-088

- Evidence ID: `EV-MISC-03-088`
- Source ID: `MISC-03`
- Page Number: 43
- Exact extracted text:

```text
NOTE: While sealing take care that direct flame does not come in contact
with the Ballot Unit and the molten wax does not fall on any part
of the machine.
| CONTROL UNIT
11. The Control Unit is to be prepared by the Returning Officer by :
(a) Installing the Battery (Power Pack)
(b) Sealing the Battery (Power Pack) section
(c) Setting the number of contesting candidates/posts/polling station/ward number
(d) Sealing the Candidate Set section
```

- Repository notes: Section Title: NOTE: While sealing take care that direct flame does not come in contact; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-089

- Evidence ID: `EV-MISC-03-089`
- Source ID: `MISC-03`
- Page Number: 44
- Exact extracted text:

```text
= 37 =
BATTERY (POWER PACK) INSTALLATION IN CONTROL UNIT
12. Open the outer door of the Candidate Set section by pressing slightly the latch provided
on the left side. Install the Battery (power pack) specially supplied by mating the socket
of the Battery (power pack) to the plug. Ensure that the Battery (power pack) is pressed
tight (Fig. 20) and (Fig. (8A)). The status of the battery is displayed when the unit is
switched ‘ON’ and also on pressing the ‘Total’ button. The display sequence shows
H the state of the battery (Power Pack) in percentage.
| Change Battery (Power Pack)
12a. ‘CHANGE BAT TERY’ is displayed when the battery (power pack) strength is low. The
battery (power pack) strength is monitored for each ballot operation. When the voltage |
goes below the low, the message ‘CHANGE BATTERY’ is displayed after every vote
is registered in the machine. It is recommended that the battery (power pack) recommended
that the battery (power pack) be changed al the earliest.
```

- Repository notes: Section Title: Page 44; Topic: Hardware Description; Vote Recording / Counting; Manufacturing / Firmware; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-108

- Evidence ID: `EV-MISC-03-108`
- Source ID: `MISC-03`
- Page Number: 51
- Exact extracted text:

```text
come in contact with Control Unit and molten wax does not fall on any part of the
Control Unit.
SEALING THE CANDIDATE SET SECTION
15. Close the door of the Candidate Set section. Pass a thread through the holes provided on
the right side and seal with the seal of Returning Officer, Then close the Candidate Se
section. Pass a thread through the two holes provided on the right side and seal with th
seal of Returning Officer. While sealing, take care that direct flame does not come in
contact with the Control Unit and molten wax does not fall on any part of the Control Unit,
16. Put back the Ballot Unit and the Control Unit in their respective carrying cases. They
| ready for transportation to the Polling Station.
|
|
|
```

- Repository notes: Section Title: come in contact with Control Unit and molten wax does not fall on any part of the; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-125

- Evidence ID: `EV-MISC-03-125`
- Source ID: `MISC-03`
- Page Number: 60
- Exact extracted text:

```text
(a) Fixing of green paper seal and closing of inner compartment :
i
(i) |The Green paper seal has been printed specially by the Election Commission
of India on security paper serially numbered, as in the case of currency notes
at the India Security Press, Nasik. One paper seal has to be fixed in the two |
frames provided for the purpose on the inner side of the door of the inner |
compartment of the Result Section. In order that the seal is firmly fixed in the
frame and does not shift from its position, a thin cardboard padding may be
provided. The seal shoud be so fixed that its green surface shows through the
aperture from the outer side. After fixing the seals, the door of the inner
compartment should be closed in such a manner that the two open ends of
the paper seal project outwards from the sides of the inner compartment as
shown in Fig. 22. On the white surface of the paper seal so projecting outwards,
‘ the Presiding Officer sould affix his / her signature in full immediately below |
```

- Repository notes: Section Title: (a) Fixing of green paper seal and closing of inner compartment :; Topic: Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Manufacturing / Firmware; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-127

- Evidence ID: `EV-MISC-03-127`
- Source ID: `MISC-03`
- Page Number: 61
- Exact extracted text:

```text
———— ——————— ——————COOrrrrhcOOOOn COO EEE
-54-
a
ey : — OUTER
1°. Er COVER
lL =
aS - aa a GREEN PAPER
INNER DOOR
FIG. 22 - Fixing of green paper seal
(b) Closing of Result section :
i) | The outer cover of the Result section has to be pressed for closing this section.
Before pressing the outer cover, fold the open ends of the green paper seals
| neatly, in such a manner that no part of the paper seals protrudes from either
side of the cover. After pressing the outer cover, the Result section should be
```

- Repository notes: Section Title: sealed by passing a thread through the two holes provided for the purpose on; Topic: Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-140

- Evidence ID: `EV-MISC-03-140`
- Source ID: `MISC-03`
- Page Number: 66
- Exact extracted text:

```text
| before the commencement of poll, If the green paper seal is found not to be the same as
those which had been fixed by the Presiding Officer at the polling station before the
commencement of the poll or ifthey have been found to be tampered with, keep aside
the Control Unit and bring it to the counting supervisor’s notice, do not proceed to
ascertain the result of the votes recorded in that unit. The matter should be informed to
the Commission for its direction by RO/OBS.
```

- Repository notes: Section Title: | before the commencement of poll, If the green paper seal is found not to be the same as; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-141

- Evidence ID: `EV-MISC-03-141`
- Source ID: `MISC-03`
- Page Number: 66
- Exact extracted text:

```text
4, After checking that the green paper seal is intact, switch ‘ON’ the Control Unit by pushing
the power switch to ‘ON’ position. The ON lamp will then glow GREEN.
```

- Repository notes: Section Title: | before the commencement of poll, If the green paper seal is found not to be the same as; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-151

- Evidence ID: `EV-MISC-03-151`
- Source ID: `MISC-03`
- Page Number: 69
- Exact extracted text:

```text
9. Afterthe result has been noted, close the cover of Result section. Keseal it in the manner
explained in Para 11 (b) of Chapter-4 with the seal of the Returning Officer and the
candidates / their agents who are desirous of affixing their seals. |
```

- Repository notes: Section Title: After result operation, if CLOSE key or BALLOT key or PRINT + KESULT key or PRINT +; Topic: Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-152

- Evidence ID: `EV-MISC-03-152`
- Source ID: `MISC-03`
- Page Number: 69
- Exact extracted text:

```text
10. Remove the seal of the Battery (power pack) section and open its outer door. Remove the
battery (power pack). Close the outer door and reseal the Battery (power pack) section.
```

- Repository notes: Section Title: After result operation, if CLOSE key or BALLOT key or PRINT + KESULT key or PRINT +; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-153

- Evidence ID: `EV-MISC-03-153`
- Source ID: `MISC-03`
- Page Number: 69
- Exact extracted text:

```text
11. Remove the seal of the Candidate Set Section and open its outer door. Remove the power
pack from the Battery Section.
```

- Repository notes: Section Title: After result operation, if CLOSE key or BALLOT key or PRINT + KESULT key or PRINT +; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-161

- Evidence ID: `EV-MISC-03-161`
- Source ID: `MISC-03`
- Page Number: 70
- Exact extracted text:

```text
9. Seal the Candidate Set section
< and Battery section.
10. Put the unit in its carrying case.
```

- Repository notes: Section Title: 2. Insert the ballot paper properly under Ballot 2. Install new Battery (power pack).; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-163

- Evidence ID: `EV-MISC-03-163`
- Source ID: `MISC-03`
- Page Number: 71
- Exact extracted text:

```text
7. Clear the unit again and switch it ‘OFF’.
8. Fix duly signed security green paper seal ;
on the door of the compartment of
Result section.
9. Seal the inner compartment of the
Result section with thread.
10. Seal Result section and switch the unit
‘ON’.
eee
(b) During Poll
I. Press the ‘Total’ button and ensure that the total number of votes polled is zero.
2. Press the ‘Ballot’ button on the Control Unit on completion of identification of first ~
voter, application of indelible ink and obtaining his / her signature / thumb
; impression.
```

- Repository notes: Section Title: Page 71; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

## Source Inventory

### ECI-01

- Source ID: `ECI-01`
- Repository filename: `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Reference identifier: `ECI-01`
- Reference row: | ECI-01 | Manual on Electronic Voting Machine and VVPAT | `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf` | ECI, inferred from filename | TODO | TODO | Metadata not yet verified. |

### MISC-01

- Source ID: `MISC-01`
- Repository filename: `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Reference identifier: `MISC-01`
- Reference row: | MISC-01 | Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail | `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

### MISC-02

- Source ID: `MISC-02`
- Repository filename: `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf`
- Reference identifier: `MISC-02`
- Reference row: | MISC-02 | Electronic Voting Machine Mk IV Instruction Manual | `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

### MISC-03

- Source ID: `MISC-03`
- Repository filename: `sources/official/EVM Multipost.pdf`
- Reference identifier: `MISC-03`
- Reference row: | MISC-03 | EVM Multipost | `sources/official/EVM Multipost.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

## Relevant Source Extracts

- Official evidence excerpts already present in the repository are included above under `Official Evidence`.
- No separate repository source-excerpt file was identified for this claim.
- Original source reference: `ECI-01` -> `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Original source reference: `MISC-01` -> `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Original source reference: `MISC-02` -> `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf`
- Original source reference: `MISC-03` -> `sources/official/EVM Multipost.pdf`

## Cross References

Related claims:

- None explicitly identified in repository metadata.

Related findings:

- `HWA-001`
- `MEM-001`
- `VVPAT-001`

Related trust assumptions:

- None explicitly identified in repository metadata.

Related appendices:

- None explicitly identified in repository metadata.

Related report sections:

- Volume III: Hardware Architecture Assessment (line 739)
- Volume IV: Trust Model and Security Assumptions (line 1044)

## Repository Validation

Missing evidence:

- None.

Missing source IDs:

- None.

Missing report sections:

- None.

Placeholder references:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

OCR verification flags:

- `EV-MISC-02-004`
- `EV-MISC-02-025`
- `EV-MISC-02-027`
- `EV-MISC-02-028`
- `EV-MISC-02-031`
- `EV-MISC-02-032`
- `EV-MISC-02-034`
- `EV-MISC-02-035`
- `EV-MISC-02-070`
- `EV-MISC-02-071`
- `EV-MISC-02-072`
- `EV-MISC-02-074`
- `EV-MISC-02-075`
- `EV-MISC-02-078`
- `EV-MISC-02-079`
- `EV-MISC-02-080`
- `EV-MISC-02-094`
- `EV-MISC-02-096`
- `EV-MISC-02-100`
- `EV-MISC-02-106`
- `EV-MISC-02-107`
- `EV-MISC-02-111`
- `EV-MISC-02-112`
- `EV-MISC-02-123`
- `EV-MISC-02-129`
- `EV-MISC-02-130`
- `EV-MISC-02-135`
- `EV-MISC-02-136`
- `EV-MISC-02-141`
- `EV-MISC-02-143`
- `EV-MISC-03-005`
- `EV-MISC-03-025`
- `EV-MISC-03-026`
- `EV-MISC-03-028`
- `EV-MISC-03-031`
- `EV-MISC-03-079`
- `EV-MISC-03-081`
- `EV-MISC-03-083`
- `EV-MISC-03-087`
- `EV-MISC-03-088`
- `EV-MISC-03-089`
- `EV-MISC-03-108`
- `EV-MISC-03-125`
- `EV-MISC-03-127`
- `EV-MISC-03-140`
- `EV-MISC-03-141`
- `EV-MISC-03-151`
- `EV-MISC-03-152`
- `EV-MISC-03-153`
- `EV-MISC-03-161`
- `EV-MISC-03-163`

TODO markers:

- `ECI-01`
- `EV-ECI-01-270`
- `EV-ECI-01-309`
- `EV-MISC-02-034`
- `EV-MISC-02-096`
- `EV-MISC-02-130`
- `MISC-01`
- `MISC-02`
- `MISC-03`

## Reviewer Workspace

### Official Evidence Summary

The linked official evidence entries document the claim recorded for `CLM-019`.

- Official claim: Official procedures specify sealing controls for BU, CU, VVPAT, paper-roll, candidate-set, and result sections.
- Evidence IDs: `EV-ECI-01-014`, `EV-ECI-01-078`, `EV-ECI-01-132`, `EV-ECI-01-133`, `EV-ECI-01-134`, `EV-ECI-01-135`, `EV-ECI-01-136`, `EV-ECI-01-137`, `EV-ECI-01-168`, `EV-ECI-01-169`, `EV-ECI-01-173`, `EV-ECI-01-174`, `EV-ECI-01-176`, `EV-ECI-01-177`, `EV-ECI-01-178`, `EV-ECI-01-179`, `EV-ECI-01-180`, `EV-ECI-01-189`, `EV-ECI-01-197`, `EV-ECI-01-235`, `EV-ECI-01-265`, `EV-ECI-01-270`, `EV-ECI-01-271`, `EV-ECI-01-281`, `EV-ECI-01-291`, `EV-ECI-01-292`, `EV-ECI-01-307`, `EV-ECI-01-309`, `EV-ECI-01-323`, `EV-ECI-01-341`, `EV-ECI-01-353`, `EV-ECI-01-354`, `EV-ECI-01-355`, `EV-ECI-01-356`, `EV-ECI-01-385`, `EV-MISC-01-023`, `EV-MISC-01-024`, `EV-MISC-01-025`, `EV-MISC-01-026`, `EV-MISC-01-043`, `EV-MISC-01-076`, `EV-MISC-01-101`, `EV-MISC-01-102`, `EV-MISC-01-103`, `EV-MISC-01-104`, `EV-MISC-01-105`, `EV-MISC-01-123`, `EV-MISC-01-124`, `EV-MISC-02-004`, `EV-MISC-02-025`, `EV-MISC-02-027`, `EV-MISC-02-028`, `EV-MISC-02-031`, `EV-MISC-02-032`, `EV-MISC-02-034`, `EV-MISC-02-035`, `EV-MISC-02-070`, `EV-MISC-02-071`, `EV-MISC-02-072`, `EV-MISC-02-074`, `EV-MISC-02-075`, `EV-MISC-02-078`, `EV-MISC-02-079`, `EV-MISC-02-080`, `EV-MISC-02-094`, `EV-MISC-02-096`, `EV-MISC-02-100`, `EV-MISC-02-106`, `EV-MISC-02-107`, `EV-MISC-02-111`, `EV-MISC-02-112`, `EV-MISC-02-123`, `EV-MISC-02-129`, `EV-MISC-02-130`, `EV-MISC-02-135`, `EV-MISC-02-136`, `EV-MISC-02-141`, `EV-MISC-02-143`, `EV-MISC-03-005`, `EV-MISC-03-025`, `EV-MISC-03-026`, `EV-MISC-03-028`, `EV-MISC-03-031`, `EV-MISC-03-079`, `EV-MISC-03-081`, `EV-MISC-03-083`, `EV-MISC-03-087`, `EV-MISC-03-088`, `EV-MISC-03-089`, `EV-MISC-03-108`, `EV-MISC-03-125`, `EV-MISC-03-127`, `EV-MISC-03-140`, `EV-MISC-03-141`, `EV-MISC-03-151`, `EV-MISC-03-152`, `EV-MISC-03-153`, `EV-MISC-03-161`, `EV-MISC-03-163`
- Source IDs: `ECI-01`, `MISC-01`, `MISC-02`, `MISC-03`
- Volumes referenced: Volume III, Volume IV

### Independent Technical Evidence

No independent technical evidence is integrated in this compact reviewer section for this claim. The evaluation is limited to the cited repository evidence and the completed reviewer finding supplied for integration.

### Technical Analysis

No additional technical analysis is added in this integration pass. The claim is treated within the descriptive or procedural scope stated in the claim traceability matrix.

### Assurance Assessment

Supported within the stated claim scope. The assurance distinction remains limited: the repository records official documentation and procedural descriptions, but this integration does not independently verify implementation effectiveness, deployment completeness, operational compliance, or resistance to all tampering scenarios.

### Evidence Gaps

No claim-specific evidence gaps were supplied for this compact evaluation beyond the repository validation flags already present in this package, including placeholder references, OCR verification flags, and TODO markers where listed.

### Auditor Questions

No claim-specific auditor questions were supplied for this compact evaluation.

### Preliminary Finding

**Status: Supported**

**Rationale:** The repository evidence package contains official-document evidence for the claim as worded in the claim traceability matrix. This finding supports the presence and traceability of the official claim within the cited source material. It does not convert documented procedure into demonstrated implementation, official assertion into independent verification, architecture into deployment assurance, OTP firmware into firmware authenticity, or procedural controls into proof that tampering is impossible.

### References

Repository references used by this review package:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

Supporting evidence entries:

- `EV-ECI-01-014`
- `EV-ECI-01-078`
- `EV-ECI-01-132`
- `EV-ECI-01-133`
- `EV-ECI-01-134`
- `EV-ECI-01-135`
- `EV-ECI-01-136`
- `EV-ECI-01-137`
- `EV-ECI-01-168`
- `EV-ECI-01-169`
- `EV-ECI-01-173`
- `EV-ECI-01-174`
- `EV-ECI-01-176`
- `EV-ECI-01-177`
- `EV-ECI-01-178`
- `EV-ECI-01-179`
- `EV-ECI-01-180`
- `EV-ECI-01-189`
- `EV-ECI-01-197`
- `EV-ECI-01-235`
- `EV-ECI-01-265`
- `EV-ECI-01-270`
- `EV-ECI-01-271`
- `EV-ECI-01-281`
- `EV-ECI-01-291`
- `EV-ECI-01-292`
- `EV-ECI-01-307`
- `EV-ECI-01-309`
- `EV-ECI-01-323`
- `EV-ECI-01-341`
- `EV-ECI-01-353`
- `EV-ECI-01-354`
- `EV-ECI-01-355`
- `EV-ECI-01-356`
- `EV-ECI-01-385`
- `EV-MISC-01-023`
- `EV-MISC-01-024`
- `EV-MISC-01-025`
- `EV-MISC-01-026`
- `EV-MISC-01-043`
- `EV-MISC-01-076`
- `EV-MISC-01-101`
- `EV-MISC-01-102`
- `EV-MISC-01-103`
- `EV-MISC-01-104`
- `EV-MISC-01-105`
- `EV-MISC-01-123`
- `EV-MISC-01-124`
- `EV-MISC-02-004`
- `EV-MISC-02-025`
- `EV-MISC-02-027`
- `EV-MISC-02-028`
- `EV-MISC-02-031`
- `EV-MISC-02-032`
- `EV-MISC-02-034`
- `EV-MISC-02-035`
- `EV-MISC-02-070`
- `EV-MISC-02-071`
- `EV-MISC-02-072`
- `EV-MISC-02-074`
- `EV-MISC-02-075`
- `EV-MISC-02-078`
- `EV-MISC-02-079`
- `EV-MISC-02-080`
- `EV-MISC-02-094`
- `EV-MISC-02-096`
- `EV-MISC-02-100`
- `EV-MISC-02-106`
- `EV-MISC-02-107`
- `EV-MISC-02-111`
- `EV-MISC-02-112`
- `EV-MISC-02-123`
- `EV-MISC-02-129`
- `EV-MISC-02-130`
- `EV-MISC-02-135`
- `EV-MISC-02-136`
- `EV-MISC-02-141`
- `EV-MISC-02-143`
- `EV-MISC-03-005`
- `EV-MISC-03-025`
- `EV-MISC-03-026`
- `EV-MISC-03-028`
- `EV-MISC-03-031`
- `EV-MISC-03-079`
- `EV-MISC-03-081`
- `EV-MISC-03-083`
- `EV-MISC-03-087`
- `EV-MISC-03-088`
- `EV-MISC-03-089`
- `EV-MISC-03-108`
- `EV-MISC-03-125`
- `EV-MISC-03-127`
- `EV-MISC-03-140`
- `EV-MISC-03-141`
- `EV-MISC-03-151`
- `EV-MISC-03-152`
- `EV-MISC-03-153`
- `EV-MISC-03-161`
- `EV-MISC-03-163`

Related report volumes: Volume III, Volume IV

Related findings recorded in repository metadata: `HWA-001`, `MEM-001`, `VVPAT-001`

Related trust assumptions recorded in repository metadata: None identified in repository metadata.

### Editorial Notes

Compact reviewer integration form used for this descriptive or procedural claim. No technical reassessment, claim split, or evidence reinterpretation was performed in this integration pass.

---

# CLM-020 Review Package

## Claim Information

Claim ID: CLM-020

Claim Title: Official procedures specify VVPAT handling requirements, including paper roll, printer/slip, battery, light, knob, and error conditions.

Official Claim: Official procedures specify VVPAT handling requirements, including paper roll, printer/slip, battery, light, knob, and error conditions.

Current CTM Status: Not Yet Evaluated

Volumes Referenced: Volume III, Volume V

## Traceability

Evidence IDs:

- `EV-ECI-01-005`
- `EV-ECI-01-050`
- `EV-ECI-01-138`
- `EV-ECI-01-159`
- `EV-ECI-01-164`
- `EV-ECI-01-175`
- `EV-ECI-01-181`
- `EV-ECI-01-182`
- `EV-ECI-01-183`
- `EV-ECI-01-185`
- `EV-ECI-01-186`
- `EV-ECI-01-206`
- `EV-ECI-01-219`
- `EV-ECI-01-222`
- `EV-ECI-01-223`
- `EV-ECI-01-224`
- `EV-ECI-01-225`
- `EV-ECI-01-236`
- `EV-ECI-01-237`
- `EV-ECI-01-249`
- `EV-ECI-01-264`
- `EV-ECI-01-268`
- `EV-ECI-01-273`
- `EV-ECI-01-274`
- `EV-ECI-01-280`
- `EV-ECI-01-293`
- `EV-ECI-01-343`
- `EV-ECI-01-352`
- `EV-ECI-01-366`
- `EV-ECI-01-382`
- `EV-MISC-01-112`
- `EV-MISC-01-113`
- `EV-MISC-01-114`
- `EV-MISC-01-121`
- `EV-MISC-01-128`
- `EV-MISC-01-136`
- `EV-MISC-01-139`
- `EV-MISC-03-003`
- `EV-MISC-03-072`
- `EV-MISC-03-073`
- `EV-MISC-03-074`

Source IDs:

- `ECI-01`
- `MISC-01`
- `MISC-03`

Related Findings:

- `COM-001`
- `HWA-001`
- `MEM-001`
- `VVPAT-001`

Related Trust Assumptions:

- None explicitly identified in repository metadata.

## Official Evidence

### EV-ECI-01-005

- Evidence ID: `EV-ECI-01-005`
- Source ID: `ECI-01`
- Page Number: 6
- Exact extracted text:

```text
6 Annexure-6 Mock Poll certification during FLC of VVPATs 107
7 Annexure-7 Mock Poll Random Selections During FLC of EVMs 108
8 Annexure-8 Mock Poll by Representatives of Political Parties during FLC of
EVMs
9 Annexure-9 Sealing of Control Unit of EVMs using Pink Paper Seal 110
10 Annexure-10 Certificate on arrangement for FLC by DEO 111
11 Annexure-11 Certificate on Completion of FLC process 112
12 Annexure-12 How to cast your vote 113
13 Annexure-13 Brochure for Presiding Officer 114-119
14 Annexure-14 Observer’s Report on arrangement at strong room 120-121
15 Annexure-15 Observer’s Report on arrangement at Counting Centre 122
16 Annexure-16 Register for Preparation of EVMs 123
17 Annexure-17 Certification of EVMs by BEL / ECIL 124-125
18 Annexure-18 Installation of Paper Roll in VVPAT 126
```

- Repository notes: Section Title: 6 Annexure-6 Mock Poll certification during FLC of VVPATs 107; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Manufacturing / Firmware; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-050

- Evidence ID: `EV-ECI-01-050`
- Source ID: `ECI-01`
- Page Number: 22
- Exact extracted text:

```text
• Do not repeatedly switch ON and OFF the VVPAT as it will deplete the battery as well as
paper roll.
• Switch OFF the CU when connecting or disconnecting the EVMs/VVPATs and do not pull
the cable for disconnecting.
NOTE:
 In Assembly Constituencies having 100 or more polling stations, it shall be mandatory for
the DEO to ensure that atleast 5% of the EVMs and VVPATs taken out for training and
awareness purpose are re-introduced as Poll-day Reserve after de novo FLC, randomization,
candidate setting etc. are carried out as per the extant instructions of the Commission. For
ACs having less than 100 polling stations, the number of training/awareness EVMs and
VVPATs to be re-introduced in the poll-day Reserve pool may be decided by the DEO as
per the specific local requirement. In any case, effort must be made to ensure maximum
machines from the training/awareness lot are re-introduced as Poll-day Reserve to optimize
the utilization of machines for polls and the list of all such EVMs and VVPATs be shared
```

- Repository notes: Section Title: • Do not repeatedly switch ON and OFF the VVPAT as it will deplete the battery as well as; Topic: VVPAT; Hardware Description; Testing / Preparation; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-138

- Evidence ID: `EV-ECI-01-138`
- Source ID: `ECI-01`
- Page Number: 37
- Exact extracted text:

```text
a) Connect a new battery power pack to the VVPAT unit and shut the door of the battery
compartment. Do not seal the battery compartment as the power pack can be replaced in
case of low battery.
b) Install a fresh paper roll in the printer unit as per the procedure mentioned in the user manual
(Annexure-18)
```

- Repository notes: Section Title: (c) Sealing of plastic cabinet of BU with pink paper seal; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Communication; Related Findings: HWA-001, COM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-159

- Evidence ID: `EV-ECI-01-159`
- Source ID: `ECI-01`
- Page Number: 44
- Exact extracted text:

```text
iii. Place the Voting Compartment in such a way that sufficient light is available inside the voting
compartment, no direct lighting is placed over or in front of the voting compartment.
```

- Repository notes: Section Title: While placing the EVM in the voting compartment, ensure that the secrecy of voting is not; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-164

- Evidence ID: `EV-ECI-01-164`
- Source ID: `ECI-01`
- Page Number: 46
- Exact extracted text:

```text
the voter is able to understand. This shall be done outside the voting compartment only in the
presence of polling agents.
b) Ensure inspection of BU in the presence of polling agents from time to time when there is
no voter inside the voting compartment.
c) All the CUs/BUs/VVPATs allotted to Polling Stations as well as the reserve machines shall
be kept in the strong room in the presence of candidates/agents.
d) Enquire all the complaint about the conduct of the polling staff at the polling station. The
Observers are being instructed to take serious note of such complaints and conduct or cause
enquiry into such allegations and submit reports to the Commission.
e) If any voter alleges about the wrong printing of particulars of a candidate and/or symbol
of that candidate on VVPAT paper slip printed by the printer on pressing of concerned
blue (candidate) button on the Balloting Unit to which the printer is connected, provide him
a ‘Form of Declaration’ (Annexure-23) and take action in accordance with rule 49MA of the
Conduct of Elections Rules 1961.
```

- Repository notes: Section Title: 11.3. RESPONSIBILITIES OF DEO & PRESIDING OFFICER ON POLL DAY; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-175

- Evidence ID: `EV-ECI-01-175`
- Source ID: `ECI-01`
- Page Number: 50
- Exact extracted text:

```text
After the mock poll, Presiding Officer removes all the printed paper (ballot) slips from the
drop box in the VVPAT unit, stamps the printed paper slips of the mock poll on their back
side with rubber stamp having inscription “MOCK POLL SLIP’ before keeping and sealing
these printed paper slips in the thick black envelope supplied for the purpose. The envelope
is sealed with the seal of the PO.
```

- Repository notes: Section Title: After the mock poll, Presiding Officer removes all the printed paper (ballot) slips from the; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-181

- Evidence ID: `EV-ECI-01-181`
- Source ID: `ECI-01`
- Page Number: 52
- Exact extracted text:

```text
Thereafter, seal the drop box with the thread and Address Tag before actual poll starts.
B. Sealing of carrying case of EVM and VVPAT after poll
```

- Repository notes: Section Title: (v) Sealing of drop box of VVPAT with thread using Address Tag; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-182

- Evidence ID: `EV-ECI-01-182`
- Source ID: `ECI-01`
- Page Number: 52
- Exact extracted text:

```text
• After completion of poll, keep BU, CU and VVPA in the respective carrying case and seal
these carrying cases by passing a thread through holes provided using Address Tags showing
the particulars of the election with the seal of the Presiding Officer.
NOTE : All seals used on the poll day for sealing of EVMs & VVPATs shall be signed by the Presiding
officer and polling agents.
11.10. HANDLING CONTINGENCIES DURING POLL
11.10.1 REPLACEMENT OF UNITS DURING ACTUAL POLLS
(Switch OFF CU before any sort of replacement)
1. If CU or the BU does not work properly. Replace full set (BU + CU + VVPAT). When full set
is replaced then conduct Mock Poll by casting one vote to each contesting candidate including
NOTA.
2. If CU shows “Low Battery” for VVPAT, then replace power pack of VVPAT
3. If VVPAT does not work properly, replace VVPAT only. In this case No mock-poll is
required to be under taken.
```

- Repository notes: Section Title: (v) Sealing of drop box of VVPAT with thread using Address Tag; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-183

- Evidence ID: `EV-ECI-01-183`
- Source ID: `ECI-01`
- Page Number: 52
- Exact extracted text:

```text
4. Replacement of Power Pack of the Control Unit : In case the Power Pack of CU does not
function properly or show low Battery replace Power Pack of CU. For this purpose Presiding
Officer shall replace the Power Pack of CU in presence of polling agents and Sector Officer
```

- Repository notes: Section Title: (v) Sealing of drop box of VVPAT with thread using Address Tag; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-185

- Evidence ID: `EV-ECI-01-185`
- Source ID: `ECI-01`
- Page Number: 53
- Exact extracted text:

```text
d. The Total number of votes cast before the occurrence.
ii. The last voter is allowed to cast his vote after the replacement of VVPAT.
In case of contingencies, the Presiding Officers may also refer to Annexure-22 for solutions.
11.10.2. WRONG PRINTING COMPLAINT
1. If any voter alleges about the wrong printing of particulars of a candidate and/or symbol
of that candidate on VVPAT paper slip printed by the printer on pressing of concerned
blue (candidate) button on the Balloting Unit to which the printer is connected, the Presiding
Officer of the polling station should provide her a ‘Form of Declaration’ (Annexure-23)
to lodge a complaint and follow the procedure prescribed under rule 49MA, which reads as
under:
• “49MA. Procedure in case of complaint about particulars printed on paper slip-
Where printer for paper trail is used, if an elector after having recorded his vote under rule
49M alleges that the paper slip generated by the printer has shown the name or symbol of a
candidate other than the one he voted for, obtain a written declaration from the elector as to
```

- Repository notes: Section Title: and again seal the Battery Section of CU with Address Tag and obtain their signatures :; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-186

- Evidence ID: `EV-ECI-01-186`
- Source ID: `ECI-01`
- Page Number: 53
- Exact extracted text:

```text
the allegation, after warning the elector about the consequence of making a false declaration.
• If the elector gives the written declaration referred to in sub-rule (1) - make a second
entry related to that elector in Form 17A, and permit the elector to record a test vote in the
voting machine in her presence and in the presence of the candidates or polling agents who
may be present in the polling station, and observe the paper slip generated by the printer.
• If the allegation is found true - report the facts immediately to the RO to stop further
recording of votes in that voting machine and act as per the direction that may be given by
the RO.
```

- Repository notes: Section Title: and again seal the Battery Section of CU with Address Tag and obtain their signatures :; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-206

- Evidence ID: `EV-ECI-01-206`
- Source ID: `ECI-01`
- Page Number: 60
- Exact extracted text:

```text
ii. If the winning margin is equal to or less than total votes polled in these polling stations,
count the respective VVPAT paper slips only and discard the Control Units.
iii. Even in cases where VVPAT paper slips pertaining to mock poll have not been taken out
from the drop box of the VVPAT, count the VVPAT slips deducting the candidate wise
votes from mock poll certificate to arrive at correct count of candidate wise votes polled.
B. For Lok Sabha Elections:
i. For all the polling stations where EVM and VVPAT has been kept aside, count the respective
VVPAT paper slips only and discard the Control Units.
ii. Even in cases where VVPAT paper slips pertaining mock poll have not been taken out from
the drop box of the VVPAT, still count the VVPAT Slips deducting the candidate wise votes
from mock poll certificate to arrive at correct count of candidate wise votes polled.
iii. For both (A) and (B), add the VVPAT slip count result of all these polling stations to the
candidate-wise tally and compile the final result.
14.5.3. Since, in the aforesaid cases the Control Units(s) to be discarded/not used for counting of
```

- Repository notes: Section Title: c) During the round-wise counting of EVMs, if there is any case in which the total; Topic: VVPAT; Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-219

- Evidence ID: `EV-ECI-01-219`
- Source ID: `ECI-01`
- Page Number: 64
- Exact extracted text:

```text
If the RO decides to count the printed paper slips of any polling station(s) on an appeal for
recounting of any polling station(s), the following procedures to be strictly followed:
Step-1:
a) For keeping VVPAT Paper Slips taken out from the Drop Box of the VVPAT, a sufficiently
```

- Repository notes: Section Title: If the RO decides to count the printed paper slips of any polling station(s) on an appeal for; Topic: VVPAT; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-222

- Evidence ID: `EV-ECI-01-222`
- Source ID: `ECI-01`
- Page Number: 65
- Exact extracted text:

```text
Result sheet by combining all results of that particular polling station and attach the same
to Form-17C.
Before taking out the VVPAT Paper Slips from the drop box, cross check the address tag(s)
of the drop box to ascertain that the VVPAT pertains to the respective polling station.
i. Keep the VVPAT Paper Slips taken out from the Drop Box of the VVPAT first in
the container as per specification at Step 1(a).
```

- Repository notes: Section Title: iv. The symbol of each contesting candidate as per the Ballot Paper should be affixed; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-223

- Evidence ID: `EV-ECI-01-223`
- Source ID: `ECI-01`
- Page Number: 66
- Exact extracted text:

```text
ii. After taking out the VVPAT paper slips from Drop Box, the Counting Supervisor
must ensure that no VVPAT paper slip is left inside the VVPAT drop box and show
the empty drop box to the counting agents.
iii. In case a VVPAT unit was replaced, it may so happen that an uncut fully or partially
VVPAT paper slip is hanging and has not got cut and dropped in the drop box and
still connected to the paper roll. This uncut VVPAT paper slip should not be torn
and counted because the vote is not recorded electronically in the CU unless the
VVPAT paper slip is cut. In such an event, the last voter whose VVPAT paper slip
was not cut would have been given an opportunity to cast his vote after replacement
of VVPAT and the VVPAT paper slip of the vote cast by him will be in the next
VVPAT used in that polling station.
iv. The drop box of the VVPAT should also have VVPAT slips of self-test report.
These are easily identified, as they do not have either the name or the symbol of any
candidate. These self-test report slips are to be preserved along with the VVPAT
```

- Repository notes: Section Title: ii. After taking out the VVPAT paper slips from Drop Box, the Counting Supervisor; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-224

- Evidence ID: `EV-ECI-01-224`
- Source ID: `ECI-01`
- Page Number: 66
- Exact extracted text:

```text
paper slips as part of the record but they are not to be counted.
Step-4
a) Segregate the VVPAT paper slips one-by-one and put in respective pigeon holes after
showing each slip to the Counting Agents. The paper slips bearing self-tests report should
also be segregated and put in a separate pigeonhole provided for the purpose.
b) Prepare bundles of 25 VVPAT paper slips of respective candidates for counting purpose.
c) Counting staff should then count VVPAT Paper Slips.
d) Prepare result of the VVPAT paper slips count in the format as per Annexure-31 and
attach to Part-II of Form 17-C (Annexure-32).
e) Announce the result of the count of VVPAT paper slips in the counting hall and show it
to the counting agents.
f) As per Rule 56D (4) (b) of the Conduct of Elections Rules 1961, if there is any discrepancy
between EVM count and paper slip count, the paper slip count should prevail. Hence, if
there is discrepancy between the counts of votes displayed on the Control Unit and the
```

- Repository notes: Section Title: ii. After taking out the VVPAT paper slips from Drop Box, the Counting Supervisor; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-225

- Evidence ID: `EV-ECI-01-225`
- Source ID: `ECI-01`
- Page Number: 66
- Exact extracted text:

```text
count of printed-paper slips in respect of that Polling Station, amend the result sheet as
per the printed-paper slips count.
Step-5
a) After completion of counting of VVPAT paper slips, keep the bundles of all the VVPAT
Paper Slips back in the Drop Box of the respective VVPAT and seal the door of the Drop
Box using address tags.
b) Allow the candidate(s)/their agents to affix their signature with party abbreviation on the
Address Tags.
```

- Repository notes: Section Title: ii. After taking out the VVPAT paper slips from Drop Box, the Counting Supervisor; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-236

- Evidence ID: `EV-ECI-01-236`
- Source ID: `ECI-01`
- Page Number: 71
- Exact extracted text:

```text
CHAPTER - 15
DOs AND DONTs ON USE OF VVPAT
DOs DON’Ts
Ensure paper roll knob is locked (horizontal
position) before transportation.
In Polling Station, unlock the paper roll knob Don’t switch ON CU before VVPAT paper roll
(vertical position), before switching ON the CU. knob is in unlocked condition (vertical position).
Position BU and VVPAT in Voting Compartment.
Position CU on PO’s Table
Establish right connection by following the color Don’t allow direct light or high power
scheme. illumination over VVPAT.
Ensure the connectors are inserted Don’t remove cables without pressing the clips on
properly. the connectors.
Switch ‘ON’ CU, the Power-On Green LED on Don’t switch OFF CU unless all 7 slips are printed
```

- Repository notes: Section Title: CHAPTER - 15; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-237

- Evidence ID: `EV-ECI-01-237`
- Source ID: `ECI-01`
- Page Number: 71
- Exact extracted text:

```text
VVPAT glows and VVPAT prints all 7 slips. and cut.
Check for any “ERROR” message on C U. Don’t start polling in case of “PRINTER
Inform Sector Officer (SO) in case of any ERROR” message on CU.
“ERROR”.
Always switch OFF CU before making any Don’t operate the paper roll knob till the end of
connection or disconnection including change of the poll.
battery.
NOTE: In M3 VVPAT, VVPAT related messages
are displayed on the CU’s Display.
```

- Repository notes: Section Title: CHAPTER - 15; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-249

- Evidence ID: `EV-ECI-01-249`
- Source ID: `ECI-01`
- Page Number: 77
- Exact extracted text:

```text
Polling Parties
(Conduct of Poll)
• After receiving EVMs/VVPATs & election materials, polling parties move to their
designated polling stations under security
• Before actual poll, Mock-poll is conducted by Presiding Officer in the polling station in
the presence of polling agents of the contesting candidates.
• After Mock-poll, data of mock poll is cleared and Result section and drop box of VVPAT
are sealed with paper & thread seals.
• After completion of poll, EVMs/VVPATs are escorted back to strong room.
• Polled EVMs/VVPATs are stored under 24 X 7 security of Returning Officer.
```

- Repository notes: Section Title: Polling Parties; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Memory / Storage; Related Findings: HWA-001, MEM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-264

- Evidence ID: `EV-ECI-01-264`
- Source ID: `ECI-01`
- Page Number: 83
- Exact extracted text:

```text
a control unit and a balloting unit and shall be of such designs as may be approved by the
Election Commission.
Provided that a printer with a drop box of such design as may be approved by
the Election Commission may also be attached to a voting machine for printing a
paper trail of the vote, in such constituency or constituencies or parts thereof as the
Election Commission may direct.
49B. Preparation of voting machine by the returning Officer.—
(1) The balloting unit of the voting machine shall contain such particulars and in such language
or languages as the Election Commission may specify.
(2) The names of the candidates shall be arranged on the balloting unit in the same order in
which they appear in the list of the contesting candidates.
(3) If two or more candidates bear the same name, they shall be distinguished by the addition
of their occupation or residence or in some other manner.
(4) Subject to the foregoing provisions of this rule, the returning officer shall—
```

- Repository notes: Section Title: a control unit and a balloting unit and shall be of such designs as may be approved by the; Topic: VVPAT; Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-268

- Evidence ID: `EV-ECI-01-268`
- Source ID: `ECI-01`
- Page Number: 84
- Exact extracted text:

```text
to the polling agents and other persons present that no vote has been already recorded in the
voting machine and it bears the label referred to in sub-rule (1), and where the printer for
paper trail is used that the drop box of the printer is empty.
(3) A paper seal shall be used for securing the control unit of the voting machine, and the
```

- Repository notes: Section Title: (3) The returning officer shall provide at each polling station one voting machine and copies of; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Manufacturing / Firmware; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-273

- Evidence ID: `EV-ECI-01-273`
- Source ID: `ECI-01`
- Page Number: 86
- Exact extracted text:

```text
warning given by the presiding officer to observe the procedure laid down in sub-rule (3) of
the said rules, the presiding officer or a polling officer under the direction of the presiding
officer shall not allow such elector to vote.
(7) Where an elector is not allowed to vote under sub-rule (6), a remark to the effect that voting
procedure has been violated shall be made against the elector’s name in the register of voters
in Form 17A by the presiding officer under his signature.
49MA Procedure in case of complaint about particulars printed on paper slip-
(1) Where printer for paper trail is used, if an elector after having recorded his vote
under rule 49M alleges that the paper slip generated by the printer has shown the
name or symbol of a candidate other than the one he voted for, the presiding officer
shall obtain a written declaration from the elector as to the allegation, after warning
the elector about the consequence of making a false declaration.
(2) If the elector gives the written declaration referred to in sub-rule (1), the presiding
officer shall make a second entry related to that elector in Form 17A, and permit the
```

- Repository notes: Section Title: warning given by the presiding officer to observe the procedure laid down in sub-rule (3) of; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-274

- Evidence ID: `EV-ECI-01-274`
- Source ID: `ECI-01`
- Page Number: 86
- Exact extracted text:

```text
elector to record a test vote in the voting machine in his presence and in the presence
of the candidates or polling agents who may be present in the polling station, and
observe the paper slip generated by the printer.
(3) If the allegation is found true, the presiding officer shall report the facts immediately
to the returning officer, stop further recording of votes in that voting machine and act
as per the direction that may be given by the Returning Officer.
(4) If, however, the allegation is found to be false and the paper slip so generated under
```

- Repository notes: Section Title: warning given by the presiding officer to observe the procedure laid down in sub-rule (3) of; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-280

- Evidence ID: `EV-ECI-01-280`
- Source ID: `ECI-01`
- Page Number: 88
- Exact extracted text:

```text
the control unit to ensure that no further votes can be recorded and shall detach
the balloting unit from the control unit and from the printer, where printer is
also used, so however, that the paper slips contained in the drop box of the
printer shall remain intact.
(2) The control unit and the balloting unit and the printer, where it is used, shall
thereafter be sealed, and secured separately in such manner as the Election
Commission may direct and the seal used for securing them shall be so affixed that
it will not be possible to open the units without breaking the seals.
(3) The polling agents present at the polling station, who desire to affix their seals,
shall also be permitted to do so.
```

- Repository notes: Section Title: Provided that all electors present at the polling station before it is closed shall be; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-293

- Evidence ID: `EV-ECI-01-293`
- Source ID: `ECI-01`
- Page Number: 93
- Exact extracted text:

```text
election officer, chief electoral officer or the Election Commission on payment of a fee of
two rupees for each copy.]
94. Disposal of election papers.—
Subject to any direction to the contrary given by the Election Commission or by a competent
court or tribunal—
[(a) the packets of unused ballot papers shall be retained for a period of six months and shall
thereafter be destroyed in such manner as the Election Commission may direct;]
[(aa) the voting machines kept in the custody of the district election officer under sub-rule (1A)
of rule 92 shall be retained intact for such period as the Election Commission may direct and
shall not be used at any subsequent election without the previous approval of the Election
Commission;]
(b) the other packets referred to in sub-rule (1) of rule 93 shall be retained for a period of one
year and shall thereafter be destroyed:
[Provided that packets containing the counterfoils of used ballot papers and the printer
```

- Repository notes: Section Title: Page 93; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-343

- Evidence ID: `EV-ECI-01-343`
- Source ID: `ECI-01`
- Page Number: 126
- Exact extracted text:

```text
Annexure - 18
INSTALLATION OF PAPER ROLL IN VVPAT
a) Open the Paper Roll compartment by opening the side latches and by lifting the top cover.
Observe the Paper Roll Compartment which holds the Paper roll.
b) Remove “Spindle” from its position by pulling towards upward direction.
c) Insert “Spindle” into “Thermal Paper Roll”.
d) Place the “Thermal Paper Roll” with “Spindle” into its position (i.e Paper Roll
compartment) and press it towards down.
e) Insert “Thermal Paper Roll” edge into the “Guide -Paper Entry”. Ensure that the plain
paper should be on the top surface and the printed band should be on the lower Surface of
the Paper.
f) Move the paper into the slot by rotating the paper feed knob clock wise.
```

- Repository notes: Section Title: Page 126; Topic: VVPAT; Hardware Description; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-352

- Evidence ID: `EV-ECI-01-352`
- Source ID: `ECI-01`
- Page Number: 132
- Exact extracted text:

```text
Repeat the above information in same format, if number of candidates more than 16.
(c) ‘CLEAR’ button on the Control Unit has been pressed to clear mock poll data (Yes/No) If
Yes, then write the above sentence in ink.
……………………………………………………......……………………………………
(d) All paper slips taken out from VVPAT after mock poll (Yes/No)
(e) Empty VVPAT shown to all polling agents (Yes/No)
(f) Before actual poll ensure that no printed paper slip is in VVPAT Drop Box and shown to
polling agents (Yes/No)
(g) ‘TOTAL’ button on the Control Unit has been pressed to shown total vote ‘0’ to polling agents
(Yes/No)
```

- Repository notes: Section Title: 5. Mock poll details –; Topic: VVPAT; Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-366

- Evidence ID: `EV-ECI-01-366`
- Source ID: `ECI-01`
- Page Number: 137
- Exact extracted text:

```text
Annexure - 23
General/Bye-Election to………………………………………………………………
Sl. No. and Name of Parliamentary/Assembly Constituency……………………………
No. and Name of Polling Station………………………………………………………
FORM OF DECLARATION BY ELECTOR
UNDER RULE 49MA OF CONDUCT OF ELECTIONS RULES, 1961
1. I hereby solemnly declare and affirm under sub-rule (1) of Rule 49 MA of the Conduct of
ElectionsRules1961that the paper slip generated by the printer attached to the Balloting Unit
has shown the name and/or symbol of a candidate other than the candidate for whom I
voted by pressing the concerned blue button against the name and symbol of the candidate
of my choice on the Balloting Unit. I am ready to cast a test vote again to show that the
allegation made by me is true and bonafide.
2. I am aware of the penal provisions of Section 177 of the IPC that I shall be liable to
be punished with imprisonment for a term which may extend to six months, or with fine
```

- Repository notes: Section Title: Page 137; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-382

- Evidence ID: `EV-ECI-01-382`
- Source ID: `ECI-01`
- Page Number: 146
- Exact extracted text:

```text
FORM 17 C
[See rules 49S and 56C(2)]
PART I – ACCOUNT OF VOTES RECORDED
Election to House of the People/Legislative Assembly of the State/Union Territory
………….………………from…..................................................................constituency.
Number and Name of Polling Station: ……………………
Identification Number of voting Control Unit…………...
Machine used at the Polling Station: Balloting Unit………….
Printer (if used)…………
1. Total number of electors assigned to the Polling Station
2. Total number of voters as entered in the Register for Voters (Form17A)
3. Number of voters deciding not to record votes under rule49-O
4. Number of voters not allowed to vote under rule49M
5. Test votes recorded under rule 49MA (d) required to be deducted-
```

- Repository notes: Section Title: Page 146; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-112

- Evidence ID: `EV-MISC-01-112`
- Source ID: `MISC-01`
- Page Number: 76
- Exact extracted text:

```text
SEALING OF PAPER ROLL COMPARTMENT AT THE TIME OF
PREPARATION OF VVPAT
```

- Repository notes: Section Title: SEALING OF PAPER ROLL COMPARTMENT AT THE TIME OF; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Testing / Preparation; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-113

- Evidence ID: `EV-MISC-01-113`
- Source ID: `MISC-01`
- Page Number: 76
- Exact extracted text:

```text
After installation of paper roll in the paper roll compartment of VVPAT, seal the
latches of Paper Roll Compartment by passing a thread through holes provided
on the latches using Address Tag showing the particulars of the election with the
seal of the RO.
(Ensure Switching OFF of Control Unit before sealing of paper roll compartment)
```

- Repository notes: Section Title: SEALING OF PAPER ROLL COMPARTMENT AT THE TIME OF; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-114

- Evidence ID: `EV-MISC-01-114`
- Source ID: `MISC-01`
- Page Number: 76
- Exact extracted text:

```text
NOTE : All Seals used at the time of commissioning of EVMs & VVPATs shall be
signed by the Returning officers and candidates / their agents.
```

- Repository notes: Section Title: SEALING OF PAPER ROLL COMPARTMENT AT THE TIME OF; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Testing / Preparation; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-121

- Evidence ID: `EV-MISC-01-121`
- Source ID: `MISC-01`
- Page Number: 81
- Exact extracted text:

```text
6. Dispersal Day
 Opening of strong room & dispersal in presence of
candidates/their representatives
 Checking of seals, buttons, switch, ballot paper, power packs
etc to ensure correctness and pertaining to particular PS
 Switch on the CU only to check the battery status and then
switch it off
 Check that VVPAT knob is in horizontal position
 Not to connect CU, BU and VVPAT
 Replacement of particular BU, CU and VVPAT in case of non
defect or physical damage
```

- Repository notes: Section Title: Page 81; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Communication; Related Findings: HWA-001, COM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-128

- Evidence ID: `EV-MISC-01-128`
- Source ID: `MISC-01`
- Page Number: 89
- Exact extracted text:

```text
DON’T DO
MOCK POLL
• Don’t start mock poll, if one or no election agent is present. WAIT FOR 15 MINUTES.
• Don’t stop mock poll without casting at least 50 votes.
• Don’t start actual poll without clearing mock poll data from CU and without removing mock VVPAT slips from the
drop box of VVPAT.
• Don’t keep VVPAT mock slips unstamped.
• Don’t Switch OFF and Switch ON CU while mock poll is going on. Don’t disconnect and connect cables while
mock poll is going on.
ACTUAL POLL
• Don’t Switch OFF and Switch ON CU while actual poll is going on.
• Don’t disconnect and connect cables while actual poll is going on.
• Don’t conduct mock poll when only VVPAT or Power Pack of CU/VVPAT/BU is replaced.
CLOSE OF POLL
```

- Repository notes: Section Title: • Don’t press CLOSE button of CU before notified poll close time or completion of poll.; Topic: VVPAT; Hardware Description; Testing / Preparation; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-136

- Evidence ID: `EV-MISC-01-136`
- Source ID: `MISC-01`
- Page Number: 94
- Exact extracted text:

```text
 Not Locking the paper roll when transporting the VVPAT from one place to another
Dispersal
 Switching on the VVPAT at the time of dispersal causing machine to go into error mode.
```

- Repository notes: Section Title:  Not Locking the paper roll when transporting the VVPAT from one place to another; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-139

- Evidence ID: `EV-MISC-01-139`
- Source ID: `MISC-01`
- Page Number: 95
- Exact extracted text:

```text
 When setting up the EVMs and VVPATs in the polling station, the
VVPAT should be positioned so as to avoid direct light falling on it.
```

- Repository notes: Section Title:  Not pressing the CLOSE button of CU after mock-poll.; Topic: VVPAT; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-03-003

- Evidence ID: `EV-MISC-03-003`
- Source ID: `MISC-03`
- Page Number: 5
- Exact extracted text:

```text
ABBREVIATIONS
BEL: Bharat Electronics Lid.
BU Ballot Unit
cu 3 Control Unit
DI : Data Interface
ECcI: Election Commission of India
EVM: Electronic Voling Machine
PADU : Printer-Auxillary Display Unit
PDT : Polling Dale
PDY : Poll Day
PET: Poll End Time
PST : Poll Start Time
RTC: Real Time Clock
SEC : State Election Commission
```

- Repository notes: Section Title: Page 5; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Manufacturing / Firmware; Related Findings: HWA-001, VVPAT-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-072

- Evidence ID: `EV-MISC-03-072`
- Source ID: `MISC-03`
- Page Number: 38
- Exact extracted text:

```text
10. This button is used for printing the result data. A special gadget, PADU (Printer-Auxillary
Display Unit) is to be attached at Data Interface connector at rear side of CU for printing.
When the ‘Print’ button is pressed, the CU displays ‘PRINTING’. For printing result data,
the result has to be seen atleast once. |
```

- Repository notes: Section Title: 10. This button is used for printing the result data. A special gadget, PADU (Printer-Auxillary; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001, VVPAT-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-073

- Evidence ID: `EV-MISC-03-073`
- Source ID: `MISC-03`
- Page Number: 38
- Exact extracted text:

```text
11. Itis essential to note and fully comprehend the proper sequence in which the various
buttons of Control! Unit have to be operated. Such proper sequence is shown :
```

- Repository notes: Section Title: 10. This button is used for printing the result data. A special gadget, PADU (Printer-Auxillary; Topic: Hardware Description; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-074

- Evidence ID: `EV-MISC-03-074`
- Source ID: `MISC-03`
- Page Number: 38
- Exact extracted text:

```text
Note : Pressing of any button out of proper sequence may not produce the desired
effect or result of the Control Unit or the Ballot Unit.
```

- Repository notes: Section Title: 10. This button is used for printing the result data. A special gadget, PADU (Printer-Auxillary; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

## Source Inventory

### ECI-01

- Source ID: `ECI-01`
- Repository filename: `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Reference identifier: `ECI-01`
- Reference row: | ECI-01 | Manual on Electronic Voting Machine and VVPAT | `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf` | ECI, inferred from filename | TODO | TODO | Metadata not yet verified. |

### MISC-01

- Source ID: `MISC-01`
- Repository filename: `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Reference identifier: `MISC-01`
- Reference row: | MISC-01 | Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail | `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

### MISC-03

- Source ID: `MISC-03`
- Repository filename: `sources/official/EVM Multipost.pdf`
- Reference identifier: `MISC-03`
- Reference row: | MISC-03 | EVM Multipost | `sources/official/EVM Multipost.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

## Relevant Source Extracts

- Official evidence excerpts already present in the repository are included above under `Official Evidence`.
- No separate repository source-excerpt file was identified for this claim.
- Original source reference: `ECI-01` -> `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Original source reference: `MISC-01` -> `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Original source reference: `MISC-03` -> `sources/official/EVM Multipost.pdf`

## Cross References

Related claims:

- None explicitly identified in repository metadata.

Related findings:

- `COM-001`
- `HWA-001`
- `MEM-001`
- `VVPAT-001`

Related trust assumptions:

- None explicitly identified in repository metadata.

Related appendices:

- None explicitly identified in repository metadata.

Related report sections:

- Volume III: Hardware Architecture Assessment (line 739)
- Volume V: Digital Vote Recording Architecture (line 1378)

## Repository Validation

Missing evidence:

- None.

Missing source IDs:

- None.

Missing report sections:

- None.

Placeholder references:

- `ECI-01`
- `MISC-01`
- `MISC-03`

OCR verification flags:

- `EV-MISC-03-003`
- `EV-MISC-03-072`
- `EV-MISC-03-073`
- `EV-MISC-03-074`

TODO markers:

- `ECI-01`
- `EV-ECI-01-159`
- `MISC-01`
- `MISC-03`

## Reviewer Workspace

### Official Evidence Summary

The linked official evidence entries document the claim recorded for `CLM-020`.

- Official claim: Official procedures specify VVPAT handling requirements, including paper roll, printer/slip, battery, light, knob, and error conditions.
- Evidence IDs: `EV-ECI-01-005`, `EV-ECI-01-050`, `EV-ECI-01-138`, `EV-ECI-01-159`, `EV-ECI-01-164`, `EV-ECI-01-175`, `EV-ECI-01-181`, `EV-ECI-01-182`, `EV-ECI-01-183`, `EV-ECI-01-185`, `EV-ECI-01-186`, `EV-ECI-01-206`, `EV-ECI-01-219`, `EV-ECI-01-222`, `EV-ECI-01-223`, `EV-ECI-01-224`, `EV-ECI-01-225`, `EV-ECI-01-236`, `EV-ECI-01-237`, `EV-ECI-01-249`, `EV-ECI-01-264`, `EV-ECI-01-268`, `EV-ECI-01-273`, `EV-ECI-01-274`, `EV-ECI-01-280`, `EV-ECI-01-293`, `EV-ECI-01-343`, `EV-ECI-01-352`, `EV-ECI-01-366`, `EV-ECI-01-382`, `EV-MISC-01-112`, `EV-MISC-01-113`, `EV-MISC-01-114`, `EV-MISC-01-121`, `EV-MISC-01-128`, `EV-MISC-01-136`, `EV-MISC-01-139`, `EV-MISC-03-003`, `EV-MISC-03-072`, `EV-MISC-03-073`, `EV-MISC-03-074`
- Source IDs: `ECI-01`, `MISC-01`, `MISC-03`
- Volumes referenced: Volume III, Volume V

### Independent Technical Evidence

No independent technical evidence is integrated in this compact reviewer section for this claim. The evaluation is limited to the cited repository evidence and the completed reviewer finding supplied for integration.

### Technical Analysis

No additional technical analysis is added in this integration pass. The claim is treated within the descriptive or procedural scope stated in the claim traceability matrix.

### Assurance Assessment

Supported within the stated claim scope. The assurance distinction remains limited: the repository records official documentation and procedural descriptions, but this integration does not independently verify implementation effectiveness, deployment completeness, operational compliance, or resistance to all tampering scenarios.

### Evidence Gaps

No claim-specific evidence gaps were supplied for this compact evaluation beyond the repository validation flags already present in this package, including placeholder references, OCR verification flags, and TODO markers where listed.

### Auditor Questions

No claim-specific auditor questions were supplied for this compact evaluation.

### Preliminary Finding

**Status: Supported**

**Rationale:** The repository evidence package contains official-document evidence for the claim as worded in the claim traceability matrix. This finding supports the presence and traceability of the official claim within the cited source material. It does not convert documented procedure into demonstrated implementation, official assertion into independent verification, architecture into deployment assurance, OTP firmware into firmware authenticity, or procedural controls into proof that tampering is impossible.

### References

Repository references used by this review package:

- `ECI-01`
- `MISC-01`
- `MISC-03`

Supporting evidence entries:

- `EV-ECI-01-005`
- `EV-ECI-01-050`
- `EV-ECI-01-138`
- `EV-ECI-01-159`
- `EV-ECI-01-164`
- `EV-ECI-01-175`
- `EV-ECI-01-181`
- `EV-ECI-01-182`
- `EV-ECI-01-183`
- `EV-ECI-01-185`
- `EV-ECI-01-186`
- `EV-ECI-01-206`
- `EV-ECI-01-219`
- `EV-ECI-01-222`
- `EV-ECI-01-223`
- `EV-ECI-01-224`
- `EV-ECI-01-225`
- `EV-ECI-01-236`
- `EV-ECI-01-237`
- `EV-ECI-01-249`
- `EV-ECI-01-264`
- `EV-ECI-01-268`
- `EV-ECI-01-273`
- `EV-ECI-01-274`
- `EV-ECI-01-280`
- `EV-ECI-01-293`
- `EV-ECI-01-343`
- `EV-ECI-01-352`
- `EV-ECI-01-366`
- `EV-ECI-01-382`
- `EV-MISC-01-112`
- `EV-MISC-01-113`
- `EV-MISC-01-114`
- `EV-MISC-01-121`
- `EV-MISC-01-128`
- `EV-MISC-01-136`
- `EV-MISC-01-139`
- `EV-MISC-03-003`
- `EV-MISC-03-072`
- `EV-MISC-03-073`
- `EV-MISC-03-074`

Related report volumes: Volume III, Volume V

Related findings recorded in repository metadata: `COM-001`, `HWA-001`, `MEM-001`, `VVPAT-001`

Related trust assumptions recorded in repository metadata: None identified in repository metadata.

### Editorial Notes

Compact reviewer integration form used for this descriptive or procedural claim. No technical reassessment, claim split, or evidence reinterpretation was performed in this integration pass.

---

# CLM-021 Review Package

## Claim Information

Claim ID: CLM-021

Claim Title: Official procedures and manuals describe interconnection, cable, link, display, and component-communication behavior.

Official Claim: Official procedures and manuals describe interconnection, cable, link, display, and component-communication behavior.

Current CTM Status: Not Yet Evaluated

Volumes Referenced: Volume II, Volume V

## Traceability

Evidence IDs:

- `EV-ECI-01-011`
- `EV-ECI-01-021`
- `EV-ECI-01-045`
- `EV-ECI-01-158`
- `EV-ECI-01-188`
- `EV-ECI-01-261`
- `EV-ECI-01-279`
- `EV-ECI-01-283`
- `EV-ECI-01-308`
- `EV-ECI-01-331`
- `EV-ECI-01-361`
- `EV-MISC-01-049`
- `EV-MISC-01-068`
- `EV-MISC-01-075`
- `EV-MISC-01-127`
- `EV-MISC-01-129`
- `EV-MISC-02-019`
- `EV-MISC-02-020`
- `EV-MISC-02-022`
- `EV-MISC-02-026`
- `EV-MISC-02-037`
- `EV-MISC-02-083`
- `EV-MISC-02-090`
- `EV-MISC-02-113`
- `EV-MISC-02-117`
- `EV-MISC-02-139`
- `EV-MISC-02-142`
- `EV-MISC-02-156`
- `EV-MISC-02-159`
- `EV-MISC-02-160`
- `EV-MISC-03-010`
- `EV-MISC-03-016`
- `EV-MISC-03-017`
- `EV-MISC-03-018`
- `EV-MISC-03-019`
- `EV-MISC-03-024`
- `EV-MISC-03-032`
- `EV-MISC-03-037`
- `EV-MISC-03-044`
- `EV-MISC-03-045`
- `EV-MISC-03-051`
- `EV-MISC-03-057`
- `EV-MISC-03-061`
- `EV-MISC-03-091`
- `EV-MISC-03-092`
- `EV-MISC-03-093`
- `EV-MISC-03-107`
- `EV-MISC-03-109`
- `EV-MISC-03-110`
- `EV-MISC-03-111`
- `EV-MISC-03-124`
- `EV-MISC-03-128`
- `EV-MISC-03-129`
- `EV-MISC-03-147`
- `EV-MISC-03-148`
- `EV-MISC-03-160`
- `EV-MISC-03-162`
- `EV-MISC-03-174`
- `EV-MISC-03-181`
- `EV-MISC-03-182`

Source IDs:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

Related Findings:

- `COM-001`
- `HWA-001`
- `MEM-001`
- `VVPAT-001`

Related Trust Assumptions:

- None explicitly identified in repository metadata.

## Official Evidence

### EV-ECI-01-011

- Evidence ID: `EV-ECI-01-011`
- Source ID: `ECI-01`
- Page Number: 8
- Exact extracted text:

```text
STORAGE OF EVMs & VVPATs AND OPENING OF EVM WAREHOUSE
& MOVEMENT OF EVMs & VVPATs – DURING NON-ELECTION
PERIOD AND DURING EMERGENCY
Physical Aspects of the Warehouse:
• Only (1) entry/exit point
• Seal all other doors/windows of the warehouse using brick-masonry or concrete.
• Install Main switch outside the warehouse/strong room and disconnect electricity after
sealing.
• Free from dampness, pests, rodents etc.
• Free from flood/water logging risk/cracks/leakage/broken window etc.
• Provide exhaust fan on the front side at the highest feasible point for air-circulation and
install strong iron grill at the vent/passage.
• No other material whether election related or not (except the documents / materials
prescribed by the Commission to be kept with the polled EVMs/VVPATs) to be kept with
```

- Repository notes: Section Title: CHAPTER - 1; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Communication; Memory / Storage; Related Findings: HWA-001, COM-001, MEM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-021

- Evidence ID: `EV-ECI-01-021`
- Source ID: `ECI-01`
- Page Number: 12
- Exact extracted text:

```text
e. No entrance of engineers, technicians or other technical staff except authorised engineers/
technical staff of BEL and ECIL to the FLC Hall.
f. Deployment of sufficient unskilled labour by the DEO for cleaning, unpacking and packing
of EVMs and VVPATs in consultation with the manufacturers.
2.6 Work to be done during FLC:
a) Cleaning of machines which includes removal of address tags, ballot papers, cleaning of
superscriptions of BU & CU, clearing of earlier poll data, dusting of BU & CU etc. in the
secured place under supervision of FLC In-charge and engineers.
b) Visual Inspection of carrying cases, EVM, VVPAT, connecting cable, connector, latches
etc. to ensure no structural damage or breakage of plastic parts, latches, switches etc.
c) Full functionality checks:
 Diagnostic test of each BU, CU and VVPAT prescribed by the manufacturer.
 Checking of all switches in CU, BU, doors (flaps), sealing provisions, scratches on acrylic
screen etc.
```

- Repository notes: Section Title: e. No entrance of engineers, technicians or other technical staff except authorised engineers/; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Communication; Manufacturing / Firmware; Related Findings: HWA-001, COM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-045

- Evidence ID: `EV-ECI-01-045`
- Source ID: `ECI-01`
- Page Number: 20
- Exact extracted text:

```text
 At the end of each day during training and awareness programs, DEO shall ensure storage
of these EVMs and VVPATs in a secure Govt. Office/Govt. building only and if it is not
possible, then store in the nearest block/tehsil headquarters under proper security.
 Maintain proper log book.
VVPAT DEMONSTRATION
• A demonstration of VVPAT system by the DEOs & ROs for political parties and candidates
and electors respectively at suitable locations.
• Pasting of the poster “How to Cast Your Vote Using EVMs and VVPATs” (Annexure-12)
at prominent places of the constituencies and at each polling station in a manner that voters
waiting in the queue can read.
• The DEO and RO should also organize programmes for awareness about use of EVMs with
VVPAT on print media and local cable-network etc. A short film on How to Cast Your Vote
using VVPAT with EVM shall be made in regional language for this purpose.
Protocol to be followed:
```

- Repository notes: Section Title: CHAPTER-5; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Communication; Memory / Storage; Related Findings: HWA-001, COM-001, MEM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-158

- Evidence ID: `EV-ECI-01-158`
- Source ID: `ECI-01`
- Page Number: 44
- Exact extracted text:

```text
While placing the EVM in the voting compartment, ensure that the secrecy of voting is not
violated and ensure that it is not near a window or the door of the polling station.
f. Route the interconnecting cable of BU/VVPAT in such a way that it does not obstruct the
movement of voters inside the polling station and they do not tread or trip over it, but the
entire length of the cable should be visible and under no circumstances be concealed
under the cloth or under the table.
g. Tape the connecting wires of BU, CU and VVPAT to the leg of the table with
“Transparent Adhesive Tape” of half inch width in such a manner that the wires do not
hang in the air so that the load of hanging wire does not impact the connecting switch of the
BU and VVPAT.
Additional Directions:
i. Proper electricity arrangements at the polling stations.
ii. Do not place high wattage incandescent bulbs/tube-light over or in front of the voting
compartment
```

- Repository notes: Section Title: While placing the EVM in the voting compartment, ensure that the secrecy of voting is not; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-188

- Evidence ID: `EV-ECI-01-188`
- Source ID: `ECI-01`
- Page Number: 54
- Exact extracted text:

```text
5. After prescribed Forms have been carefully and duly filled for the election, disconnect
the Balloting Units and VVPATs from the Control Units and seal them in their respective
carrying cases. In the case of simultaneous election, the papers should be prepared and sealed
separately.
11.12. SEALING OF EVM AND VVPAT AFTER THE CLOSE OF POLL
2. First Switch off the CU and then disconnect BU, CU and VVPAT. Put back BU and CU in
their respective carrying cases.
3. Presiding Officer will remove the power pack (battery) from VVPAT in the presence of
polling agents. Only after removal of power pack (battery) form VVPAT, seal the carrying
case of VVPAT in the presence of polling agents.
4. Seal each carrying case at both ends by passing a thread through the two holes provided for
the purpose on both sides of the carrying case and putting thread seal with an address tag.
5. Presiding Officer shall put his/her signature on address tags and also obtain the signatures of
polling agents.
```

- Repository notes: Section Title: 6. Deposit all the sealed EVMs and VVPATs and election records to the Returning Officer, at; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-261

- Evidence ID: `EV-ECI-01-261`
- Source ID: `ECI-01`
- Page Number: 82
- Exact extracted text:

```text
(2) An offence punishable under sub-section (1) shall be cognizable.]
169. Power to make rules—
(1) The Central Government may, after consulting the Election Commission, by notification in
the Official Gazette, make rules1 for carrying out the purposes of this Act.
(2) In particular, and without prejudice to the generality of the foregoing power, such rules may
provide for all or any of the following matters, namely—
[(a) the form of affidavit under sub-section (2) of section 33A;]
[(aa)]the duties of presiding officers and polling officers at polling stations;
[(aaa) the form of contribution report;]
(b) the checking of voters by reference to the electoral roll;
[(bb) the manner of allocation of equitable sharing of time on the cable television network and
other electronic media;];
(c) the manner in which votes are to be given both generally and in the case of illiterate voters or
voters under physical or other disability;
```

- Repository notes: Section Title: (d) the manner in which votes are to be given by a presiding officer, polling officer, polling agent; Topic: Hardware Description; Testing / Preparation; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-279

- Evidence ID: `EV-ECI-01-279`
- Source ID: `ECI-01`
- Page Number: 88
- Exact extracted text:

```text
Provided that all electors present at the polling station before it is closed shall be
allowed to cast their votes.
(2) If any question arises whether an elector was present at the polling station before
it was closed it shall be decided by the presiding officer and his decision shall be
final.
49S. Account of votes recorded.—
(1) The presiding officer shall at the close of the poll prepare an account of votes
recorded in Form 17C and enclose it in a separate cover with the words ‘Account
of Votes Recorded’ superscribed thereon.
(2) The presiding officer shall furnish to every polling agent present at the close of the
poll a true copy of the entries made in Form 17C after obtaining a receipt from
the said polling agent therefore and shall attest it as a true copy.
49T. Sealing of voting machine after poll.—
(1) As soon as practicable after the closing of the poll, the presiding officer shall close
```

- Repository notes: Section Title: Provided that all electors present at the polling station before it is closed shall be; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-283

- Evidence ID: `EV-ECI-01-283`
- Source ID: `ECI-01`
- Page Number: 89
- Exact extracted text:

```text
49W. Procedure on adjournment of poll.—
(1) If the poll at any polling station is adjourned under sub-section (1) of section 57, the
provision of rules 49S to 49V shall, as far as practicable, apply as if the poll was closed at the
hour fixed in that behalf under section 56.
(2) When an adjourned poll is recommended under sub-section (2) of section 57, the electors
who have already voted at the poll so adjourned shall not be allowed to vote again.
(3) The returning officer shall provide the presiding officer of the polling station at which such
adjourned poll is held, with the sealed packet containing the marked copy of the electoral
roll, register of voters in Form 17A and a new voting machine.
(4) The presiding officer shall open the sealed packet in the presence of the polling agents
present and use the marked copy of the electoral roll for marking the names of the electors
who are allowed to vote at the adjourned poll.
(5) The provisions of rule 28 and rules 49A to 49V shall apply in relation to the conduct of an
adjourned poll before it was so adjourned.
```

- Repository notes: Section Title: 49W. Procedure on adjournment of poll.—; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-308

- Evidence ID: `EV-ECI-01-308`
- Source ID: `ECI-01`
- Page Number: 101
- Exact extracted text:

```text
sealed with which material
5 (a) Number of CCTV installed
(b) Whether DVR was connected with laptop to inspect
the activities in WH? What was the observation?
6 (a) Whether log-book showing the duty of the security Yes/No
personnel was inspected?
(b) How many security personnel were deployed in each
shift?
(c) When was the warehouse opened last time?
(d) Kindly mention reason for opening of warehouse
and who authorized the opening of warehouse.
7 Where is the main switch of the warehouse installed?
8 (a) How many fire- fighting equipments are installed?
(b) Kindly mention the date of expiry.
```

- Repository notes: Section Title: sealed with which material; Topic: Procedural Safeguard / Chain of Custody; Communication; Memory / Storage; Related Findings: HWA-001, COM-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-331

- Evidence ID: `EV-ECI-01-331`
- Source ID: `ECI-01`
- Page Number: 120
- Exact extracted text:

```text
EVMs and VVPATs?
2. Whether strong room has single entry door and no unsealed Yes/No
window/ventilators?
3. Whether main switch of electric connection installed outside Yes/No
of the strong room to avoid electric short circuit?
4. Whether strong Room has double lock system? Yes/No
5. Whether there is arrangement for uninterrupted power sup-
ply at the strong room locations ?
6. Whether keys of the locks of the strong room are kept as Yes/No
per ECI instructions No. 51/8/7/2018-EMPS, dated 13th
November, 2018?
7. Whether arrangement for installation of CCTV cameras at Yes/No
Strong room has been made?
8. Whether arrangement has been made for providing round the Yes/No
```

- Repository notes: Section Title: EVMs and VVPATs?; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Communication; Related Findings: HWA-001, COM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-361

- Evidence ID: `EV-ECI-01-361`
- Source ID: `ECI-01`
- Page Number: 135
- Exact extracted text:

```text
Name of election:……………………………………...............………….. (to be pre-printed)
No. and Name of AC/AS: ……………………………….................…….. (to be pre-printed)
No. and Name of PC: …………………………………................……….. (to be pre-printed)
Polling Station No:…………………………………….......................…………………………
(a) Details of replacement of Power Pack of the Control Unit during mock poll/actual poll
(strike out which one is not applicable)
(i) Unique ID of Control Unit:………………………………………
(ii) Reason for replacement of Power Pack of the Control Unit:…………………………
………………………………………………………………………………
(iii) Unique ID of old address tag that was cut by the Presiding Officer to replace the Power
Pack of the Control Unit:…………………………………………..
(iv) Unique ID of new address tag used by the Presiding Officer to seal the Battery Section
of the Control Unit:…………………………………………….
(b) Following polling agents witness the replacement of power pack from the Control Unit:
```

- Repository notes: Section Title: Page 135; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-049

- Evidence ID: `EV-MISC-01-049`
- Source ID: `MISC-01`
- Page Number: 36
- Exact extracted text:

```text
3. EC Suspends 4 Poll Officials in Assam After EVM Found in MLA's Car,
Orders Repolling in Booth
The presiding officer of the polling station at Indira MV School at Ratabari
Constituency and other members of the polling party were heading to the strong room
when their car broke down. They failed to establish communication with the election
officials and took a lift from a passing car. However, the vehicle belonged to the
Patharkandi MLA, who is a candidate in the assembly election. Later, enquiry was
ordered and officials were suspended for not following the ECI guidelines and protocol
regarding shifting the Polled EVMs & VVPATs
```

- Repository notes: Section Title: 3. EC Suspends 4 Poll Officials in Assam After EVM Found in MLA's Car,; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Communication; Manufacturing / Firmware; Related Findings: HWA-001, COM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-068

- Evidence ID: `EV-MISC-01-068`
- Source ID: `MISC-01`
- Page Number: 50
- Exact extracted text:

```text
1. Storage
B. Election Period:
iii. Poll Day to before Counting Day
o Custody of RO
o Double Lock System
o All keys of Lock-1 with RO and all keys of Lock-2 with ARO
o Electricity disconnected after sealing
o Fire-extinguishers inside & outside strong room
o One Platoon CAPF Armed Security at inner perimeter & State Armed
Police in outer perimeter (2 tier Security)
o CCTV monitoring
o No one allow to enter inner tier
o Daily two visit of RO/DEO
o Candidates/their agents are allowed to watch security from outside or
```

- Repository notes: Section Title: 1. Storage; Topic: Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Communication; Memory / Storage; Related Findings: HWA-001, COM-001, MEM-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-075

- Evidence ID: `EV-MISC-01-075`
- Source ID: `MISC-01`
- Page Number: 56
- Exact extracted text:

```text
2. First Level Checking
FLC to be done only by authorised engineers of BEL/ECIL
 Cleaning of machine- Removal of stickers, tags, ballot papers, poll data etc.
 Visual Inspection – For switches, cables, latches, connectors etc.
 Pre FLC of each CU, BU and VVPAT will be done with Pre FLCU
 Plastic cabinet opening for certifying components
 Full functionality checks: 6 votes to each candidate button & verify the
count/paper slips for each (CU+BU) & VVPAT.
 Load Testing- Testing of 1% FLC OK EVMs & VVPAT by connecting 4 BUs, 1
votes to each candidate button & verify the count/paper slips.
 Conduct of Mock Poll: 5% Randomly Selected (EVMs with VVPATs)- 1200
votes in 1%, 1000 votes in 2% and 500 votes in 2% and count/paper slip
verification
 Political party representative random pick for mock poll
```

- Repository notes: Section Title: 2. First Level Checking; Topic: VVPAT; Hardware Description; Testing / Preparation; Vote Recording / Counting; Communication; Manufacturing / Firmware; Related Findings: HWA-001, COM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-127

- Evidence ID: `EV-MISC-01-127`
- Source ID: `MISC-01`
- Page Number: 88
- Exact extracted text:

```text
After poll
 Press CLOSE button of CU after poll
 Press TOTAL button of CU to note total polled votes in CU
and also Poll Start Time (PST) and Poll End Time (PET).
 Switch OFF the CU before disconnecting the cable of BU
from VVPAT and VVPAT cable from CU
 Remove Power Pack (Battery) from VVPAT.
 Keep BU, CU and VVPAT in their respective carrying cases
and seal each carrying case with Address Tag
```

- Repository notes: Section Title: After poll; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-129

- Evidence ID: `EV-MISC-01-129`
- Source ID: `MISC-01`
- Page Number: 89
- Exact extracted text:

```text
• Don’t press CLOSE button of CU before notified poll close time or completion of poll.
• Don’t disconnect cables without Switching OFF the CU.
• Don’t leave Power Pack of VVPAT in VVPAT after completion of poll.
• Don’t leave carrying cases without sealing and obtaining signature of Polling Agents after poll.
• Don’t use any other vehicle other than assigned vehicle for depositing polling materials at collection centre.
```

- Repository notes: Section Title: • Don’t press CLOSE button of CU before notified poll close time or completion of poll.; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-02-019

- Evidence ID: `EV-MISC-02-019`
- Source ID: `MISC-02`
- Page Number: 11
- Exact extracted text:

```text
iy Rf -
|
| -4-
|
| F
Power pack for EVM will be supplied separately (Refer Fig. 2(A)).
| BOTTOM SURFACE
| FIG. 2(A) Power Pack of EVM (To be installed in Control Unit)
| BALLOT UNIT
8. The Ballot Unit is that unit of the machine, which the voter operates to exercise his /
her franchise.
10. It consists of a rectangular box. The box, which is as shown in Fig. 3, has :
(a) Interconnecting cable
(b) Ready lamp
```

- Repository notes: Section Title: | 4 Pie \ Ne CANDIDATES’ SERIAL; Topic: Hardware Description; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-020

- Evidence ID: `EV-MISC-02-020`
- Source ID: `MISC-02`
- Page Number: 11
- Exact extracted text:

```text
(c) Slide switch window
|
| (d) Sixteen candidates’ button
(e) Sixteen candidates’ lamps
| (f) | Provision for insertion of ballot paper containing the SI. Nos., Names and Election
| Symbols of contesting candidates under a transparent arcylic screen (ballot
|
Paper screen).
P
READY LAMP ~~) nets > SLIDE SWITCH
BALLOT PAPER | , Care @_ CANDIDATES’ :
SCREEN on A en = gg BUTTONS (16 NOS.)
INTERCONNECTING . ee 2 Be sens i
‘ Ga he LAMPS (16 NOS.
```

- Repository notes: Section Title: | 4 Pie \ Ne CANDIDATES’ SERIAL; Topic: Hardware Description; Testing / Preparation; Communication; Related Findings: COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-022

- Evidence ID: `EV-MISC-02-022`
- Source ID: `MISC-02`
- Page Number: 12
- Exact extracted text:

```text
11. The interconnecting cable is a protected round cable, one end of which is permanently
attached to the Ballot Unit. To its other end is attached the connector with a hood
(Fig. 4) for connecting it to the Control Unit. One side of BU cable spring clip is in RED
colour. Also one side of the female socket in rear side compartment of CU is in RED
colour for easy identification at the time of insertion.
CABLE a ,
cies BLACK COLOUR
| 1 ; 7 > SPRING CLIP
| RED COLOUR : ;
SPRING CLIP ip ; a > HOOD
ae Ae > 9PINMALE
a oe cig) | CONNECTOR
F FIG. 4 Interconnecting cable with connector
12. The ‘Ready Lamp’ is on the top left side of the Ballot Unit. This lamp glows GREEN,
```

- Repository notes: Section Title: when the ‘Ballot’ button on the Control Unit is pressed by the Presiding Officer to; Topic: Hardware Description; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-026

- Evidence ID: `EV-MISC-02-026`
- Source ID: `MISC-02`
- Page Number: 13
- Exact extracted text:

```text
BUTTON
FIG. 5 Inside view of Ballot Unit
|
FIG. 5(A) View of cable cascading to Ballot Unit
;
i)
— —— = -_ — LP oe
```

- Repository notes: Section Title: Page 13; Topic: Hardware Description; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-037

- Evidence ID: `EV-MISC-02-037`
- Source ID: `MISC-02`
- Page Number: 17
- Exact extracted text:

```text
cover is hinged in the rear side and opens swinging downwards, when the latch in the
i middle is pressed downwards. The cover, when opened, will reveal a plug on the left
| hand side for plugging the interconnecting cable from the Ballot Unit and a power switch
in the middle, for switching the EVM ‘ON’ or ‘OFF’ and a 9-pin male connector on the
right hand side for Data Interface connection (Fig. 12).
POWER SWITCH
SOCKET FOR ® @
PLUGGING THE : :
INTERCONNECTING ccalscia ah eT ade Eran naa
nie apy \ey | : = CONNECTOR
(9-PIN FEMALE <= cous pave Oo (9-PIN MALE CONNECTOR)
CONNECTOR) CONNECTOR at CONNECTOR
once REAR SIDE
‘ FIG. 12 View of rear compartment of Control Unit
```

- Repository notes: Section Title: Page 17; Topic: Hardware Description; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-083

- Evidence ID: `EV-MISC-02-083`
- Source ID: `MISC-02`
- Page Number: 30
- Exact extracted text:

```text
SETTING THE NUMBER OF CONTESTING CANDIDATES
12. After connecting the Power pack, open the compartment at the rear of the Control Unit
as explained in Para 24 of Chapter-1, and proceed as follows for setting the number of
contesting candidates : |
(a) Connect the Ballot Unit to the Control Unit by plugging the connector of the
interconnecting cable (Fig. 4) in the plug in that compartment (Fig. 12). As the
, connector and the plug are multi-pin connectors, it will need some practice to plug
them properly. The connector goes into the socket only one way, which can be
found out easily by looking at the orientation of the pins. The red coloured latch
of the connector and red coloured side of the plug together come to the same
side when plugged properly. As the pins are delicate, do not force the connector
| in such a way, as it may damage or bend the pins. The EVM will work only when
this connection is made properly.
(b) After plugging the connector properly, push the power switch upwards to ‘ON’
```

- Repository notes: Section Title: SETTING THE NUMBER OF CONTESTING CANDIDATES; Topic: Hardware Description; Testing / Preparation; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-090

- Evidence ID: `EV-MISC-02-090`
- Source ID: `MISC-02`
- Page Number: 32
- Exact extracted text:

```text
as per the set value. Next, switch ‘OFF’ the EVM and disconnect the interconnecting
cable from the Control Unit. For this purpose, the spring type clips on both sides
of the connector hood should be pressed inward simultaneously and then the ‘
connector pulled out. Then close the door of the compartment at the rear of the
Control Unit.
SEALING THE ‘CAND. SET’ COMPARTMENT
13. Close the flap which houses the ‘Cand. Set’ button and pass a thread through the two
holes provided on the left side and seal with the seal of the Returning Officer. While
sealing, take care that direct flame does not come in contact with the Control Unit and |
molten wax does not fall on any part of the Control Unit.
SEALING THE CANDIDATE SET SECTION
"14. Close the inner door of the Candidate Set section. Pass a thread through the holes
provided on the left side and seal with the seal of Returning Officer. While sealing, take
care that direct flame does not come in contact with the Control Unit and molten wax
```

- Repository notes: Section Title: as per the set value. Next, switch ‘OFF’ the EVM and disconnect the interconnecting; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-113

- Evidence ID: `EV-MISC-02-113`
- Source ID: `MISC-02`
- Page Number: 40
- Exact extracted text:

```text
12. Now the EVM is ready in all respects for use in actual poll. i
13. Before commencing the poll, however, place the Ballot Unit inside the voting compartment.
This compartment should be located at sufficient distance from the table of the Presiding
Officer where the Control Unit shall be kept and operated by him / her. The interconnecting
cable between the Ballot Unit and the Control Unit has a length of approximately five
metres. Therefore, the voting compartment should be reasonably distanced. Also, the
cable should be so routed that it does not obstruct the movement of the voters inside ¢
the polling station and they don't have to tread or trip over it. The cable may be tied
| to one of the table legs at Control Unit side as well as at Ballot Unit side.
|
' PROCEDURE DURING POLL
14. The polling shall commence at the hour fixed for such commencement. Press the
‘Total’ button and ensure that the total votes are zero. After all the procedural
requirements relating to identification of voter, application of indelible ink on his / her
```

- Repository notes: Section Title: 12. Now the EVM is ready in all respects for use in actual poll. i; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-117

- Evidence ID: `EV-MISC-02-117`
- Source ID: `MISC-02`
- Page Number: 41
- Exact extracted text:

```text
| (b) Remove the interconnecting cable in the manner.explained in Para 12 (e) of
| Chapter-3.
| (c) Remove the black cap attached with the Result section over the ‘Close’ button and
| press the ‘Close’ button.
```

- Repository notes: Section Title: (a) Open the compartment at the rear of the Control Unit in the manner as explained; Topic: Hardware Description; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-139

- Evidence ID: `EV-MISC-02-139`
- Source ID: `MISC-02`
- Page Number: 48
- Exact extracted text:

```text
= = — = — —— ly
|
~41 =
APPENDIX
SUMMARY OF OPERATIONS
| A. PRIOK TO THE DATE OF POLL (AT THE RETURNING OFFICER’S HEADQUARTERS) |
——— sSssssssssssssssssssssSSSSS—SsS—
BALLOT UNIT CONTROL UNIT
Tr ‘
1. | Unpack the unit I. | Unpack the unit
De Insert the ballot paper properly under Ballot 2. Install new Power pack
paper screen and seal it.
5. Mask the candidates buttons not required to 3. Connect the Ballot Unit |
be used.
```

- Repository notes: Section Title: . 8. Seal the ‘Cand. Set’ button; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-142

- Evidence ID: `EV-MISC-02-142`
- Source ID: `MISC-02`
- Page Number: 49
- Exact extracted text:

```text
| ~hD
B. DAY OF POLL (AT THE POLLING STATION)
(a) Before Commencement of Poll
|
BALLOT UNIT CONTROL UNIT
eg
| 1. Unpack the unit 1. Unpack the unit
2. Check the Ballot Unit seals 2. Check the Candidate Set section seal.
5. Place it in the voting compartment 3. Connect the Ballot Unit to the Control Unit.
4. Switch ‘ON’ the unit
| 5. Clear the unit
6. Conduct mock poll
7. Clear the unit again and switch it ‘OFF’.
8. Fix duly signed green security paper seal on
```

- Repository notes: Section Title: 1. Press the ‘Total’ button and ensure that the total number of votes polled is zero.; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-156

- Evidence ID: `EV-MISC-02-156`
- Source ID: `MISC-02`
- Page Number: 51
- Exact extracted text:

```text
7. When the Presiding Officer Interconnecting cable Fix the interconnecting cable
presses the ‘Ballot’ button, for first BU has not been properly, if necessary, by taking
the ‘Busy’ lamp does not _ properly fixed or snapped it out and refixing,.
glow. Instead ‘Link Error-1’ and there is no proper
appears on the Display link.
```

- Repository notes: Section Title: | b) When ‘Clear’ button is Result of the previous EVM accepts ‘Clear’ button; Topic: Hardware Description; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-159

- Evidence ID: `EV-MISC-02-159`
- Source ID: `MISC-02`
- Page Number: 52
- Exact extracted text:

```text
|
5. Inform Election Commission of India and BEL in case of any problem.
6. Remove power pack from the Control Unit while storing for longer periods. . ;
h« Ensure that the covers / doors of the compartments / sections in the Ballot |
. Unit and the Control Unit rest properly on the plain surface, when opened.
8. Ensure that the connector of the interconnecting cable mates properly with the
connector of the Control Unit before pressing in. This will mate in one direction
only.
Don’ts /
> 1. Do not exert undue pressure on the latches, hinges etc.
2. Do not keep EVM near heater or other hot objects.
; 5. Molten sealing wax should not fall on the EVM, while sealing.
4. Do not open by force the covers or doors of the various sections.
|
```

- Repository notes: Section Title: Page 52; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Communication; Manufacturing / Firmware; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-160

- Evidence ID: `EV-MISC-02-160`
- Source ID: `MISC-02`
- Page Number: 53
- Exact extracted text:

```text
Bi - a = ——— a Sa = — ———
i
5. Do not try to open the top portion of the Control Unit (by unscrewing the
| screws).
6. Do not remove the seal of the power pack unless it is required for use.
| 7. Do not hit / smash the connector fixed at the end of the interconnecting
cable against any hard surface / object.
8. Do not press the connector fixed at the end of the interconnecting cable
into the connector of Control Unit in reverse direction.
9. Do not pull the interconnecting cable while disconnecting it from the
. Control Unit without pressing the spring type clips on the hood of the
| connector.
F. STORAGE OF EVMS
| Instructions For Storing Bulk Carrying Cases
```

- Repository notes: Section Title: Page 53; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Communication; Memory / Storage; Related Findings: HWA-001, COM-001, MEM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-010

- Evidence ID: `EV-MISC-03-010`
- Source ID: `MISC-03`
- Page Number: 8
- Exact extracted text:

```text
ballot paper. EVMs can be reused in subsequent elections by simply pressing a button to |
erase the votes recorded in the earlier poll and changing the ballot paper in Ballot Unit.
5. The voter has to only press a button against the candidate of his / her choice to cast a
vote. An audio-visual signal confirms to the voter that the vote has been recorded.
| 6. EVM- Multi Post consists mainly of two units :
| (a) Control Unit (CU) |
(b) Ballot Unit (BU) with cable for connecting it with the Control Unit.
A Ballot Unit caters upto 15 candidates. A cascade of nine Ballot Units can be
| connected to one Control Unit (Catering to 135 candidates). Maximum of eight
posts can be configured and the voter is allowed to vote for any of the posts as per
his / her choice.
{
```

- Repository notes: Section Title: ballot paper. EVMs can be reused in subsequent elections by simply pressing a button to |; Topic: Hardware Description; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-016

- Evidence ID: `EV-MISC-03-016`
- Source ID: `MISC-03`
- Page Number: 11
- Exact extracted text:

```text
BALLOT UNIT
14. The Ballot Unit is an unit in which the voter operates to exercise his / her franchise.
15. The Ballot Unit (Refer Fig. 5) consists of :
(a) interconnecting cable
(b) Ready lamp
(c) Thumbwheel switch window
(da) Candidates’ buttons (16 Nos.)
(e) Candidates’ lamps (16 Nos.}
(f) Provision for insertion of ballot paper.
(g) Provision for insertion of a Battery (power pack), if more than four BUs are used.
| This battery (power pack) should be inserted in the 5" and 9" BU,
es | ae» THUMBWHEBL
ee ate SWITCH WINDOW
STAND <3 a eas » CANDIDATES"
```

- Repository notes: Section Title: BALLOT UNIT; Topic: Hardware Description; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-017

- Evidence ID: `EV-MISC-03-017`
- Source ID: `MISC-03`
- Page Number: 11
- Exact extracted text:

```text
a ei elie Ue clige BUTTONS (16 NOS.)
; A SS ne LAMPS (16 NOS.)
OPINMALE 4 Nate “oe
CONNECTOR ie. ~ [See 2. CANDIDATES’ SERIAL
Ww aR. i s il ea hte on NUMBER (1 TO 16) IN
CABLE NR Tg eraniie sicnace
a REGISTER BUTTON
FIG. 5 - Ballot Unit
```

- Repository notes: Section Title: BALLOT UNIT; Topic: Hardware Description; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-018

- Evidence ID: `EV-MISC-03-018`
- Source ID: `MISC-03`
- Page Number: 12
- Exact extracted text:

```text
: —
“5x
Se festa poate
ae ab ica UM CONNECTOR COMPARTMENT
fo .t (FOR CASCADING)
| a
Pe ee ie
ee Se am BATTERY COMPARTMENT
FIG. 3A - Rear view of Ballot Unit |
16. The interconnecting cable is a protected round cable, one end of which is permanently i
attached to the Ballot Unit. The other end is attached to the connector with a hood
(Fig. 4) for connecting it to the Control Unit. One side of BU cable spring clip is in RED |
colour. Also one side of the female socket in rear side compartment of CU is in RED
colour for easy identification at the time of insertion.
```

- Repository notes: Section Title: operated to reveal through the window, the number ‘0’ only, When only one Ballot Unit; Topic: Hardware Description; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-019

- Evidence ID: `EV-MISC-03-019`
- Source ID: `MISC-03`
- Page Number: 12
- Exact extracted text:

```text
CABLE ES | &
BLACK COLOUR P
a SPRING CLIP |
RED COLOUR a
SPRING CLIP ees Hee |
(oT oe 9-PIN MALE
os Ngai? CONNECTOR
FIG. 4 - Interconnecting cable with connector |
17. The ‘Ready Lamp’ is on the top left side of the Ballot Unit. This lamp glows GREEN,
when the ‘Ballot’ button on the Control Unit is pressed by the Presiding Officer to
enable the voter to cast his / her vote. After the voter casts his / her vote, it goes OFF.
18, The ‘Thumbwheel Switch’ Window is on the top right side of the BU and it consists of two
thumbwheels. The right thumbwheel inside the Ballot Unit can be operated to reveal
through the window, the numbers ‘1’, ‘2’, ‘3° up to ‘9°. The left thumbwheel can be
```

- Repository notes: Section Title: operated to reveal through the window, the number ‘0’ only, When only one Ballot Unit; Topic: Hardware Description; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-024

- Evidence ID: `EV-MISC-03-024`
- Source ID: `MISC-03`
- Page Number: 13
- Exact extracted text:

```text
PORTION eel CANDIDATES’
BUTTON
FIG. 5 - Inside view of Ballot Unit
= - tea aii alata
Se
FIG. 5{A) - View of cable cascading to Ballot Unit
```

- Repository notes: Section Title: 19. The voter records his / her vote by pressing the Candidate’s button against the name and |; Topic: Hardware Description; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-032

- Evidence ID: `EV-MISC-03-032`
- Source ID: `MISC-03`
- Page Number: 17
- Exact extracted text:

```text
30. The rear side portion of the Control Unit has a compartment with a cover. This cover is
hinged in the rear side and opens swinging downwards, when the latch in the middie is
pressed downwards. The cover, when opened, will reveal a plug in the middle for plugging
the interconnecting cable from the Ballot Unit and a power switch in the left for switching
the EVM ‘ON’ or ‘OFF’ (Fig. 12).
Ao UE Ree i ne cee aren |
PLUGGING THE ei Ua ae UO au cwes, Sheet yeti ere =
INTERCONNECTING Bo ee ee AS 8
Baad eS a, ee ow IE
CONNECTOR) See eat ea ileal) eS - REAR SIDE
einen Gere NEE ar COVER
| BLACK COLOUR RED COLOUR
HOOD HOOD
FIG. 12 - Rear view of Control Unit
```

- Repository notes: Section Title: 30. The rear side portion of the Control Unit has a compartment with a cover. This cover is; Topic: Hardware Description; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-037

- Evidence ID: `EV-MISC-03-037`
- Source ID: `MISC-03`
- Page Number: 20
- Exact extracted text:

```text
— —
|
wp S=
if the READY LED is not OK then the BU sends the following message to CU, the CU
flashes it on its display. E.g., BU 01 Ready LED NOT OK.
Bis Fi
READY LED
REARDY LED
NOT OK
'
When 5" and 9" BUs are connected to CU without battery, the CU displays the following
message. E.g., BU 05 has no battery.
At 8S WITHOUT
BATTERY
```

- Repository notes: Section Title: Page 20; Topic: Hardware Description; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-044

- Evidence ID: `EV-MISC-03-044`
- Source ID: `MISC-03`
- Page Number: 23
- Exact extracted text:

```text
When communication time out occurs during communication with the BU, the following
message will be displayed,
BUG! NOT
RESPONZING
When CU is in CLEAR state or BALLOT state, if CU does not detect BU the following
message will be flashed.
Bi NOT
CONNELL TED
When no units are connected, the CU displays the following message.
NO UNITS
CONNECTED
When the CU is in CLEAR state or BALLOT state, if the number of BUs connected is not
matching with the number of candidates set, the CU displays the following message.
INCORRECT
```

- Repository notes: Section Title: Page 23; Topic: Hardware Description; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-045

- Evidence ID: `EV-MISC-03-045`
- Source ID: `MISC-03`
- Page Number: 23
- Exact extracted text:

```text
NUMBER OF BU
| PRESS
BALLOT KEY
If user presses the BALLOT key or when the correct number of BUs are connected, the ©
following message will be displayed.
EVMIS
READY
| | If CU could exchange certificates with all the connected units, then only the following
operations are allowed (BLINK).
SET WAR
NUMBER 23:
;
```

- Repository notes: Section Title: Page 23; Topic: Hardware Description; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-051

- Evidence ID: `EV-MISC-03-051`
- Source ID: `MISC-03`
- Page Number: 28
- Exact extracted text:

```text
-21-
(UI) BALLOT DISPLAY FORMAT : |
if a Key is stuck on the BU, then the following message is displayed.
| MPiIt. SSE J
| ERROR BUB!
If the number of candidates configured is 5 and number of BUs connected is 2 then the
| CU flashes the following message.
| JiSCONNELT
|
BUBB?
If the number of candidates configured is 26 and number of BUs connected is | then
the CU flashes the following message.
BUBB? NOT
CONNECTED
```

- Repository notes: Section Title: Page 28; Topic: Communication; Related Findings: COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-057

- Evidence ID: `EV-MISC-03-057`
- Source ID: `MISC-03`
- Page Number: 32
- Exact extracted text:

```text
4 = a i
=2B
CAND - 3
VUTES — US
NOTA VOTES |
After result operation, if CLOSE key or BALLOT key or PRINT + RESULT key or PRINT +
TOTAL key or PRINT + CLEAR key is pressed without connecting the PADU the following
message is displayed.
PADU NOT
CONNEC TED
(VI) TOTAL DISPLAY FORMAT :
On press of the ‘Total’ key, the following information is displayed. Each message is
displayed for about 4 seconds wilh a beep for about 2 seconds between the
messages.
```

- Repository notes: Section Title: Page 32; Topic: Vote Recording / Counting; Communication; Related Findings: COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-061

- Evidence ID: `EV-MISC-03-061`
- Source ID: `MISC-03`
- Page Number: 34
- Exact extracted text:

```text
NON EN EN ZN OYS
indicates that the Control Unit cannot be used further.
TRNG NOT
:
CONNECTED
Indicates that 5 days has lapsed since the first vote was recorded in the EVM.
ELECTION
EXCEEDED
```

- Repository notes: Section Title: Page 34; Topic: Hardware Description; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-091

- Evidence ID: `EV-MISC-03-091`
- Source ID: `MISC-03`
- Page Number: 45
- Exact extracted text:

```text
-38-
SETTING THE NUMBER OF CONTESTING CANDIDATES
13. After connecting the Battery (power pack), open the compartment at the rear of the
```

- Repository notes: Section Title: Control Unit as explained in Para 30 of Chapter-i, and proceed as follows for setting the; Topic: Hardware Description; Testing / Preparation; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-092

- Evidence ID: `EV-MISC-03-092`
- Source ID: `MISC-03`
- Page Number: 45
- Exact extracted text:

```text
(a) Connect the Ballot Unit to the Control Unit by plugging the connector of the
interconnecting cable (Fig. 4) into the 9-pin female connector in the compartment
(Fig, 12). As the connector and the plug are muilti-pin connectors, it will need some
practice to plug them properly. The connector goes into the socket only one way,
which can be found out easily by looking at the orientation of the pins. The red
coloured latch of the connector and red coloured side of the plug together come to
the same side when plugged properly. As the pins are delicate, do not force the
connector in such a way, as it may damage or bend the pins. The EVM will work only
when this connection is made properly.
```

- Repository notes: Section Title: Control Unit as explained in Para 30 of Chapter-i, and proceed as follows for setting the; Topic: Hardware Description; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-093

- Evidence ID: `EV-MISC-03-093`
- Source ID: `MISC-03`
- Page Number: 45
- Exact extracted text:

```text
(b) After plugging the connector properly, push the power switch upwards to ‘ON’
position. It gives a ‘beep’ sound and the ‘ON’ lamp (Fig. 6) on the Display section
of the Control Unit will glow GREEN.
```

- Repository notes: Section Title: Control Unit as explained in Para 30 of Chapter-i, and proceed as follows for setting the; Topic: Hardware Description; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-107

- Evidence ID: `EV-MISC-03-107`
- Source ID: `MISC-03`
- Page Number: 51
- Exact extracted text:

```text
i -44-
| For First Post, 1st candidate’s button of the first BU is the Ist candidate. Minimum
| 1 button should be left blank between the posts.
(gq) Switch OFF the EVM by pushing the power switch downwards to ‘OFF’ position.
Then switch ‘ON’ the EVM and confirm that the number of posts is as per the set
value. Next, switch ‘OFF’ the EVM and disconnect the interconnecting cable from
the Control Unit. For this purpose, the spring type clips on both sides of the
connector hood should be pressed inward simultaneously and then the connector
| pulled out. Then close the door of the compartment at the rear of the Control Unit.
SEALING THE BATTERY (POWER PACK) SECTION
14. Close the door of Battery (Power Pack) section. Pass a thread through the holes provided
on the left side and seal with the seal of Returning Officer. Then close the Battery (Power
| Pack) section. Pass a thread through the two holes provided on the left side and seal
with the seal of Retuming Officer. While sealing, take care that direct flame does not
```

- Repository notes: Section Title: come in contact with Control Unit and molten wax does not fall on any part of the; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-109

- Evidence ID: `EV-MISC-03-109`
- Source ID: `MISC-03`
- Page Number: 52
- Exact extracted text:

```text
-45-
CHAPTER - 4
COMMISSIONING OF EVM BY PRESIDING OFFICER AT
POLLING STATION ON THE DATE OF POLL
PRELIMINARY
1. Before EVM is put in to actual use at the polling station, further preparations are necessary.
These have to be done by the Presiding Officer at the Polling Stations in the presence of
the candidates / their election agents or their polling agents. The Presiding Officer shall
start the preparations about an hour before the time fixed for the commencement of the
poll and polling agents should also, therefore, be present at the polling station at that
time. The preparations, which are required to be made, are explained in the following
paragraphs.
BALLOT UNIT
2. The Ballot Unit is already duly prepared in all respects and no further preparations of this
```

- Repository notes: Section Title: unit is required on the date of poll, except that its interconnecting cable has to be |; Topic: Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-110

- Evidence ID: `EV-MISC-03-110`
- Source ID: `MISC-03`
- Page Number: 52
- Exact extracted text:

```text
unit is required on the date of poll, except that its interconnecting cable has to be |
plugged in to the Control Unit. Further, the Presiding Officer has to check that :
{a) The ballot paper is properly fixed in the ballot display panei under the ballot paper
screen, and
(b) The two seals put by the Returning Officer at the top and the bottom portions on
the right hand side are intact. A
CONTROL UNIT
3. The Presiding Officer should check that the seal pul by the Returning Officer on the
Battery pack section and Candidate Set section on the left side is intact.
4. Thereafter, he / she should open the bottom compartment of the unit as explained in
Para 30 of Chapter-1 and take the following steps :
{a) Connect the Ballot Unit to the Control Unit by plugging the connector of the
interconnecting cable in the socket in the said compartment as explained in Para
13 (a) of Chapter-3.
```

- Repository notes: Section Title: unit is required on the date of poll, except that its interconnecting cable has to be |; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-111

- Evidence ID: `EV-MISC-03-111`
- Source ID: `MISC-03`
- Page Number: 52
- Exact extracted text:

```text
(b) Put the power switch to ‘ON’ position. Now the EVM is ‘ON’, It will give a beep
sound and ‘ON’ lamp (Fig. 6) on the Display section of the Control Unit will glow
GREEN continuously.
(c) Close the rear side compartment.
5. After the above mentioned steps, the Presiding Officer should open the cover of the
Result section by pressing slightly inwards the latch provided on the left side.
```

- Repository notes: Section Title: unit is required on the date of poll, except that its interconnecting cable has to be |; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-124

- Evidence ID: `EV-MISC-03-124`
- Source ID: `MISC-03`
- Page Number: 60
- Exact extracted text:

```text
-53-
After result operation, if CLOSE key or BALLOT key or PRINT + RESULT key or
PRINT + TOTAL key or PRINT + CLEAR is pressed without connecting the PADU the
following message is displayed.
PAT NOT
CONNECTED |
i) Next, press the ‘Clear’ button to clear the account of votes recorded during the |
mock voting. On the ‘Clear’ button being so pressed, the account will show ‘0° as q
explained in Para 7 of this Chapter. j
ACTUAL POLL
10. EVM can now be used for actual poll.
11. However, before the commencement of actual poll, the ‘Result* section should be sealed.
NOTE: Power switch should be OFF during sealing process.
After switching ‘OFF’ the Control Unit, perform the following operations :
```

- Repository notes: Section Title: (a) Fixing of green paper seal and closing of inner compartment :; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-128

- Evidence ID: `EV-MISC-03-128`
- Source ID: `MISC-03`
- Page Number: 61
- Exact extracted text:

```text
sealed by passing a thread through the two holes provided for the purpose on
the left side of the outer cover and putting a thread seal with the seal of the
| Presiding Officer.
(ii) Take care that direct flame does not come in contact with the Unit and molten
wax does not fall on any part of the machine. Now use the (A BC D) outer
| paper strip seal with self-adhesive at A BC D portions to get glued to the green
| seal strip. This has to be learned practically.
| 12. Now the EVM is ready in all respects for use in actual poll.
13. Before commencing the poll, however, place the Ballot Unit inside the voting compartment.
This compartment should be located at sufficient distance from the table of the Presiding
| Officer where the Control Unit shall be kept and operated by him / her. The interconnecting
cable between the Ballot Unit and the Control Unit has a length of approximately five
| metres. Therefore, the voting compartment should be reasonably distanced. Also, the
cable should be so routed that it does not obstruct the movement of the voters inside the
```

- Repository notes: Section Title: sealed by passing a thread through the two holes provided for the purpose on; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-129

- Evidence ID: `EV-MISC-03-129`
- Source ID: `MISC-03`
- Page Number: 61
- Exact extracted text:

```text
; polling station and they don’t have to tread or trip over it. The cable may be tied to one
of the table legs at Control Unit side as well as at Ballot Unit side.
|
|
```

- Repository notes: Section Title: sealed by passing a thread through the two holes provided for the purpose on; Topic: Hardware Description; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-147

- Evidence ID: `EV-MISC-03-147`
- Source ID: `MISC-03`
- Page Number: 69
- Exact extracted text:

```text
TOTAL key or PRINT+CLEAK is pressed without connecting the PADU the following
```

- Repository notes: Section Title: After result operation, if CLOSE key or BALLOT key or PRINT + KESULT key or PRINT +; Topic: Vote Recording / Counting; Communication; Related Findings: COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-148

- Evidence ID: `EV-MISC-03-148`
- Source ID: `MISC-03`
- Page Number: 69
- Exact extracted text:

```text
PADU NOT
CONNECT TED
NOTE : ‘Print’ button is to be used for ascertaining the result of the poll by }
printing
```

- Repository notes: Section Title: After result operation, if CLOSE key or BALLOT key or PRINT + KESULT key or PRINT +; Topic: Hardware Description; Vote Recording / Counting; Communication; Related Findings: COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-160

- Evidence ID: `EV-MISC-03-160`
- Source ID: `MISC-03`
- Page Number: 70
- Exact extracted text:

```text
’ 8. Switch ‘OFF’ the unit and
disconnect the Ballot Unit from
the Control} Unit.
```

- Repository notes: Section Title: 2. Insert the ballot paper properly under Ballot 2. Install new Battery (power pack).; Topic: Hardware Description; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-162

- Evidence ID: `EV-MISC-03-162`
- Source ID: `MISC-03`
- Page Number: 71
- Exact extracted text:

```text
| eee
- 65 -
B. DAY OF POLL (AT THE POLLING STATION)
(a) Before Commencement of Poll
BALLOT UNIT CONTROL UNIT
ft
1. Take out the BU from its carrying case. 1. Take out the CU from its carrying case. I
2. Check the Ballot Unit seals. 2. Check the Candidate Set and Battery {
sections’ seal. |
5. ‘Place it in the voting compartment. 3. Connect the Ballot Unit to the Control
Unit.
4. Switch ‘ON’ the Control unit.
| 5. Clear the unit.
| 6. Conduct mock poll.
```

- Repository notes: Section Title: Page 71; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-174

- Evidence ID: `EV-MISC-03-174`
- Source ID: `MISC-03`
- Page Number: 73
- Exact extracted text:

```text
%; When the Presiding Officer Interconnecting cable Fix the interconnecting cable
presses the ‘Ballot’ button, for first BU has not been __ properly, if necessary, by Laking
‘Busy’ lamp does not glow. properly fixed or snapped _ it out and refixing,
```

- Repository notes: Section Title: a) When ‘Cand. Set’ ‘Ballot’ or ‘Close’ button EVM accepts ‘Cand. Set’ button; Topic: Hardware Description; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-181

- Evidence ID: `EV-MISC-03-181`
- Source ID: `MISC-03`
- Page Number: 74
- Exact extracted text:

```text
8. Ensure that the connector of the interconnecting cable mates properly with the
connector of the Control Unit before pressing in. This will mate in one direction
only.
```

- Repository notes: Section Title: the ‘Ballot’ Button.; Topic: Hardware Description; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-182

- Evidence ID: `EV-MISC-03-182`
- Source ID: `MISC-03`
- Page Number: 75
- Exact extracted text:

```text
-69-
Don’ts
1. Donot exert undue pressure on the latches, hinges etc.
2. Donot keep EVM near heater or other hot objects.
5. Molten sealing wax should not fall on the EVM, while sealing. i
4, Do not open by force the covers or doors of the various sections. |
| 5. Donot try to open the top portion of the Control Unit (by unscrewing the screws).
6. Donot remove the seal of the battery (power pack) unless it is required for use.
% Do not hit / smash the connector fixed at the end of the interconnecting cable
| against any hard surface / object.
8. Do not press the connector fixed at the end of the interconnecting cable into the .
| connector of Control Unit in reverse direction. |
9. Do not pull the interconnecting cable while disconnecting it from the Control Unit ‘
without pressing the spring type clips on the hood of the connector.
```

- Repository notes: Section Title: F. STORAGE OF EVMS; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

## Source Inventory

### ECI-01

- Source ID: `ECI-01`
- Repository filename: `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Reference identifier: `ECI-01`
- Reference row: | ECI-01 | Manual on Electronic Voting Machine and VVPAT | `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf` | ECI, inferred from filename | TODO | TODO | Metadata not yet verified. |

### MISC-01

- Source ID: `MISC-01`
- Repository filename: `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Reference identifier: `MISC-01`
- Reference row: | MISC-01 | Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail | `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

### MISC-02

- Source ID: `MISC-02`
- Repository filename: `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf`
- Reference identifier: `MISC-02`
- Reference row: | MISC-02 | Electronic Voting Machine Mk IV Instruction Manual | `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

### MISC-03

- Source ID: `MISC-03`
- Repository filename: `sources/official/EVM Multipost.pdf`
- Reference identifier: `MISC-03`
- Reference row: | MISC-03 | EVM Multipost | `sources/official/EVM Multipost.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

## Relevant Source Extracts

- Official evidence excerpts already present in the repository are included above under `Official Evidence`.
- No separate repository source-excerpt file was identified for this claim.
- Original source reference: `ECI-01` -> `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Original source reference: `MISC-01` -> `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Original source reference: `MISC-02` -> `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf`
- Original source reference: `MISC-03` -> `sources/official/EVM Multipost.pdf`

## Cross References

Related claims:

- None explicitly identified in repository metadata.

Related findings:

- `COM-001`
- `HWA-001`
- `MEM-001`
- `VVPAT-001`

Related trust assumptions:

- None explicitly identified in repository metadata.

Related appendices:

- None explicitly identified in repository metadata.

Related report sections:

- Volume II: System Architecture and Trust Model (line 329)
- Volume V: Digital Vote Recording Architecture (line 1378)

## Repository Validation

Missing evidence:

- None.

Missing source IDs:

- None.

Missing report sections:

- None.

Placeholder references:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

OCR verification flags:

- `EV-MISC-02-019`
- `EV-MISC-02-020`
- `EV-MISC-02-022`
- `EV-MISC-02-026`
- `EV-MISC-02-037`
- `EV-MISC-02-083`
- `EV-MISC-02-090`
- `EV-MISC-02-113`
- `EV-MISC-02-117`
- `EV-MISC-02-139`
- `EV-MISC-02-142`
- `EV-MISC-02-156`
- `EV-MISC-02-159`
- `EV-MISC-02-160`
- `EV-MISC-03-010`
- `EV-MISC-03-016`
- `EV-MISC-03-017`
- `EV-MISC-03-018`
- `EV-MISC-03-019`
- `EV-MISC-03-024`
- `EV-MISC-03-032`
- `EV-MISC-03-037`
- `EV-MISC-03-044`
- `EV-MISC-03-045`
- `EV-MISC-03-051`
- `EV-MISC-03-057`
- `EV-MISC-03-061`
- `EV-MISC-03-091`
- `EV-MISC-03-092`
- `EV-MISC-03-093`
- `EV-MISC-03-107`
- `EV-MISC-03-109`
- `EV-MISC-03-110`
- `EV-MISC-03-111`
- `EV-MISC-03-124`
- `EV-MISC-03-128`
- `EV-MISC-03-129`
- `EV-MISC-03-147`
- `EV-MISC-03-148`
- `EV-MISC-03-160`
- `EV-MISC-03-162`
- `EV-MISC-03-174`
- `EV-MISC-03-181`
- `EV-MISC-03-182`

TODO markers:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

## Reviewer Workspace

### Official Evidence Summary

The linked official evidence entries document the claim recorded for `CLM-021`.

- Official claim: Official procedures and manuals describe interconnection, cable, link, display, and component-communication behavior.
- Evidence IDs: `EV-ECI-01-011`, `EV-ECI-01-021`, `EV-ECI-01-045`, `EV-ECI-01-158`, `EV-ECI-01-188`, `EV-ECI-01-261`, `EV-ECI-01-279`, `EV-ECI-01-283`, `EV-ECI-01-308`, `EV-ECI-01-331`, `EV-ECI-01-361`, `EV-MISC-01-049`, `EV-MISC-01-068`, `EV-MISC-01-075`, `EV-MISC-01-127`, `EV-MISC-01-129`, `EV-MISC-02-019`, `EV-MISC-02-020`, `EV-MISC-02-022`, `EV-MISC-02-026`, `EV-MISC-02-037`, `EV-MISC-02-083`, `EV-MISC-02-090`, `EV-MISC-02-113`, `EV-MISC-02-117`, `EV-MISC-02-139`, `EV-MISC-02-142`, `EV-MISC-02-156`, `EV-MISC-02-159`, `EV-MISC-02-160`, `EV-MISC-03-010`, `EV-MISC-03-016`, `EV-MISC-03-017`, `EV-MISC-03-018`, `EV-MISC-03-019`, `EV-MISC-03-024`, `EV-MISC-03-032`, `EV-MISC-03-037`, `EV-MISC-03-044`, `EV-MISC-03-045`, `EV-MISC-03-051`, `EV-MISC-03-057`, `EV-MISC-03-061`, `EV-MISC-03-091`, `EV-MISC-03-092`, `EV-MISC-03-093`, `EV-MISC-03-107`, `EV-MISC-03-109`, `EV-MISC-03-110`, `EV-MISC-03-111`, `EV-MISC-03-124`, `EV-MISC-03-128`, `EV-MISC-03-129`, `EV-MISC-03-147`, `EV-MISC-03-148`, `EV-MISC-03-160`, `EV-MISC-03-162`, `EV-MISC-03-174`, `EV-MISC-03-181`, `EV-MISC-03-182`
- Source IDs: `ECI-01`, `MISC-01`, `MISC-02`, `MISC-03`
- Volumes referenced: Volume II, Volume V

### Independent Technical Evidence

No independent technical evidence is integrated in this compact reviewer section for this claim. The evaluation is limited to the cited repository evidence and the completed reviewer finding supplied for integration.

### Technical Analysis

No additional technical analysis is added in this integration pass. The claim is treated within the descriptive or procedural scope stated in the claim traceability matrix.

### Assurance Assessment

Supported within the stated claim scope. The assurance distinction remains limited: the repository records official documentation and procedural descriptions, but this integration does not independently verify implementation effectiveness, deployment completeness, operational compliance, or resistance to all tampering scenarios.

### Evidence Gaps

No claim-specific evidence gaps were supplied for this compact evaluation beyond the repository validation flags already present in this package, including placeholder references, OCR verification flags, and TODO markers where listed.

### Auditor Questions

No claim-specific auditor questions were supplied for this compact evaluation.

### Preliminary Finding

**Status: Supported**

**Rationale:** The repository evidence package contains official-document evidence for the claim as worded in the claim traceability matrix. This finding supports the presence and traceability of the official claim within the cited source material. It does not convert documented procedure into demonstrated implementation, official assertion into independent verification, architecture into deployment assurance, OTP firmware into firmware authenticity, or procedural controls into proof that tampering is impossible.

### References

Repository references used by this review package:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

Supporting evidence entries:

- `EV-ECI-01-011`
- `EV-ECI-01-021`
- `EV-ECI-01-045`
- `EV-ECI-01-158`
- `EV-ECI-01-188`
- `EV-ECI-01-261`
- `EV-ECI-01-279`
- `EV-ECI-01-283`
- `EV-ECI-01-308`
- `EV-ECI-01-331`
- `EV-ECI-01-361`
- `EV-MISC-01-049`
- `EV-MISC-01-068`
- `EV-MISC-01-075`
- `EV-MISC-01-127`
- `EV-MISC-01-129`
- `EV-MISC-02-019`
- `EV-MISC-02-020`
- `EV-MISC-02-022`
- `EV-MISC-02-026`
- `EV-MISC-02-037`
- `EV-MISC-02-083`
- `EV-MISC-02-090`
- `EV-MISC-02-113`
- `EV-MISC-02-117`
- `EV-MISC-02-139`
- `EV-MISC-02-142`
- `EV-MISC-02-156`
- `EV-MISC-02-159`
- `EV-MISC-02-160`
- `EV-MISC-03-010`
- `EV-MISC-03-016`
- `EV-MISC-03-017`
- `EV-MISC-03-018`
- `EV-MISC-03-019`
- `EV-MISC-03-024`
- `EV-MISC-03-032`
- `EV-MISC-03-037`
- `EV-MISC-03-044`
- `EV-MISC-03-045`
- `EV-MISC-03-051`
- `EV-MISC-03-057`
- `EV-MISC-03-061`
- `EV-MISC-03-091`
- `EV-MISC-03-092`
- `EV-MISC-03-093`
- `EV-MISC-03-107`
- `EV-MISC-03-109`
- `EV-MISC-03-110`
- `EV-MISC-03-111`
- `EV-MISC-03-124`
- `EV-MISC-03-128`
- `EV-MISC-03-129`
- `EV-MISC-03-147`
- `EV-MISC-03-148`
- `EV-MISC-03-160`
- `EV-MISC-03-162`
- `EV-MISC-03-174`
- `EV-MISC-03-181`
- `EV-MISC-03-182`

Related report volumes: Volume II, Volume V

Related findings recorded in repository metadata: `COM-001`, `HWA-001`, `MEM-001`, `VVPAT-001`

Related trust assumptions recorded in repository metadata: None identified in repository metadata.

### Editorial Notes

Compact reviewer integration form used for this descriptive or procedural claim. No technical reassessment, claim split, or evidence reinterpretation was performed in this integration pass.

---

# CLM-022 Review Package

## Claim Information

Claim ID: CLM-022

Claim Title: Official procedures specify counting-place procedures and CU result/total-vote display operations.

Official Claim: Official procedures specify counting-place procedures and CU result/total-vote display operations.

Current CTM Status: Not Yet Evaluated

Volumes Referenced: Volume II, Volume V

## Traceability

Evidence IDs:

- `EV-ECI-01-002`
- `EV-ECI-01-003`
- `EV-ECI-01-052`
- `EV-ECI-01-054`
- `EV-ECI-01-055`
- `EV-ECI-01-056`
- `EV-ECI-01-075`
- `EV-ECI-01-077`
- `EV-ECI-01-083`
- `EV-ECI-01-171`
- `EV-ECI-01-192`
- `EV-ECI-01-203`
- `EV-ECI-01-204`
- `EV-ECI-01-211`
- `EV-ECI-01-212`
- `EV-ECI-01-217`
- `EV-ECI-01-226`
- `EV-ECI-01-227`
- `EV-ECI-01-228`
- `EV-ECI-01-231`
- `EV-ECI-01-232`
- `EV-ECI-01-233`
- `EV-ECI-01-234`
- `EV-ECI-01-239`
- `EV-ECI-01-240`
- `EV-ECI-01-250`
- `EV-ECI-01-260`
- `EV-ECI-01-262`
- `EV-ECI-01-269`
- `EV-ECI-01-282`
- `EV-ECI-01-284`
- `EV-ECI-01-286`
- `EV-ECI-01-287`
- `EV-ECI-01-335`
- `EV-ECI-01-363`
- `EV-MISC-01-008`
- `EV-MISC-01-044`
- `EV-MISC-01-045`
- `EV-MISC-01-058`
- `EV-MISC-01-062`
- `EV-MISC-01-107`
- `EV-MISC-01-108`
- `EV-MISC-01-110`
- `EV-MISC-01-138`
- `EV-MISC-01-142`
- `EV-MISC-02-003`
- `EV-MISC-02-006`
- `EV-MISC-02-007`
- `EV-MISC-02-030`
- `EV-MISC-02-033`
- `EV-MISC-02-039`
- `EV-MISC-02-040`
- `EV-MISC-02-051`
- `EV-MISC-02-066`
- `EV-MISC-02-086`
- `EV-MISC-02-087`
- `EV-MISC-02-088`
- `EV-MISC-02-093`
- `EV-MISC-02-095`
- `EV-MISC-02-097`
- `EV-MISC-02-098`
- `EV-MISC-02-101`
- `EV-MISC-02-118`
- `EV-MISC-02-120`
- `EV-MISC-02-121`
- `EV-MISC-02-126`
- `EV-MISC-02-127`
- `EV-MISC-02-131`
- `EV-MISC-02-134`
- `EV-MISC-02-149`
- `EV-MISC-02-151`
- `EV-MISC-02-157`
- `EV-MISC-02-158`
- `EV-MISC-03-004`
- `EV-MISC-03-007`
- `EV-MISC-03-027`
- `EV-MISC-03-029`
- `EV-MISC-03-030`
- `EV-MISC-03-063`
- `EV-MISC-03-071`
- `EV-MISC-03-097`
- `EV-MISC-03-102`
- `EV-MISC-03-103`
- `EV-MISC-03-104`
- `EV-MISC-03-105`
- `EV-MISC-03-112`
- `EV-MISC-03-116`
- `EV-MISC-03-121`
- `EV-MISC-03-136`
- `EV-MISC-03-138`
- `EV-MISC-03-142`
- `EV-MISC-03-149`
- `EV-MISC-03-165`
- `EV-MISC-03-175`
- `EV-MISC-03-176`

Source IDs:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

Related Findings:

- `COM-001`
- `HWA-001`
- `MEM-001`
- `VVPAT-001`

Related Trust Assumptions:

- None explicitly identified in repository metadata.

## Official Evidence

### EV-ECI-01-002

- Evidence ID: `EV-ECI-01-002`
- Source ID: `ECI-01`
- Page Number: 3
- Exact extracted text:

```text
This is the 5th Edition of Manual on Electronic Voting Machine and VVPAT, which has been
restructured in view of the 100% deployment of VVPATs with EVMs that has been mandated
since May 2017. The Manual contains the gist of all important instructions on use of EVM
& VVPATs. The Manual has been divided into parts for ease of understanding. Part-I covers
storage and movement of EVMs during non-election period, First Level Checking and First
Randomization. Part-II covers all processes from second randomization to counting of votes.
Part-III gives the historical and legal prospective. Part-IV contains all Annexures.
```

- Repository notes: Section Title: The use of Electronic Voting Machines (EVM) has revolutionized the Electoral System; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Memory / Storage; Related Findings: HWA-001, MEM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-003

- Evidence ID: `EV-ECI-01-003`
- Source ID: `ECI-01`
- Page Number: 5
- Exact extracted text:

```text
1 Chapter - 6 STORAGE OF EVMs & VVPATs AND OPENING OF EVM
WAREHOUSE and MOVEMENT OF EVMs & VVPATs - 26-33
DURING ELECTION PERIOD AND EP PERIOD
2 Chapter - 7 SECOND RANDOMIZATION OF EVMs & VVPATs 34
3 Chapter - 8 PREPARATION OF EVMs (CANDIDATE SET) & VVPATs 35-41
4 Chapter - 9 DISPERSAL OF EVMs & VVPATs 42-43
5 Chapter - 10 VOTING COMPARTMENT TO BE USED IN POLLING
STATION
6 Chapter - 11 POLL DAY 45-54
7 Chapter - 12 STORAGE OF POLLED AND UNPOLLED EVMs AND
VVPATs AFTER POLL & COUNTING AND INSTRUCTIONS 55-56
TO ZONAL/SECTOR/AREA OFFICERS REGARDING EVMs
8 Chapter - 13 Use of EVM & VVPATs IN CASE OF REPOLL 57
9 Chapter - 14 COUNTING OF VOTES 58-70
```

- Repository notes: Section Title: PART - I; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Memory / Storage; Related Findings: MEM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-052

- Evidence ID: `EV-ECI-01-052`
- Source ID: `ECI-01`
- Page Number: 22
- Exact extracted text:

```text
and be made available at polling station on poll day.
• A training session may be incorporated in the training module of State Public Administration
Institutions, on operation & use of VVPATs.
Hands-on Training on VVPAT slips counting during training of counting staff as well
as at the time of mock drill of counting of votes
• Only EVMs & VVPATs pertaining to training and awareness shall be used.
• Only dummy symbols prescribed by the Commission shall be used.
```

- Repository notes: Section Title: • Do not repeatedly switch ON and OFF the VVPAT as it will deplete the battery as well as; Topic: VVPAT; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-054

- Evidence ID: `EV-ECI-01-054`
- Source ID: `ECI-01`
- Page Number: 25
- Exact extracted text:

```text
PART – II
(From Second Randomization of EVMs &
VVPATs to Counting of Votes)
```

- Repository notes: Section Title: FROM SECOND RANDOMIZATION OF EVMs AND VVPATs TO COUNTING OF VOTES; Topic: VVPAT; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-055

- Evidence ID: `EV-ECI-01-055`
- Source ID: `ECI-01`
- Page Number: 25
- Exact extracted text:

```text
FROM SECOND RANDOMIZATION OF EVMs AND VVPATs TO COUNTING OF VOTES
Sl. No. Chapter No Contents Page No.
STORAGE OF EVMs & VVPATs AND OPENING OF EVM
1 Chapter – 6 WAREHOUSE and MOVEMENT OF EVMs & VVPATs - 26-33
DURING ELECTION PERIOD AND EP PERIOD
2 Chapter – 7 SECOND RANDOMIZATION OF EVMs & VVPATs 34
3 Chapter – 8 PREPARTION OF EVMs (CANDIDATE SET) & VVPATs 35-41
4 Chapter – 9 DISPERSAL OF EVMs & VVPATs 42-43
VOTING COMPARTMENT TO BE USED IN POLLING
5 Chapter – 10 44
STATION
6 Chapter – 11 POLL DAY 45-54
STORAGE OF POLLED AND UNPOLLED EVMs
AND VVPATs AFTER POLL & COUNTING AND
```

- Repository notes: Section Title: FROM SECOND RANDOMIZATION OF EVMs AND VVPATs TO COUNTING OF VOTES; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Memory / Storage; Related Findings: MEM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-056

- Evidence ID: `EV-ECI-01-056`
- Source ID: `ECI-01`
- Page Number: 25
- Exact extracted text:

```text
7 Chapter – 12 55-56
INSTRUCTIONS TO ZONAL/SECTOR/AREA OFFICERS
REGARDING EVMs
8 Chapter – 13 USE OF EVM & VVPATs IN CASE OF REPOLL 57
9 Chapter – 14 COUNTING OF VOTES 58-70
10 Chapter – 15 DO's AND DON'Ts ON USE OF VVPAT 71
11 Chapter – 16 EXAMPLE OF CRITICAL MISTAKES 72-73
```

- Repository notes: Section Title: FROM SECOND RANDOMIZATION OF EVMs AND VVPATs TO COUNTING OF VOTES; Topic: VVPAT; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-075

- Evidence ID: `EV-ECI-01-075`
- Source ID: `ECI-01`
- Page Number: 28
- Exact extracted text:

```text
• After completion of counting of votes, seal CU as per existing instruction of the Commission.
Thereafter, shift EVMs & VVPATs to Strong Room.
```

- Repository notes: Section Title: 6.1.4 Protocol for Polled EVMs:; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-077

- Evidence ID: `EV-ECI-01-077`
- Source ID: `ECI-01`
- Page Number: 28
- Exact extracted text:

```text
• Before 2 days of counting of votes, ECI General Observer shall submit report in Anneure-15.
```

- Repository notes: Section Title: 6.1.4 Protocol for Polled EVMs:; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-083

- Evidence ID: `EV-ECI-01-083`
- Source ID: `ECI-01`
- Page Number: 29
- Exact extracted text:

```text
(b) Provide proper armed escort for the vehicles carrying EVMs and VVPATs after counting
of votes with Videography.
```

- Repository notes: Section Title: • DEOs are custodian of EVMs and VVPATs.; Topic: VVPAT; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-171

- Evidence ID: `EV-ECI-01-171`
- Source ID: `ECI-01`
- Page Number: 48
- Exact extracted text:

```text
• Not pressing the CLOSE button of CU after mock-poll
• Not matching the mock-poll result of the CU with the VVPAT Paper Slips.
• Not removing the mock-poll paper slips from VVPAT
• Non-deletion of mock-poll data from the Control Unit.
• When setting up the EVMs and VVPATs in the polling station, the VVPAT to be
positioned so as to avoid direct light from falling on it.
• Do not position the VVPAT near an open window or directly under a bulb or halogen lamp
```

- Repository notes: Section Title: 17. Switch OFF the CU and Seal the CU with Green Paper Seal, Special Tag, Address Tag and Outer; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-192

- Evidence ID: `EV-ECI-01-192`
- Source ID: `ECI-01`
- Page Number: 55
- Exact extracted text:

```text
Store Category ‘A’ & ‘B’ in Polled Strong Room
1. Store Polled and Defective Polled EVMs & VVPATs in the same strong room as per
procedure.
2. Ensure not to store 2 or more than 2 ACs machines in the same strong room after
completion of poll and counting of votes till the completion of the EP period.
3. Safely keep the machines in demarcated space or the racks for safe storage as per ECI
guidelines with prior intimation to the candidate & under proper Videography.
```

- Repository notes: Section Title: CHAPTER- 12; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Memory / Storage; Related Findings: HWA-001, MEM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-203

- Evidence ID: `EV-ECI-01-203`
- Source ID: `ECI-01`
- Page Number: 59
- Exact extracted text:

```text
custody in the counting hall. Counting of votes in other machines should continue
as usual.
b) Corresponding VVPAT shall be counted as per 14.10
c) A report regarding counting of printed ballot slips of VVPAT should be sent to the
Commission in the following format through Chief Electoral Officer concerned
for information.
S. No. & Polling Unit ID Unit ID of Control Unit for which VVPAT paper
No. Name of Station of VVPAT slips counted
Assembly No. Non-retrieval of Under Rule 56D of the
Constituency result Conduct
from CU of Elections Rules, 1961
```

- Repository notes: Section Title: 14.3.5 Explain the entire issue to the candidates and/or their authorized agents and recording a; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-204

- Evidence ID: `EV-ECI-01-204`
- Source ID: `ECI-01`
- Page Number: 59
- Exact extracted text:

```text
14.5 Issues regarding counting of VVPAT slips: non-deletion of mock poll data from
the Control Unit or non-removal of mock poll slips from VVPAT-
14.5.1 In case Presiding Officers either fails to delete the data of mock poll from the Control
Unit or remove the VVPAT paper slips pertaining to mock poll from the drop box of the
VVPAT, the following procedure to be adopted during counting in all such cases:
a) Keep the concerned CU(s) aside during counting of votes i.e. these polling stations
will not be part of regular round-wise counting of the CU(s). Keep the Table
allocated to such polling stations vacant during the relevant round of counting.
b) In all pre-identified cases (on poll day, during scrutiny of documents on P+1 day
etc),. share the list of all such polling stations with the contesting candidates before
the commencement of process of counting.
```

- Repository notes: Section Title: 14.3.5 Explain the entire issue to the candidates and/or their authorized agents and recording a; Topic: VVPAT; Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-211

- Evidence ID: `EV-ECI-01-211`
- Source ID: `ECI-01`
- Page Number: 62
- Exact extracted text:

```text
Assemblies, in addition to the provisions of Rule 56D of the Conduct of Elections Rules, 1961,
after the completion of the last round of counting of votes recorded in the EVMs, as under:
i. In case of General and Bye elections to State Legislative Assemblies, verification of VVPAT
paper slips of randomly selected 05 (five) polling stations per Assembly Constituency.
ii. In case of General and Bye elections to the House of the People, verification of VVPAT
paper slips of randomly selected 05 (five) polling stations of each Assembly Segment
of the Parliamentary Constituency concerned. For this mandatory verification of
VVPAT paper slips, the following procedure to be followed:
14.7.1 The verification of VVPAT paper slips of randomly selected 05 (five) polling stations for
each Assembly Constituency/Segment should be done after the completion of the last
round of counting of votes recorded in the EVMs and VVPAT paper slips count due to
non-display of result from the Control Unit(s) or under Rule 56(D) of the Conduct of
Elections Rules 1961 or whatsoever the reason.
14.7.2 The random selection of 05 (five) polling stations per Assembly Constituency/Segment
```

- Repository notes: Section Title: non-display of result from the Control Unit(s) or under Rule 56(D) of the Conduct of; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-212

- Evidence ID: `EV-ECI-01-212`
- Source ID: `ECI-01`
- Page Number: 62
- Exact extracted text:

```text
to be done by Draw of lots, by the Returning Officer concerned, in the presence of
candidates/their agents and the General Observer appointed by the Commission for that
Constituency.
14.7.3 The draw of lots must be conducted immediately after the completion of the last round of
counting of votes mentioned at para 14.7.1. above, in the designated Counting Hall for the
particular Assembly Constituency/Assembly Segment.
14.7.4 A written intimation regarding the conduct of draw of lots for the random selection of
05 (five) polling stations for verification of VVPAT Slips should be given by the Returning
Officer to the Candidates/their election agents well in advance.
14.7.5 The following procedure to be followed for the conduct of draw of lots:
a) Use White color paper cards of postcard size for conducting the draw of lots.
b) Total number of such paper cards must be equal to total number of polling stations in the
Assembly Constituency.
c) Do not include the polling stations where VVPAT paper slips have been counted due to
```

- Repository notes: Section Title: non-display of result from the Control Unit(s) or under Rule 56(D) of the Conduct of; Topic: VVPAT; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-217

- Evidence ID: `EV-ECI-01-217`
- Source ID: `ECI-01`
- Page Number: 64
- Exact extracted text:

```text
14.7.14 The Observer appointed by the Commission should also submit their report to the
Commission in the annexed format (Annexure-29)
14.8 SEQUENCE OF VVPAT SLIPS COUNT
a) Count the VVPAT slips of polling station(s) for which result is not displayed on the
Display Panel of the Control Unit.
b) Count the VVPAT slips of polling station(s) ordered/instructions issued by the
Commission due to improper conduct of mock poll procedure by non-clearance of
mock poll data/slips.
c) Counting of VVPAT slips under Rule 56D of the Conduct of Elections Rules 1961,
if any.
d) Mandatory verification of VVPAT slips of randomly selected 05 polling stations per
Assembly Constituency/each Assembly Segment of Parliamentary Constituency.
e) Further, count the VVPAT paper slips one by one not simultaneously.
f) Every one VVPAT paper slips count mentioned at Step 1 & 2 to be considered as
```

- Repository notes: Section Title: If the RO decides to count the printed paper slips of any polling station(s) on an appeal for; Topic: VVPAT; Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-226

- Evidence ID: `EV-ECI-01-226`
- Source ID: `ECI-01`
- Page Number: 67
- Exact extracted text:

```text
14.11 Sealing of EVMs after counting of votes
After completion of counting, keep all Control Units whether result has been retrieved from it or
not back inside its carrying case and seal the carrying cases once again. The Returning Officer and
Observer should put their signatures on the seal. Allow all candidates and their election agents to
put their signature on the seal. Then keep the Control Unit in the strong room(s).
SEALING OF EVMs AFTER COUNTING OF VOTES
After the counts completion, keep all CU’s used inside the carrying cases and seal the cases once
again by passing a thread through hole provided on the carrying cases using Address Tag showing
the particulars of the election with the seal of the Returning Officer.
```

- Repository notes: Section Title: 14.11 Sealing of EVMs after counting of votes; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-227

- Evidence ID: `EV-ECI-01-227`
- Source ID: `ECI-01`
- Page Number: 67
- Exact extracted text:

```text
NOTE : All seals used on the counting day for sealing of EVMs & VVPATs shall be signed by the RO,
ARO and candidate / Counting agents.
After the counting is over: - EVMs/VVPATs are to be kept AC-wise in Strong Room till the
period of Election petition is over. The Strong room will have:
• Double Lock System
• One key with DEO and other with Dy. DEO
14.12 STORAGE of EVMs & VVPATs after counting of votes:
After completing counting of votes, keep the EVMs and VVPATs containing printed paper slips
in its Drop box in the same strong room. Do not open the Strong room till the completion of
Election Petition (EP) period i.e. till EP list is received from respective High Court.
14.13 STORAGE OF VVPAT PAPER SLIPS AFTER EXPIRY OF PERIOD OF FILING
OF ELECTION PETITIONS:
Every VVPAT used in elections and kept in the custody of the District Election Officer should be
kept untouched, under the standard protocol of security, till confirmation of Election petition
```

- Repository notes: Section Title: 14.11 Sealing of EVMs after counting of votes; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Memory / Storage; Related Findings: HWA-001, MEM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-228

- Evidence ID: `EV-ECI-01-228`
- Source ID: `ECI-01`
- Page Number: 67
- Exact extracted text:

```text
position from the High Court concerned.
After expiry of the period of filing of Election Petitions (EPs) i.e. 45-days from the date of
declaration of result, within 7 days CEO/DEO should ascertain the position of EP from the
concerned High Court and after obtaining the status of EP following action to be taken:
```

- Repository notes: Section Title: 14.11 Sealing of EVMs after counting of votes; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-231

- Evidence ID: `EV-ECI-01-231`
- Source ID: `ECI-01`
- Page Number: 68
- Exact extracted text:

```text
B. In case of any election where election petition has been filed, the following action should
be taken:-
• If the EVMs or Counting of Votes are the subject of the election petition, the EVMs and
VVPATs used at all Polling Stations in the constituency concerned should continue to be
kept in the safe custody of the District Election Officer, till such time the Election Petition is
finally disposed of by the Courts.
```

- Repository notes: Section Title: Page 68; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-232

- Evidence ID: `EV-ECI-01-232`
- Source ID: `ECI-01`
- Page Number: 69
- Exact extracted text:

```text
• If the EVMs or counting of votes are not the subject of the election petition, an application
may be moved to the concerned Court for allowing the EVMs & VVPATs concerned to be
taken out of the strong room for any future election or any other purpose like movement,
physical verification etc.
C. In case VVPATs not involved in any Election Petition/Court Case are stored with
the VVPATs involved in Election Petition/Court Case, the following procedure to be
followed for segregating the VVPATs not involved in any election petition/court case from
the VVPATs involved in EP/Court case:-
• A Notice informing the opening of Strong Room having VVPATs involved in EP/Court Case
as well as non-EP VVPATs, to be given to the petitioners/respondents of the EP/Court
Case and the representatives of all political parties in writing at least 72 hours in advance,
requesting them to remain present at the time of opening of strong room.
• The strong room should be opened in the presence of the District Election Officer,
Petitioners/respondents of the EP/Court case and representatives of Political Parties.
```

- Repository notes: Section Title: • If the EVMs or counting of votes are not the subject of the election petition, an application; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Memory / Storage; Related Findings: MEM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-233

- Evidence ID: `EV-ECI-01-233`
- Source ID: `ECI-01`
- Page Number: 69
- Exact extracted text:

```text
• The VVPATs not involved in any EP/Court Case to be segregated from the VVPATs involved
in EP/Court Case for taking out of the strong room. A list of VVPATs being so taken out
from the strong room to be prepared.
• The VVPATs, which are not involved in any EP/Court Case, should only be taken out of
the Strong room.
• The procedure mentioned above to be followed for taking-out, paper rolls and the printed
paper slips from all such VVPATs, following which the VVPATs are available for any
subsequent deployment/use.
• Videography of the entire process must be recorded and preserved for record.
14.14 Storage of EVMs and VVPATs in Educational Institutional
• Where EVMs and VVPATs are stored in any School/Educational Institution due to Election
Petition and where the educational institution has requested to vacate the same, the Chief
Electoral Officers shall immediately file an application before the Court concerned for
shifting EVMs and VVPATs from School/Educational Institution to alternate storage
```

- Repository notes: Section Title: • If the EVMs or counting of votes are not the subject of the election petition, an application; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Memory / Storage; Related Findings: MEM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-234

- Evidence ID: `EV-ECI-01-234`
- Source ID: `ECI-01`
- Page Number: 69
- Exact extracted text:

```text
place (warehouse). The application should contain the purpose of vacation of School/
Educational Institution and also the following protocol to be followed for shifting of EP
blocked EVMs/VVPATs:
(a) A Notice informing the opening of strong room having EVMs/VVPATs involved in EP
shall be given to the petitioner(s) and respondent(s) of the EP in writing atleast 48 hours in
advance, requesting them to remain present at the time of opening of the strong room.
(b) The strong room shall be opened in the presence of the District Election Officer and
Petitioner(s)/Respondent(s) of the EP.
```

- Repository notes: Section Title: • If the EVMs or counting of votes are not the subject of the election petition, an application; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Memory / Storage; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-239

- Evidence ID: `EV-ECI-01-239`
- Source ID: `ECI-01`
- Page Number: 72
- Exact extracted text:

```text
3. Transportation of VVPATs
• Lock paper roll when transporting the VVPAT from one place to another
4. Dispersal
Do not switch on the VVPAT in broad daylight at the time of dispersal as the VVPAT may
go into error mode.
5. Mock-Poll on Poll Day
• Not pressing the CLOSE button of CU after mock-poll.
• Not matching the mock-poll result of the CU with the VVPAT Paper Slips.
• Not removing the mock-poll paper slips from VVPAT
• Non-deletion of mock-poll data from the Control Unit.
• When setting up the EVMs and VVPATs in the polling station, the VVPAT should be
positioned so as to avoid direct light from falling on it.
• Do not position the VVPAT near an open window or directly under a bulb or halogen
lamp.
```

- Repository notes: Section Title: CHAPTER - 16; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-240

- Evidence ID: `EV-ECI-01-240`
- Source ID: `ECI-01`
- Page Number: 73
- Exact extracted text:

```text
6. During Poll
• Conducting mock poll, in case of replacement of VVPAT only as Mock poll is not
required to be conducted in case of only VVPAT being replaced.
• In case of non-functioning of CU or BU replacing only CU or BU. In such case both BU
and CU alongwith VVPAT shall be replaced.
• Non-pressing of CLOSE Button after completion of Poll.
• Damaging any seal of BU/CU/VVPAT.
7. General
• Do not repeatedly switch ON and OFF the VVPAT as it will deplete the battery as well
as paper roll.
• Switch OFF the CU when connecting or disconnecting the EVMs/VVPATs and do not
pull the cable for disconnecting.
• In case of M3 VVPAT, there is no VSDU and VVPAT status will be displayed on the
CU Display Panel.
```

- Repository notes: Section Title: 6. During Poll; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-250

- Evidence ID: `EV-ECI-01-250`
- Source ID: `ECI-01`
- Page Number: 78
- Exact extracted text:

```text
Returning Officer
(Counting of Votes)
• On counting day, Strong Rooms are opened in the presence of Candidates/their Agents
and Observers of the ECI.
• Counting of Votes is done in the presence of Candidates/their Agents and Observers of
the ECI.
• After counting of votes EVMs/VVPATs are sealed and stored in Strong Rooms.
```

- Repository notes: Section Title: Retention of Polled Data in EVMs; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Memory / Storage; Related Findings: HWA-001, MEM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-260

- Evidence ID: `EV-ECI-01-260`
- Source ID: `ECI-01`
- Page Number: 81
- Exact extracted text:

```text
from going to the polling station or a place fixed for the poll to cast his vote;
(d) seizure of a place for counting of votes by any person or persons, making the counting
authorities surrender the ballot papers or voting machines and the doing of anything which
affects the orderly counting of votes;
(e) doing by any person in the service of Government, of all or any of the aforesaid activities or
aiding or conniving at, any such activity in the furtherance of the prospects of the election
of a candidate.]
```

- Repository notes: Section Title: polling station or at a place fixed for the poll, the returning officer shall forthwith report the; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-262

- Evidence ID: `EV-ECI-01-262`
- Source ID: `ECI-01`
- Page Number: 82
- Exact extracted text:

```text
(d) the manner in which votes are to be given by a presiding officer, polling officer, polling agent
or any other person, who being an elector for a constituency is authorised or appointed for
duty at a polling station at which he is not entitled to vote;
(e) the procedure to be followed in respect of the tender of vote by a person representing
himself to be an elector after another person has voted as such elector;
[(ee) the manner of giving and recording of votes by means of voting machines and the procedure
as to voting to be followed at polling stations where such machines are used;]
(f) the procedure as to voting to be followed at elections held in accordance with the system of
proportional representation by means of the single transferable vote;
(g) the scrutiny and counting of votes including cases in which a recount of the votes may be
made before the declaration of the result of the election;
[(gg) the procedure as to counting of votes recorded by means of voting machines;]
(h) the safe custody of 3[ballot boxes, voting machines], ballot papers and other election papers,
the period for which such papers shall be preserved and the inspection and production of
```

- Repository notes: Section Title: (d) the manner in which votes are to be given by a presiding officer, polling officer, polling agent; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-269

- Evidence ID: `EV-ECI-01-269`
- Source ID: `ECI-01`
- Page Number: 85
- Exact extracted text:

```text
presiding officer shall affix his own signature on the paper seal and obtain thereon the
signature of such of the polling agents present as the desirous of affixing the same.
(4) The presiding officer shall thereafter fix the paper seal so signed in the space meant therefore
in the control unit of the voting machine and shall secure and seal the same.
(5) The seal used for securing the control unit shall be fixed in such manner that after the unit
has been sealed, it is not possible to press the “result button” without breaking the seal.
(6) The control unit shall be closed and secured and placed in full view of the presiding officer
and the polling agents and the balloting unit placed in the voting compartment.
(7) Where the printer for paper trail is used, the printer shall also be kept along with the
balloting unit in the voting compartment and shall be connected to the EVM in the
manner as directed by the Election Commission.
49L. Procedure for voting by voting machines. —
(1) Before permitting an elector to vote, the polling officer shall—
(a) Record the electoral roll number of the elector as entered in the marked copy of the electoral
```

- Repository notes: Section Title: presiding officer shall affix his own signature on the paper seal and obtain thereon the; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-282

- Evidence ID: `EV-ECI-01-282`
- Source ID: `ECI-01`
- Page Number: 89
- Exact extracted text:

```text
49V. Transmission of voting machines, etc., to the returning officer.—
(1) The presiding officer shall then deliver or cause to be delivered to the returning officer at
such place as the returning officer may direct,—
(a) the voting machine;
(b) the account of votes recorded in Form 17C;
(c) the sealed packets referred to in rule 49U; and
(d) all other papers used at the poll. 80
(2) The returning officer shall make adequate arrangements for the safe transport of the voting
machine, packets and other papers for their safe custody until the commencement of the
counting of votes.
49X. Closing of voting machine in case of booth capturing.—Where the presiding officer
is of opinion that booth capturing is taking place at a polling station or at a place fixed for
the poll, he shall immediately close the control unit of the voting machine to ensure that
no further votes can be recorded and shall detach the balloting that from the control unit.]
```

- Repository notes: Section Title: 49W. Procedure on adjournment of poll.—; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-284

- Evidence ID: `EV-ECI-01-284`
- Source ID: `ECI-01`
- Page Number: 89
- Exact extracted text:

```text
66A. Counting of votes where electronic voting machines have been used.—
In relation to the counting of votes at a polling station, where voting machine has been used,—
(i) the provisions of rules 50 to 54 and in lieu of rules 55, 56 and 57, the following rules shall
respectively apply, namely:—
```

- Repository notes: Section Title: 49W. Procedure on adjournment of poll.—; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-286

- Evidence ID: `EV-ECI-01-286`
- Source ID: `ECI-01`
- Page Number: 90
- Exact extracted text:

```text
56C. Counting of votes.—
(1) After the returning officer is satisfied that a voting machine has in fact not been
(2) tampered with, he shall have the votes recorded therein counted by pressing the appropriate
button marked “Result” provided in the control unit whereby the total votes polled and votes
polled by each candidate shall be displayed in respect of each such candidate on the display
panel provided for the purpose in the unit.
(3) As the votes polled by each candidate are displayed on the control unit, the returning officer
shall have,—
(a) the number of such votes recorded separately in respect of each candidate in Part II on
Form 17C;
Provided that the test vote recorded, if any, for a candidate, as per item 5 in Part I of
Form 17C, shall be subtracted from the number of votes recorded for such candidate
as displayed on the control unit.
(b) Part II of Form 17C completed in other respects and signed by the counting supervisor and
```

- Repository notes: Section Title: 56C. Counting of votes.—; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-287

- Evidence ID: `EV-ECI-01-287`
- Source ID: `ECI-01`
- Page Number: 90
- Exact extracted text:

```text
also by the candidates or their election agents or their counting agents present; and
(c) corresponding entries made in a result sheet in Form 20 and the particulars so entered in the
result sheet announced.
“56D Scrutiny of paper trail-
(1) Where printer for paper trail is used, after the entries made in the result sheet are
announced, any candidate, or in his absence, his election agent or any of his counting
```

- Repository notes: Section Title: 56C. Counting of votes.—; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-335

- Evidence ID: `EV-ECI-01-335`
- Source ID: `ECI-01`
- Page Number: 122
- Exact extracted text:

```text
Annexure - 15
Report on Arrangement at Counting Centre
Name of State:
Name of District:
No. & Name of AC:
Address of Counting Centre visited:
I have visited the above mentioned Counting Centre on …………. All necessary arrangements
at the Counting Centre have been made for counting of votes of the ongoing General/Bye-
election…………………………………………………………………………………. It is
also submitted that Commissions instructions on the arrangement at counting centre have been
complied with. It is further certified that:
If No, remarks
S. No. Particulars Status
thereon
```

- Repository notes: Section Title: 1. Whether Counting Hall is spacious to accommodate infrastructure, officials Yes/No; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-363

- Evidence ID: `EV-ECI-01-363`
- Source ID: `ECI-01`
- Page Number: 136
- Exact extracted text:

```text
Annexure - 22
HANDLING OF CU-BU-VVPAT FAILURES/ERRORS DURING POLL
PREPARATION OF POLLING OFFICIALS FOR FAULT HANDLING-
SUGGESTIONS
Certain contingencies may arise during the polling process which may require certain actions.
These are as follows: -
a. In case the CU or the BU does not work properly: (i) Switch off the CU and don’t switch
it on again (ii) Replace the complete set of EVM and VVPAT by another set of BU, CU
and VVPAT (iii)However, in such case only one vote to each contesting candidate
including NOTA should be polled in the mock poll. (iv) Continue the poll with the new
EVM set, after clearing mock poll data and printed paper slips from VVPAT Drop Box.
b. In case Display Panel of the CU displays “Link Error”: (i) Check that the cable
connections are proper by visual inspection (don’t remove and reconnect the connectors);
(ii) If “Link Error” still persists, replace the complete set of EVM and VVPAT.
```

- Repository notes: Section Title: Page 136; Topic: VVPAT; Hardware Description; Testing / Preparation; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-008

- Evidence ID: `EV-MISC-01-008`
- Source ID: `MISC-01`
- Page Number: 7
- Exact extracted text:

```text
02 Conduct of Election Rules,
Rule 49A to 49X- Voting by EVM,
Counting of Votes recorded in EVM-
Rule– 50-61, 66A
```

- Repository notes: Section Title: Legal Provisions for the Use of EVM-VVPAT; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-044

- Evidence ID: `EV-MISC-01-044`
- Source ID: `MISC-01`
- Page Number: 33
- Exact extracted text:

```text
Returning/Assistant Returning Officer
(Counting of Votes)
```

- Repository notes: Section Title:  On counting day Strong Rooms are opened in the presence; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-045

- Evidence ID: `EV-MISC-01-045`
- Source ID: `MISC-01`
- Page Number: 33
- Exact extracted text:

```text
 On counting day Strong Rooms are opened in the presence
of Candidates/their Agents and Observers of the ECI.
 Counting of Votes is done in the presence of
Candidates/their Agents and Observers of the ECI.
 After counting of votes, the power pack of CU will be
removed, and VVPAT slips will be kept in black envelop
then EVMs are sealed and stored in Strong Rooms.
```

- Repository notes: Section Title:  On counting day Strong Rooms are opened in the presence; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Memory / Storage; Related Findings: HWA-001, MEM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-058

- Evidence ID: `EV-MISC-01-058`
- Source ID: `MISC-01`
- Page Number: 41
- Exact extracted text:

```text
Opening & Sealing 1
2 First Level Check (FLC)
& Candidate Setting
of EVM Warehouses
& Strong-rooms
3 List of EVMs after 1st & 2nd
randomization shared
Conduct mock poll
and receive mock
poll results 5 4 Sign on Paper Seals on
EVMs after all processes Participation
During FLC
```

- Repository notes: Section Title: Opening & Sealing 1; Topic: Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Memory / Storage; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-062

- Evidence ID: `EV-MISC-01-062`
- Source ID: `MISC-01`
- Page Number: 44
- Exact extracted text:

```text
C. Petition Period: After Counting of Votes to confirmation of
Election Petition Period
```

- Repository notes: Section Title: 1. Storage; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-107

- Evidence ID: `EV-MISC-01-107`
- Source ID: `MISC-01`
- Page Number: 74
- Exact extracted text:

```text
Candidate Setting in Control Units:
1) Install new Power Pack in CU.
2) Connect cable of VVPAT with CU and cable of BU with VVPAT.
3) Unlock Paper Roll knob of VVPAT (Rotate to “Working Position)
4) Switch ON the CU.
5) Press Candidate Set button of CU. Display Panel of CU shows Set
Candidate.
6) Press last candidate button (NOTA button) of BU to set candidate in CU.
7) Mock Poll with one vote to each candidate to check that the VVPAT is
printing the paper slips accurately.
8) Switch off the CU.
9) Seal the latches of paper roll compartment of VVPAT and Battery &
Candidate Set compartments of CU using thread seals and address tags.
10) Allow the candidates/their agents to affix their signatures with party
```

- Repository notes: Section Title: Candidate Setting in Control Units:; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-108

- Evidence ID: `EV-MISC-01-108`
- Source ID: `MISC-01`
- Page Number: 75
- Exact extracted text:

```text
When Candidate Set button is pressed, if the digit display panel shows the words
INVALID , It signifies that the data relating to some previous operation is in the EVM.
```

- Repository notes: Section Title: EVM – Candidates Setting; Topic: Hardware Description; Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-110

- Evidence ID: `EV-MISC-01-110`
- Source ID: `MISC-01`
- Page Number: 75
- Exact extracted text:

```text
Thereafter, press Result button and wait till END is displayed
```

- Repository notes: Section Title: EVM – Candidates Setting; Topic: Hardware Description; Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-138

- Evidence ID: `EV-MISC-01-138`
- Source ID: `MISC-01`
- Page Number: 95
- Exact extracted text:

```text
 Not matching the mock-poll result of the CU with the VVPAT
Paper Slips.
```

- Repository notes: Section Title:  Not pressing the CLOSE button of CU after mock-poll.; Topic: VVPAT; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-142

- Evidence ID: `EV-MISC-01-142`
- Source ID: `MISC-01`
- Page Number: 96
- Exact extracted text:

```text
General
 Do not repeatedly switch ON and OFF the VVPAT as it will deplete the battery
as well as paper roll.
 Switch OFF the CU when connecting or disconnecting the EVMs/VVPATs and
do not pull the cable for disconnecting.
 In case of M3 VVPAT, there is no VSDU and VVPAT status will be displayed
on the CU Display Panel.
```

- Repository notes: Section Title: Page 96; Topic: VVPAT; Hardware Description; Communication; Related Findings: HWA-001, COM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-02-003

- Evidence ID: `EV-MISC-02-003`
- Source ID: `MISC-02`
- Page Number: 5
- Exact extracted text:

```text
[7h » —---—
Chapter/Para No. Description Page No. |
CHAPTER- 1 INTRODUCTION
1-5 Preliminary |
6-7 Opening of Carrying Cases 3
8 Inspection 5
9-16 Ballot Unit 4 |
17-26 Control Unit 7
27 Display Panel 11
28 Beep Tones 14
CHAPTER-2 FUNCTION OF BUTTONS / SWITCHES
1-2 Ballot Unit 15 |
5-10 Control Unit 15
CHAPTER-3 COMMISSIONING OF EVM BY RETURNING OFFICER
```

- Repository notes: Section Title: Page 5; Topic: Hardware Description; Testing / Preparation; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-006

- Evidence ID: `EV-MISC-02-006`
- Source ID: `MISC-02`
- Page Number: 6
- Exact extracted text:

```text
Chapter/Para No. Description Page No.
14 Procedure during Poll Po Yo)
15-18 Procedure at the close of Poll 34
CHAPTER-5 PROCEDURE AT THE COUNTING PLACE
```

- Repository notes: Section Title: A Prior to the Date of Poll (At the Returning Officer’s Headquarters) 41 ,; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-007

- Evidence ID: `EV-MISC-02-007`
- Source ID: `MISC-02`
- Page Number: 6
- Exact extracted text:

```text
I Preliminary 37
2-12 Counting Procedure 37
APPENDIX. SUMMARY OF OPERATIONS
```

- Repository notes: Section Title: A Prior to the Date of Poll (At the Returning Officer’s Headquarters) 41 ,; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-030

- Evidence ID: `EV-MISC-02-030`
- Source ID: `MISC-02`
- Page Number: 15
- Exact extracted text:

```text
og] be af = ott =
: SS
19. The Display section consists of two lamps, ‘ON’ and ‘BUSY’, and a display panel,
which consists of twenty four red coloured seventeen segment alpha-numeric
characters in two equal rows (Fig. 13). The functions of the lamps and the display
panel are explained in Paras 25, 26 and 27 of this Chapter.
20. The Candidate Set section (Fig. 8) houses a power pack compartment and a ‘Cand.
Set’ button compartment. This section has a cover which opens from left to right.
On opening its cover by pressing the latch on the left-hand side, two compartments
are seen. The power pack compartment is on the left side of the Candidate Set
| section and is for fixing the power pack. The ‘Cand. Set’ button compartment on the
right side is covered with a flap which opens from left to right and can be sealed by
thread seal (Fig. 8(A)). In this compartment, a black ‘Cand. Set’ button is located. _
The Candidate Set section (the outer door) can be closed and sealed by thread seal.
```

- Repository notes: Section Title: THREAD SEAL; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-033

- Evidence ID: `EV-MISC-02-033`
- Source ID: `MISC-02`
- Page Number: 16
- Exact extracted text:

```text
. =
« Bix
21. Top cover of the result section has an elliptical aperture covered by a flap on the left
hand side under which the ‘Close’ button is located. The left portion of the result
section houses a black ‘Close’ button and the right portion has an inner compartment
with its own door (Fig. 9).
| —@ INNER COMPARTMENT
| _—
= =>
—_— DOOR
ee Real
‘ eae oc ees PF RESULT BUTTON
CLOSE BUTTON <«——1— oe en. ‘ ‘
J ’ press rent Be
```

- Repository notes: Section Title: through the holes which are marked ‘Result’ and ‘Print’ and pressing the latches and; Topic: Hardware Description; Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-039

- Evidence ID: `EV-MISC-02-039`
- Source ID: `MISC-02`
- Page Number: 18
- Exact extracted text:

```text
I ’ —
oe BM
‘BUSY’ Lamp
26. The red ‘Busy’ Lamp is located at the right corner of the Display section. It glows
RED, when the ‘Ballot’ button is pressed by the polling official to enable the voter to
cast his / her vote. It goes off when the voter has recorded his / her vote (Fig. 13).
/
i > -Busy’ Lamp
ON Busy
FIG. 15 View of Display Section
|
|
| DISPLAY PANEL
| 27. Display panel displays the data on two rows each having 12 characters.
```

- Repository notes: Section Title: (c) Indicates the Control Unit is not fit for use; Topic: Hardware Description; Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-040

- Evidence ID: `EV-MISC-02-040`
- Source ID: `MISC-02`
- Page Number: 18
- Exact extracted text:

```text
| Various types of display which appear on this display panel and what these mean are
indicated below :
(a) = Indicates ‘Link Error’ of first BU, i.e., inter-
io? _ -
LINK ERROR | connecting cable is missing, snapped or when
. only one Ballot Unit is used, ‘Slide Switch’
in that unit has not been set to position ‘1°
or when more than one Ballot Units are
used, those units have not been linked in ;
the proper order as explained in Para 8 of F
. Chapter-5
(b) PO n Indicates any of the candidates’ buttons in
ESSE D the first Ballot Unit is kept pressed or
CRAOR- H jammed .
```

- Repository notes: Section Title: (c) Indicates the Control Unit is not fit for use; Topic: Hardware Description; Communication; Manufacturing / Firmware; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-051

- Evidence ID: `EV-MISC-02-051`
- Source ID: `MISC-02`
- Page Number: 21
- Exact extracted text:

```text
Time Initializer Unit provided to the Commission (Procedure
is given at Appendix H). 1
| 5. The RTC (Real Time Clock) runs on a Lithium - Ion (that is not
| rechargeable) coin cell battery placed inside the Control unit!
i (on the Control Unit).
| 6. Lithium Battery has to be changed once in 5 years. :
| BEEP TONES ; |
| 28. Whenever the Control Unit displays any information a buzzer in the Unit gives
a ‘beep’ sound. As explained below, the duration of the ‘beep’ sound varies
| according to the nature of information displayed :
(a) A ‘beep’ of not less than 5 seconds after a voter casts his / her vote.
(b) A ‘beep’ of 2 seconds, after any change in the information as indicated in
the display panel, for example, when displaying total, candidate set,
individual results, etc.
```

- Repository notes: Section Title: Time Initializer Unit provided to the Commission (Procedure; Topic: Hardware Description; Vote Recording / Counting; Manufacturing / Firmware; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-066

- Evidence ID: `EV-MISC-02-066`
- Source ID: `MISC-02`
- Page Number: 23
- Exact extracted text:

```text
* Total number of votes polled
° Votes polled for each candidate sequentially. ,
After the above display, the display panel will show the word ‘END’. The
all result can be seen any number of times by pressing this button. If the
‘ result is seen for the second time, the display sequence will start with
‘Poll result with date’ and terminate with ‘END’.
Print Button (Fig. 10)
9a. This button is used for printing the result data. A special gadget is to be attached at
Data Interface connector at rear side of CU for printing. When the ‘Print’ button is
pressed, the CU displays ‘PRINTING’. For printing result data, the result has to be
seen atleast once.
10. It is essential to note and fully comprehend the proper sequence in which the various ;
buttons of Control Unit have to be operated. Such proper sequence is shown :
|
```

- Repository notes: Section Title: * Total number of votes polled; Topic: Hardware Description; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-086

- Evidence ID: `EV-MISC-02-086`
- Source ID: `MISC-02`
- Page Number: 31
- Exact extracted text:

```text
NOTE : If, however, the display panel shows the word ‘INVALID’, it signifies that
the data relating to some previous operation is in the machine. In such :
situation, the previous data has to be cleared for setting the number of ,
contesting candidates. For this purpose, press the ‘Close’ button and
```

- Repository notes: Section Title: CANDIDATE --; Topic: Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-087

- Evidence ID: `EV-MISC-02-087`
- Source ID: `MISC-02`
- Page Number: 31
- Exact extracted text:

```text
, wait till all the displays (including the display ‘POLL CLOSED’) appears
on the display panels. Thereafter, press the ‘Result’ button. Wait till
display ‘End’ appears. Thereafter press the ‘Ciear’ button for clearing
the machine again wait till the display ‘END’ appears and then press
‘CAND. SET’ button. ‘SET CANDIDATE - —’ will now be displayed
on the display panel.
```

- Repository notes: Section Title: CANDIDATE --; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-088

- Evidence ID: `EV-MISC-02-088`
- Source ID: `MISC-02`
- Page Number: 31
- Exact extracted text:

```text
(d) When the letters ‘ SET CANZIDATE - —” start flashing on the display panel on
the Control Unit, press the candidate’s button against the last contesting candidate |
in the Ballot Unit. For example, if there are nine contesting candidates, press the :
9" candidate’s button. On that button being pressed, the display panel will
```

- Repository notes: Section Title: CANDIDATE --; Topic: Hardware Description; Testing / Preparation; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-093

- Evidence ID: `EV-MISC-02-093`
- Source ID: `MISC-02`
- Page Number: 33
- Exact extracted text:

```text
| 2. The Ballot Unit is already duly prepared in all respects and no further preparations of
i this unit is required on the date of poll, except that its interconnecting cable has to be
| plugged in to the Control Unit. Further, the Presiding Officer has to check that :
} (a) The ballot paper is properly fixed in the ballot display panel under the ballot paper
screen, and
(b) The two seals put by the Returning Officer at the top and the bottom portions on
| the right hand side are intact.
CONTROL UNIT
3. The Presiding Officer should check that the seal put by the Returning Officer on the
Candidate Set section on the left side is intact.
4. Thereafter, he / she should open the bottom compartment of the unit as explained in
_— Para 24 of Chapter-1 and take the following steps :
' (a) Connect the Ballot Unit to the Control Unit by plugging the connector of the
| interconnecting cable in the socket in the said compartment as explained in Para
```

- Repository notes: Section Title: | 2. The Ballot Unit is already duly prepared in all respects and no further preparations of; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-095

- Evidence ID: `EV-MISC-02-095`
- Source ID: `MISC-02`
- Page Number: 34
- Exact extracted text:

```text
6. Thereafter, the door of the inner compartment of the Result Section should be opened
by inserting the thumb and a finger through the two apertures above the ‘Result’ and
‘Print’ buttons and then pressing the inner latches simultaneously, slightly inwards
(Fig. 10). In no case, this inner door should be forced open without releasing the
latches in the manner described above, to avoid any damage to this most vital
compartment.
7. After opening the inner compartment, all counts should be set to ‘0’ and for this
| purpose, press the ‘Clear’ button. This operation takes about 14 seconds and the |
| buzzer is ON during this clearing process. On pressing this button, the Display Panel will
start displaying the following information sequentially : |
HELE TING ;
POLLED vOTES
conn ae
CANT DA} ES (If the machine is set for 9 candidates)
```

- Repository notes: Section Title: 6. Thereafter, the door of the inner compartment of the Result Section should be opened; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-097

- Evidence ID: `EV-MISC-02-097`
- Source ID: `MISC-02`
- Page Number: 35
- Exact extracted text:

```text
ij - 0 EE
- 28 -
CANDIDATE -86
POTES -
CANDIDATE-@7
POTES -@
CANDIDATE -Be
VOTES -B
CANILTIATE-~OS
VOTES -@
(Every indication is followed by a beep sound)
NOTE : The unit should not be switched ‘OFF’ during the clear operation. It is
advisable to switch ‘OFF’ the unit after the completion of all the display
messages. If on pressing the ‘Clear’ button, the Display Panel does not
```

- Repository notes: Section Title: Page 35; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-098

- Evidence ID: `EV-MISC-02-098`
- Source ID: `MISC-02`
- Page Number: 35
- Exact extracted text:

```text
display the information as indicated above, it means that some of the
earlier operations needed for clearing the machine have not been per-
formed. To clear the machines, ensure that Ballot Unit and Control Unit
have been appropriately linked. Press the ‘Close’ button and thereafter
press ‘Result’ button. Now press the ‘Clear’ button. The Display Panel :
will start displaying the information as indicated above. ‘
i 8. The display of the above information on the Display Panel is for showing it to the Polling |
agents present at the polling station that no votes are already recorded in the machine. |
MOCK POLL
9. After demonstrating as above that no votes are already recorded in the machine, a
mock poll should be held by recording some votes. For that purpose, perform the
following operations :
| ° ]
```

- Repository notes: Section Title: Page 35; Topic: Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-101

- Evidence ID: `EV-MISC-02-101`
- Source ID: `MISC-02`
- Page Number: 37
- Exact extracted text:

```text
| - 30 -
i iy Se I
| TOTAL POLLED (If the number of polled votes is
| 200)
VOTES —- 288
POLL CLOSED
NOTE : Subject to availability of time, there is no objection to permit the
recording of more / less votes at mock poll. It is also not necessary
that the number of votes recorded for each candidate should be
| the same. :
(g) Now, press the button marked ‘Result’ in the Result section. On that button
_ being pressed, the Display Panel will start showing the following information
sequentially :
COMPUTING
```

- Repository notes: Section Title: Page 37; Topic: Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-118

- Evidence ID: `EV-MISC-02-118`
- Source ID: `MISC-02`
- Page Number: 41
- Exact extracted text:

```text
(d) When this button is pressed, the display panel will show the following information
```

- Repository notes: Section Title: (a) Open the compartment at the rear of the Control Unit in the manner as explained; Topic: Hardware Description; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-120

- Evidence ID: `EV-MISC-02-120`
- Source ID: `MISC-02`
- Page Number: 42
- Exact extracted text:

```text
| polling station as displayed in the display panel.
| (/ Replace the black plastic flap attached with the Result section over the ‘Close’
| button.
(g) Switch OFF the EVM by pushing the power switch to ‘OFF’ position.
(h) Close the rear compartment.
NOTE : In the exceptionally odd case, if the last voter chooses not to record
his / her vote after the ‘Ballot’ button has been pressed to allow him
/ her to vote or in the case of an inadvertent pressing of the ‘Ballot’
button when there is no voter left to record his / her vote at the close
, of the poll, the ‘Busy’ lamp will be seen glowing RED. In such a case
when the interconnecting cable is removed as indicated at (b) above,
the ‘Busy’ lamp will stop glowing RED and the operations (c) to (h)
above, should be performed thereafter, for closing the EVM so that no
further recording of votes in the machine is possible.
```

- Repository notes: Section Title: | polling station as displayed in the display panel.; Topic: Hardware Description; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-121

- Evidence ID: `EV-MISC-02-121`
- Source ID: `MISC-02`
- Page Number: 42
- Exact extracted text:

```text
L 16. Put back the Ballot Unit and Control Unit in their respective carrying cases.
17. (a) Seal the carrying cases by passing the thread through the two holes provided for
the purpose on both sides of the carrying cases and put thread seal on the
} prescribed address tag showing the particulars of the polling station with the
```

- Repository notes: Section Title: | polling station as displayed in the display panel.; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-126

- Evidence ID: `EV-MISC-02-126`
- Source ID: `MISC-02`
- Page Number: 44
- Exact extracted text:

```text
COUNTING PROCEDURE
2. At the counting place, only the Control Unit is required for ascertaining the
result of poll at the polling station at which that EVM was used. The Ballot Unit
is not required. Nevertheless, the Ballot Unit received from the polling stations
should be kept along with the Control Units polling station wise at the storage
centre as is done in the case of the polled ballot boxes received from the
polling stations. However, as mentioned above, only Control Unit of the EVM
may be taken to the counting hall from the place of storage. The Ballot Unit
may be taken to the counting hall only where a demand is made for its
inspection by any candidate or his / her election agent.
3. Take out the Control Unit from its carrying case after examining the seals
thereon and removing the same. Thereafter, place the Control Unit on the
counting table and examine the seals on the Candidate Set section and Result
section and remove the outer seal of the Result section. Thereafter, open the
```

- Repository notes: Section Title: COUNTING PROCEDURE; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Memory / Storage; Related Findings: HWA-001, MEM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-127

- Evidence ID: `EV-MISC-02-127`
- Source ID: `MISC-02`
- Page Number: 44
- Exact extracted text:

```text
. cover of the Result section. On opening the cover of Result section, one green
paper shall be visible through the two apertures of the compartment of the
‘Result’ and ‘Print’ buttons underneath.
NOTE: Do not break / open the seal of special tag of inner ‘Result’
section compartment. :
In the case of Control Unit of EVM, the green paper seal is the only vital seal.
} If this green paper seal is intact, the Control Unit could not have been
tampered with and the recording of the votes by the machine could not be
affected in any manner. If any of the other seals, that is to say, the seals on the
1 carrying case of the Control Unit or the seals on the Candidate Set section or
on the Result section are found damaged but the green paper seal is intact,
the result of the poll at the polling stations can be ascertained. In view of the
```

- Repository notes: Section Title: COUNTING PROCEDURE; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-131

- Evidence ID: `EV-MISC-02-131`
- Source ID: `MISC-02`
- Page Number: 46
- Exact extracted text:

```text
_ ——— = —— a *
-39 -
CANDIDATE -
FOTES -@
CANDIDATE -'G
VOTES - SY
|
i}
In more than one day polling, the ‘RESULT’ display is as follows :
LCUMPUT ING
RESULT
POLL RESULT
DAY S OF POLL
Ply 8!-82-87
```

- Repository notes: Section Title: Page 46; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-134

- Evidence ID: `EV-MISC-02-134`
- Source ID: `MISC-02`
- Page Number: 47
- Exact extracted text:

```text
the ‘Result’ button for the first time the display sequence starts with ‘COMPUTING
RESULT’. On successive operation of ‘RESULT’ button, the sequence will start with
‘POLL RESULT’ with date.
8. Switch OFF the unit by pushing the power switch in the bottom compartment to ‘OFF’.
position. Close the compartment.
```

- Repository notes: Section Title: the ‘Result’ button for the first time the display sequence starts with ‘COMPUTING; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-149

- Evidence ID: `EV-MISC-02-149`
- Source ID: `MISC-02`
- Page Number: 50
- Exact extracted text:

```text
wih »
(c) At The Close of Poll
1. Remove the blue rubber cap attached with Result section over the ‘Close’
button.
| 2. Press the ‘Close’ button.
3. Press the ‘Total’ button and note the total number of votes polled till close of
poll.
4, Replace the black rubber cap attached with Result section over the ‘Close’
button. |
}
5. Open the rear compartment and switch ‘OFF’ the unit. Disconnect the |
interconnecting cable. |
ji
6. Pack both the Control Unit and Ballot Unit and seal both the carrying cases. |
```

- Repository notes: Section Title: C. DAY OF COUNTING (AT THE COUNTING PLACE); Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-151

- Evidence ID: `EV-MISC-02-151`
- Source ID: `MISC-02`
- Page Number: 50
- Exact extracted text:

```text
. 1
" D. DEFECTS AND REMEDIES
“sipnsansommnnmrnarsne ser enteric josnmantnntasan sane nsoeaen mmr |
|
Sl. Nature of Defect Reasons Remedy
Nos.
ir rT
kL. ON lamp does not glow Power pack is not fixed Insert the power pack properly |
4 when the EVM is switched _ properly or is low. or replace the power pack with |
‘ON’. - anew one.
2. No ‘beep’ sound and The Control Unit is Replace the Control Unit with |
) display indication when defective and not fit the good one and report to ; :
the EVM is switched ‘ON’. for use. BEL. :
!
```

- Repository notes: Section Title: C. DAY OF COUNTING (AT THE COUNTING PLACE); Topic: Hardware Description; Testing / Preparation; Manufacturing / Firmware; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-157

- Evidence ID: `EV-MISC-02-157`
- Source ID: `MISC-02`
- Page Number: 52
- Exact extracted text:

```text
- 45 -
—_— Te eSsS—sesesesesesh
Sl. Nature of Defect Reasons Remedy
Nos.
ee
; 8. When the Presiding Officer Some voter must have Go inside the voting compart- i
presses the ‘Ballot’ button, left one of the buttons ment and gently press all the i
the ‘Busy’ lamp does not _ in the Ballot Unit buttons once. The pressed
: glow. Instead ‘Pressed pressed or jammed and __ button will resume its original
Error’ appears on the this may not be coming _ position and ‘Pressed Error’
Display Panel and a short _ back to its original display ‘Beep’ sound will not i
interrupted and ‘beep’ position. recur. Normal voting can be i
sound is heard. continued by pressing the 4
‘Ballot’ Button. i
```

- Repository notes: Section Title: Page 52; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-158

- Evidence ID: `EV-MISC-02-158`
- Source ID: `MISC-02`
- Page Number: 52
- Exact extracted text:

```text
ij
9. Display panel indicates Power pack is not fitted —_ Insert the power pack properly.
reese ees =~ after properly. Power pack Replace the Power pack speci-
accepting any key may be drained. ally supplied for EVM. H
operation. }
|
E. DOS AND DON’TS
Dos
1. Read the manual carefully before operating the EVM.
2. Press the latches gently and in the manner specified.
5. Protect the EVM from dust, heat, rain, fire and other such hazardous environ-
ments. '
4. Use the power pack specially supplied by the Election Commission of India .
(ECI). :
```

- Repository notes: Section Title: Page 52; Topic: Hardware Description; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-004

- Evidence ID: `EV-MISC-03-004`
- Source ID: `MISC-03`
- Page Number: 6
- Exact extracted text:

```text
Chapter/Para No. Description Page No.
CHAPTER-1 INTRODUCTION
1-10 Preliminary I
11-12 Opening of Carrying Cases 3
13 Inspection 3
14-21 Ballot Unit 4
22-32 Control Unit 7
33 Display Panel 11
34 Beep Tones 28
CHAPTER-2 FUNCTION OF BUTTONS / SWITCHES
1-2 Ballot Unit 29
3-11 Control Unit 29
CHAPTER-S COMMISSIONING OF EVM BY RETURNING OFFICER
I Preliminary 32
```

- Repository notes: Section Title: 2-3 Ballot Unit 52; Topic: Hardware Description; Testing / Preparation; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-007

- Evidence ID: `EV-MISC-03-007`
- Source ID: `MISC-03`
- Page Number: 7
- Exact extracted text:

```text
CONTENTS (Contd..)
Chapter/Para No. Description Page No.
CHAPTER-5 PROCEDURE AT THE COUNTING PLACE
1 Preliminary 59.
2-15 Counting Procedure 59
APPENDIX SUMMARY OF OPERATIONS
A Prior to the Date of Poll (At the Returning Officer's Headquarters} 64
B Day of Poll (At the Polling Station) 65
9 Day of Counting (At the Counting Place) 66
Db Defects and Kemedies 66
E Dos and Don'ts 68
F Storage of EVMs 69
G Disposal of EVMs 70
|
```

- Repository notes: Section Title: Page 7; Topic: Vote Recording / Counting; Memory / Storage; Related Findings: MEM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-027

- Evidence ID: `EV-MISC-03-027`
- Source ID: `MISC-03`
- Page Number: 15
- Exact extracted text:

```text
eo OO — 0 eS .rltC
og
-B-
24. The Display section consists of two lamps, ‘ON’ & ‘BUSY’, and a display panel, which
consists of 24 red coloured 17 seqment alpha-numeric characters in two equal rows
(Fig. 13). The functions of the lamps and the display panel are explained in Paras 31, 32
and 35 of this Chapter.
25. The Battery (Power Pack) section (Fig. 8) has an outer door, which opens from left to
right. On opening its cover by pressing the latch on the left-hand side, the battery connector
is seen, The Battery (Power Pack) section can be closed and sealed by thread seal
(Fig. 8(A)).
fy | coer epee eee %
bc onal Ua | pcunspooote | =
ASS ee BATTERY (POWER PACK)
```

- Repository notes: Section Title: Page 15; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-029

- Evidence ID: `EV-MISC-03-029`
- Source ID: `MISC-03`
- Page Number: 16
- Exact extracted text:

```text
» —————-
-g-
26. The Candidate Set Section (Fig. 8(B)] has an outer door, which opens from right to left.
On opening its cover by pressing the latch on the right-hand side, a “Cand. Set’ button
is seen. The Candidate Set section can be closed and sealed by thread seal as shown in
Fig. 8(B).
SHS eRoninph gat hh SCURABEBOTe 7
ee ee CAND. SET BUTTON
[= CE sS=__» PROVISION FOR
FIG, 8(B) - View of Candidate Set Section and thread seal provision
27. Top cover of the Result section has an elliptical aperture covered by a flap on the left
hand side under which the ‘Close’ button is located. The right portion of the Result
: section has an inner compartment with its door (Fig. 9).
— ie ae
```

- Repository notes: Section Title: PROVISION FOR Soe | £e———— RESULT BUTTON f; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-030

- Evidence ID: `EV-MISC-03-030`
- Source ID: `MISC-03`
- Page Number: 16
- Exact extracted text:

```text
PROVISION FOR Soe | £e———— RESULT BUTTON f
Reet ee ee 2 COMPARTMENT
BUTTON PS
FIG. 9 - View of outer compartment of Kesult Section
} 28. The door of the inner compartment has two elliptical apertures through which two yellow
coloured buttons marked ‘Result’ and ‘Print’ are seen, i.e., the inner door can be
opened by inserting the thumb and a finger through the two apertures above the “Result”
and ‘Print’ buttons and then pressing the inner latches simultaneously, slightly inwards
in no case, this inner door should be forced open without releasing the latches
in the manner described above, to avoid any damage to this most vital
compartment. On opening the door of the inner compartment we can see on its inner
side a green paper seal and also there is one more white colored ‘Clear’ button available,
as shown in Fig. 10.
[
```

- Repository notes: Section Title: PROVISION FOR Soe | £e———— RESULT BUTTON f; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-063

- Evidence ID: `EV-MISC-03-063`
- Source ID: `MISC-03`
- Page Number: 35
- Exact extracted text:

```text
(b) A ‘beep’ of 2 seconds, after any change in the information as indicated in the
display panel, for example, when displaying total, candidate set, individual results,
etc.
```

- Repository notes: Section Title: Page 35; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-071

- Evidence ID: `EV-MISC-03-071`
- Source ID: `MISC-03`
- Page Number: 37
- Exact extracted text:

```text
e Ward number
. Poll station number
. Total Posts
° Total Voters
. Total Votes
° Post wise No. of candidates
| , Post wise number of votes polled
* Votes polled for each candidate sequentially
. NOTA votes
After the above display, the display panel will show the word ‘END’. The result c
be seen any number of times by pressing this button.
```

- Repository notes: Section Title: Page 37; Topic: Hardware Description; Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-097

- Evidence ID: `EV-MISC-03-097`
- Source ID: `MISC-03`
- Page Number: 47
- Exact extracted text:

```text
-40-
On authentication of the BU, the CU flashes the following message.
Bug: GN:
OK
EYMNIS
REAGY
| (c) After the ‘ON’ lamp glows GREEN, press the ‘Cand, Set’ button (Fig. 8) in the
| Candidate Set section. Thereupon, the display panel in the Display section will flash
the letters :
The
SET + NAR D Use Ist, 2nd and 3rd Candidate's
button on first BU to set ward number
NUMBER 363!
| WARD NUMBER
```

- Repository notes: Section Title: Page 47; Topic: Hardware Description; Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-102

- Evidence ID: `EV-MISC-03-102`
- Source ID: `MISC-03`
- Page Number: 49
- Exact extracted text:

```text
NOTE: /f, however, the display panel shows the word 'IM°Fil ZZ’, it signifies
| that the data relating to some previous operation is in the machine. In
| such situation, the previous data has to be cleared for setting the number
| of contesting candidates. For this purpose, press the ‘Close’ button and
```

- Repository notes: Section Title: wait til! all the displays (including the display ‘POLL C1 25£ i7') appears; Topic: Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-103

- Evidence ID: `EV-MISC-03-103`
- Source ID: `MISC-03`
- Page Number: 49
- Exact extracted text:

```text
button. 'SE 7 WARD ANLITIER-——' will now be displayed on the display
panel,
```

- Repository notes: Section Title: wait til! all the displays (including the display ‘POLL C1 25£ i7') appears; Topic: Hardware Description; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-104

- Evidence ID: `EV-MISC-03-104`
- Source ID: `MISC-03`
- Page Number: 50
- Exact extracted text:

```text
——— EEE
(d) When the letters ‘SE 7 WARD NUMBER- --’ start flashing on the display panel
on the Control Unit, press the candidate’s button on the Ballot Unit to set the ward
number. For example, if the ward number is 987, press the Ist candidate’s button
on the Ballot Unit 9 times, press 2nd candiate’s button & times and 3rd candidate's
button 7 times. On that buttons being pressed, the display panel will start flashing
the letters ‘SET POLL STAT ION---. |
(e) Press the candidate’s button on the Ballot Unit to set the poll station number.
For example, if the poll station number is 987, press the 1st candidate’s button on
the Ballot Unit 9 times, press the 2nd candidate’s button on the Ballot Unit 8 times
and press the 3rd candidate’s button on the Ballot Unit 7 times. On the buttons
being pressed, display panel will start flashing the letters “SET NUMBER OF
PHSTS—"
(f) Press the candidate’s button on the Ballot Unit to set the number of posts. For
```

- Repository notes: Section Title: Page 50; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-105

- Evidence ID: `EV-MISC-03-105`
- Source ID: `MISC-03`
- Page Number: 50
- Exact extracted text:

```text
example, if the number of posts is 8, press the 8th candiate’s buttcn on the Bailot
Unit. On the button being pressed, the display panel will start flashing the letters
‘SET POST: 'STCAND--——’. Press the candidate’s button on the Ballot Unit to
set the Post] 1st candidate number. On that button being pressed, the display panel
will start flashing the letters, “SET POST! LAST CANZ-~-’. Press the 5th
candidate’s button on the Ballot Unit to set the post] last candidate number.
For 5 candidates in Post 1, repeat the above steps for all the 8 posts. Once the
candidates are set, the full panel will start displaying the folllowing information :
WARD NUM } .
POLL SiN ¢@
TOTAL POSTS
POST! CANDIDS
Ss
POSTE CANIS
```

- Repository notes: Section Title: Page 50; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-112

- Evidence ID: `EV-MISC-03-112`
- Source ID: `MISC-03`
- Page Number: 53
- Exact extracted text:

```text
~ AG -
6. Thereafter, the door of the inner compartment of the Result Section should be opened
by inserting the thumb and a finger through the two apertures above the ‘Result’ and
‘Print’? buttons and then pressing the inner latches simultaneously, slightly inwards
| (Fig. 10). In no case, this inner door should be forced open without releasing the latches
in the manner described above, to avoid any damage to this most vilal compartment.
7. After opening the inner compartment, all counts should be set to ‘O° and for this purpose,
press the ‘Clear’ button. This operation takes about 14 seconds and the buzzer is ON
during this clearing process. On pressing this button, the Display Panel will start displaying
the following information sequentially :
When the Clear operation is initiated by pressing the “Clear’ key on the CU, the following
message is displayed while the clearing of previously stored data is in progress.
DELETING
POLLED vOTES
```

- Repository notes: Section Title: Page 53; Topic: Hardware Description; Vote Recording / Counting; Memory / Storage; Related Findings: MEM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-116

- Evidence ID: `EV-MISC-03-116`
- Source ID: `MISC-03`
- Page Number: 55
- Exact extracted text:

```text
- 48 -
NOTH vOTES
£4
ENT
NOTE: The unit should not be switched ‘OFF’ during the clear operation. It is
advisable to switch ‘OFF’ the unit after the completion of all the display
messages. If on pressing the ‘Clear’ button, the Display Panel does not
display the information as indicated above, it means that some of the
earlier operations needed for clearing the machine have not been
performed. To clear the machines, ensure thal Ballot Unit and Contro]
Unit have been appropriately linked. Press the ‘Close’ button and thereafter
press ‘Result’ button. Now press the ‘Clear’ button. The Display Panel
will start displaying the information as indicated above.
8. The display of the above information on the Display Panel is for showing it to the Polling
```

- Repository notes: Section Title: agents present at the polling station that no votes are already recorded in the machine.; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-121

- Evidence ID: `EV-MISC-03-121`
- Source ID: `MISC-03`
- Page Number: 57
- Exact extracted text:

```text
eee
-50-
POSTS CANDS
TOTAL VOTERS
Si
FULL.
CLOSED
(if the number of polled voters is 2000)
| NOTE : Subject to the availability of time, there is no objection to permit the
recording of more/less votes at mock poll, It is also nol necessary that
the number of votes recorded for each candidate should be the sammie.
| (h) Now, press the button marked ‘Result’ in the Result section. On that button
being pressed, the Display Panel will start showing the following information
sequentially :
```

- Repository notes: Section Title: On press of RESULT key, the following message shall be displayed. Before flashing; Topic: Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-136

- Evidence ID: `EV-MISC-03-136`
- Source ID: `MISC-03`
- Page Number: 64
- Exact extracted text:

```text
TOTAL VOTERS
Pe at
POLL
FLOSE D
Now the EVM will not accept any further votes.
(ce) Note down in the prescribed form the total number of votes polled at the polling
station as displayed in the display panel.
(f) Replace the black plastic flap attached with the Result section over the ‘Close’
button.
(g) Switch OFF the EVM by pushing the power switch to ‘OFF’ position.
```

- Repository notes: Section Title: Page 64; Topic: Hardware Description; Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-138

- Evidence ID: `EV-MISC-03-138`
- Source ID: `MISC-03`
- Page Number: 65
- Exact extracted text:

```text
| Returning Officer proposes to provide at each counting place.
|
COUNTING PROCEDURE
2. Atthe counting place, only the Control Unit is required for ascertaining the result of poll
at the polling station at which that EVM was used. The Ballot Unit is not required.
Nevertheless, the Ballot Unit received from the polling stations should be kept along with ;
the Control Units polling station wise at the storage centre as is done in the case of the
polled ballot boxes received from the polling stations. However, as mentioned above,
only Control Unit of the EVM may be taken to the counting hall from the place of storage.
| The Ballot Unit may be taken to the counting hall only where a demand is made for its
| inspection by any candidate or his / her election agent.
3. Take out the Control Unit from its carrying case after examining the seals thereon and
removing the same. Thereafter, place the Control Unit on the counting table and examine
the seals on the Candidate Set section and Result section and remove the outer seai of
```

- Repository notes: Section Title: | Returning Officer proposes to provide at each counting place.; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Memory / Storage; Related Findings: HWA-001, MEM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-142

- Evidence ID: `EV-MISC-03-142`
- Source ID: `MISC-03`
- Page Number: 66
- Exact extracted text:

```text
6. On ‘Result’ button being pressed, the total number of votes recorded for each candidate
at the polling station shall be displayed automatically in the “Display Panel’ in the following
sequence:
```

- Repository notes: Section Title: | before the commencement of poll, If the green paper seal is found not to be the same as; Topic: Hardware Description; Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-149

- Evidence ID: `EV-MISC-03-149`
- Source ID: `MISC-03`
- Page Number: 69
- Exact extracted text:

```text
7. Ifrequired, ‘Result’ button can be pressed any number of times to enable the Retuming
Officer, the candidates and / or their agents to note down the above result. On pressing
the ‘Result’ button for the first time the display sequence starts with ‘COMPUTING
RESULT’. On successive operation of ‘RESULT’ button, the sequence will start with
‘POLL RESULT’ with date.
```

- Repository notes: Section Title: After result operation, if CLOSE key or BALLOT key or PRINT + KESULT key or PRINT +; Topic: Hardware Description; Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-165

- Evidence ID: `EV-MISC-03-165`
- Source ID: `MISC-03`
- Page Number: 72
- Exact extracted text:

```text
rf
=66= :
(c) At The Close of Poll
1. Remove the black rubber cap attached with Result section over the ‘Close’ button.
2. Press the ‘Close’ button.
3. Press the ‘Total’ button and note the total number of votes polled till close of poll.
| 4. Replace the black rubber cap attached with Result section over the ‘Close* button.
| 5. Open the rear compartment and switch ‘OFT’ the unit. Disconnect the interconnecting
cable.
6. Pack both the Control Unit and Ballot Unit and seal both the carrying cases.
C. DAY OF COUNTING (AT THE COUNTING PLACE)
1. Check the Control Unit carrying case seal, unpack it and place it on counting table.
2. Check if all seals are intact.
| 3. Open Result section and check if the green paper seal on the Result button are
```

- Repository notes: Section Title: | intact and show the seal to the candidates / agents.; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-175

- Evidence ID: `EV-MISC-03-175`
- Source ID: `MISC-03`
- Page Number: 74
- Exact extracted text:

```text
8. When the Presiding Officer Some voter must have Go inside the voting compart-
presses the ‘Ballot’ button, left one of the buttons ment and gently press all the
the ‘Busy’ lampdoesnot _ inthe Ballot Unit buttons once. The pressed
glow. Instead ‘PRESSED pressedorjammedand button will resume its original
ERFPOR”’ appears on the this may not be coming position and ‘PRESSED
Display Panel andashort back to its original ERROR’ display ‘Beep’ sound
interrupted ‘beep’ sound position. will not recur. Normal voting
is heard. can be continued by pressing
```

- Repository notes: Section Title: the ‘Ballot’ Button.; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-176

- Evidence ID: `EV-MISC-03-176`
- Source ID: `MISC-03`
- Page Number: 74
- Exact extracted text:

```text
8. Display panel indicates Battery (power pack) is Insert the battery pack properly.
----------after not fitted properly. Battery Replace Battery (power pack)
accepting any key (power pack) may be specially supplied for EVM.
operation. drained.
```

- Repository notes: Section Title: the ‘Ballot’ Button.; Topic: Hardware Description; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

## Source Inventory

### ECI-01

- Source ID: `ECI-01`
- Repository filename: `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Reference identifier: `ECI-01`
- Reference row: | ECI-01 | Manual on Electronic Voting Machine and VVPAT | `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf` | ECI, inferred from filename | TODO | TODO | Metadata not yet verified. |

### MISC-01

- Source ID: `MISC-01`
- Repository filename: `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Reference identifier: `MISC-01`
- Reference row: | MISC-01 | Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail | `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

### MISC-02

- Source ID: `MISC-02`
- Repository filename: `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf`
- Reference identifier: `MISC-02`
- Reference row: | MISC-02 | Electronic Voting Machine Mk IV Instruction Manual | `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

### MISC-03

- Source ID: `MISC-03`
- Repository filename: `sources/official/EVM Multipost.pdf`
- Reference identifier: `MISC-03`
- Reference row: | MISC-03 | EVM Multipost | `sources/official/EVM Multipost.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

## Relevant Source Extracts

- Official evidence excerpts already present in the repository are included above under `Official Evidence`.
- No separate repository source-excerpt file was identified for this claim.
- Original source reference: `ECI-01` -> `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Original source reference: `MISC-01` -> `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Original source reference: `MISC-02` -> `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf`
- Original source reference: `MISC-03` -> `sources/official/EVM Multipost.pdf`

## Cross References

Related claims:

- None explicitly identified in repository metadata.

Related findings:

- `COM-001`
- `HWA-001`
- `MEM-001`
- `VVPAT-001`

Related trust assumptions:

- None explicitly identified in repository metadata.

Related appendices:

- None explicitly identified in repository metadata.

Related report sections:

- Volume II: System Architecture and Trust Model (line 329)
- Volume V: Digital Vote Recording Architecture (line 1378)

## Repository Validation

Missing evidence:

- None.

Missing source IDs:

- None.

Missing report sections:

- None.

Placeholder references:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

OCR verification flags:

- `EV-MISC-02-003`
- `EV-MISC-02-006`
- `EV-MISC-02-007`
- `EV-MISC-02-030`
- `EV-MISC-02-033`
- `EV-MISC-02-039`
- `EV-MISC-02-040`
- `EV-MISC-02-051`
- `EV-MISC-02-066`
- `EV-MISC-02-086`
- `EV-MISC-02-087`
- `EV-MISC-02-088`
- `EV-MISC-02-093`
- `EV-MISC-02-095`
- `EV-MISC-02-097`
- `EV-MISC-02-098`
- `EV-MISC-02-101`
- `EV-MISC-02-118`
- `EV-MISC-02-120`
- `EV-MISC-02-121`
- `EV-MISC-02-126`
- `EV-MISC-02-127`
- `EV-MISC-02-131`
- `EV-MISC-02-134`
- `EV-MISC-02-149`
- `EV-MISC-02-151`
- `EV-MISC-02-157`
- `EV-MISC-02-158`
- `EV-MISC-03-004`
- `EV-MISC-03-007`
- `EV-MISC-03-027`
- `EV-MISC-03-029`
- `EV-MISC-03-030`
- `EV-MISC-03-063`
- `EV-MISC-03-071`
- `EV-MISC-03-097`
- `EV-MISC-03-102`
- `EV-MISC-03-103`
- `EV-MISC-03-104`
- `EV-MISC-03-105`
- `EV-MISC-03-112`
- `EV-MISC-03-116`
- `EV-MISC-03-121`
- `EV-MISC-03-136`
- `EV-MISC-03-138`
- `EV-MISC-03-142`
- `EV-MISC-03-149`
- `EV-MISC-03-165`
- `EV-MISC-03-175`
- `EV-MISC-03-176`

TODO markers:

- `ECI-01`
- `EV-ECI-01-077`
- `EV-ECI-01-228`
- `EV-ECI-01-335`
- `EV-MISC-01-008`
- `EV-MISC-01-044`
- `EV-MISC-01-062`
- `EV-MISC-01-108`
- `EV-MISC-01-110`
- `EV-MISC-02-006`
- `EV-MISC-02-007`
- `EV-MISC-02-033`
- `EV-MISC-02-039`
- `EV-MISC-02-101`
- `EV-MISC-02-118`
- `EV-MISC-02-131`
- `EV-MISC-03-063`
- `EV-MISC-03-071`
- `EV-MISC-03-097`
- `EV-MISC-03-103`
- `EV-MISC-03-121`
- `EV-MISC-03-136`
- `EV-MISC-03-142`
- `EV-MISC-03-149`
- `MISC-01`
- `MISC-02`
- `MISC-03`

## Reviewer Workspace

### Official Evidence Summary

The linked official evidence entries document the claim recorded for `CLM-022`.

- Official claim: Official procedures specify counting-place procedures and CU result/total-vote display operations.
- Evidence IDs: `EV-ECI-01-002`, `EV-ECI-01-003`, `EV-ECI-01-052`, `EV-ECI-01-054`, `EV-ECI-01-055`, `EV-ECI-01-056`, `EV-ECI-01-075`, `EV-ECI-01-077`, `EV-ECI-01-083`, `EV-ECI-01-171`, `EV-ECI-01-192`, `EV-ECI-01-203`, `EV-ECI-01-204`, `EV-ECI-01-211`, `EV-ECI-01-212`, `EV-ECI-01-217`, `EV-ECI-01-226`, `EV-ECI-01-227`, `EV-ECI-01-228`, `EV-ECI-01-231`, `EV-ECI-01-232`, `EV-ECI-01-233`, `EV-ECI-01-234`, `EV-ECI-01-239`, `EV-ECI-01-240`, `EV-ECI-01-250`, `EV-ECI-01-260`, `EV-ECI-01-262`, `EV-ECI-01-269`, `EV-ECI-01-282`, `EV-ECI-01-284`, `EV-ECI-01-286`, `EV-ECI-01-287`, `EV-ECI-01-335`, `EV-ECI-01-363`, `EV-MISC-01-008`, `EV-MISC-01-044`, `EV-MISC-01-045`, `EV-MISC-01-058`, `EV-MISC-01-062`, `EV-MISC-01-107`, `EV-MISC-01-108`, `EV-MISC-01-110`, `EV-MISC-01-138`, `EV-MISC-01-142`, `EV-MISC-02-003`, `EV-MISC-02-006`, `EV-MISC-02-007`, `EV-MISC-02-030`, `EV-MISC-02-033`, `EV-MISC-02-039`, `EV-MISC-02-040`, `EV-MISC-02-051`, `EV-MISC-02-066`, `EV-MISC-02-086`, `EV-MISC-02-087`, `EV-MISC-02-088`, `EV-MISC-02-093`, `EV-MISC-02-095`, `EV-MISC-02-097`, `EV-MISC-02-098`, `EV-MISC-02-101`, `EV-MISC-02-118`, `EV-MISC-02-120`, `EV-MISC-02-121`, `EV-MISC-02-126`, `EV-MISC-02-127`, `EV-MISC-02-131`, `EV-MISC-02-134`, `EV-MISC-02-149`, `EV-MISC-02-151`, `EV-MISC-02-157`, `EV-MISC-02-158`, `EV-MISC-03-004`, `EV-MISC-03-007`, `EV-MISC-03-027`, `EV-MISC-03-029`, `EV-MISC-03-030`, `EV-MISC-03-063`, `EV-MISC-03-071`, `EV-MISC-03-097`, `EV-MISC-03-102`, `EV-MISC-03-103`, `EV-MISC-03-104`, `EV-MISC-03-105`, `EV-MISC-03-112`, `EV-MISC-03-116`, `EV-MISC-03-121`, `EV-MISC-03-136`, `EV-MISC-03-138`, `EV-MISC-03-142`, `EV-MISC-03-149`, `EV-MISC-03-165`, `EV-MISC-03-175`, `EV-MISC-03-176`
- Source IDs: `ECI-01`, `MISC-01`, `MISC-02`, `MISC-03`
- Volumes referenced: Volume II, Volume V

### Independent Technical Evidence

No independent technical evidence is integrated in this compact reviewer section for this claim. The evaluation is limited to the cited repository evidence and the completed reviewer finding supplied for integration.

### Technical Analysis

No additional technical analysis is added in this integration pass. The claim is treated within the descriptive or procedural scope stated in the claim traceability matrix.

### Assurance Assessment

Supported within the stated claim scope. The assurance distinction remains limited: the repository records official documentation and procedural descriptions, but this integration does not independently verify implementation effectiveness, deployment completeness, operational compliance, or resistance to all tampering scenarios.

### Evidence Gaps

No claim-specific evidence gaps were supplied for this compact evaluation beyond the repository validation flags already present in this package, including placeholder references, OCR verification flags, and TODO markers where listed.

### Auditor Questions

No claim-specific auditor questions were supplied for this compact evaluation.

### Preliminary Finding

**Status: Supported**

**Rationale:** The repository evidence package contains official-document evidence for the claim as worded in the claim traceability matrix. This finding supports the presence and traceability of the official claim within the cited source material. It does not convert documented procedure into demonstrated implementation, official assertion into independent verification, architecture into deployment assurance, OTP firmware into firmware authenticity, or procedural controls into proof that tampering is impossible.

### References

Repository references used by this review package:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

Supporting evidence entries:

- `EV-ECI-01-002`
- `EV-ECI-01-003`
- `EV-ECI-01-052`
- `EV-ECI-01-054`
- `EV-ECI-01-055`
- `EV-ECI-01-056`
- `EV-ECI-01-075`
- `EV-ECI-01-077`
- `EV-ECI-01-083`
- `EV-ECI-01-171`
- `EV-ECI-01-192`
- `EV-ECI-01-203`
- `EV-ECI-01-204`
- `EV-ECI-01-211`
- `EV-ECI-01-212`
- `EV-ECI-01-217`
- `EV-ECI-01-226`
- `EV-ECI-01-227`
- `EV-ECI-01-228`
- `EV-ECI-01-231`
- `EV-ECI-01-232`
- `EV-ECI-01-233`
- `EV-ECI-01-234`
- `EV-ECI-01-239`
- `EV-ECI-01-240`
- `EV-ECI-01-250`
- `EV-ECI-01-260`
- `EV-ECI-01-262`
- `EV-ECI-01-269`
- `EV-ECI-01-282`
- `EV-ECI-01-284`
- `EV-ECI-01-286`
- `EV-ECI-01-287`
- `EV-ECI-01-335`
- `EV-ECI-01-363`
- `EV-MISC-01-008`
- `EV-MISC-01-044`
- `EV-MISC-01-045`
- `EV-MISC-01-058`
- `EV-MISC-01-062`
- `EV-MISC-01-107`
- `EV-MISC-01-108`
- `EV-MISC-01-110`
- `EV-MISC-01-138`
- `EV-MISC-01-142`
- `EV-MISC-02-003`
- `EV-MISC-02-006`
- `EV-MISC-02-007`
- `EV-MISC-02-030`
- `EV-MISC-02-033`
- `EV-MISC-02-039`
- `EV-MISC-02-040`
- `EV-MISC-02-051`
- `EV-MISC-02-066`
- `EV-MISC-02-086`
- `EV-MISC-02-087`
- `EV-MISC-02-088`
- `EV-MISC-02-093`
- `EV-MISC-02-095`
- `EV-MISC-02-097`
- `EV-MISC-02-098`
- `EV-MISC-02-101`
- `EV-MISC-02-118`
- `EV-MISC-02-120`
- `EV-MISC-02-121`
- `EV-MISC-02-126`
- `EV-MISC-02-127`
- `EV-MISC-02-131`
- `EV-MISC-02-134`
- `EV-MISC-02-149`
- `EV-MISC-02-151`
- `EV-MISC-02-157`
- `EV-MISC-02-158`
- `EV-MISC-03-004`
- `EV-MISC-03-007`
- `EV-MISC-03-027`
- `EV-MISC-03-029`
- `EV-MISC-03-030`
- `EV-MISC-03-063`
- `EV-MISC-03-071`
- `EV-MISC-03-097`
- `EV-MISC-03-102`
- `EV-MISC-03-103`
- `EV-MISC-03-104`
- `EV-MISC-03-105`
- `EV-MISC-03-112`
- `EV-MISC-03-116`
- `EV-MISC-03-121`
- `EV-MISC-03-136`
- `EV-MISC-03-138`
- `EV-MISC-03-142`
- `EV-MISC-03-149`
- `EV-MISC-03-165`
- `EV-MISC-03-175`
- `EV-MISC-03-176`

Related report volumes: Volume II, Volume V

Related findings recorded in repository metadata: `COM-001`, `HWA-001`, `MEM-001`, `VVPAT-001`

Related trust assumptions recorded in repository metadata: None identified in repository metadata.

### Editorial Notes

Compact reviewer integration form used for this descriptive or procedural claim. No technical reassessment, claim split, or evidence reinterpretation was performed in this integration pass.

---

# CLM-023 Review Package

## Claim Information

Claim ID: CLM-023

Claim Title: Official procedures specify VVPAT slip counting, recounting, mismatch handling, and use of printed paper-slip count.

Official Claim: Official procedures specify VVPAT slip counting, recounting, mismatch handling, and use of printed paper-slip count.

Current CTM Status: Not Yet Evaluated

Volumes Referenced: Volume II, Volume V

## Traceability

Evidence IDs:

- `EV-ECI-01-007`
- `EV-ECI-01-208`
- `EV-ECI-01-215`
- `EV-ECI-01-216`
- `EV-ECI-01-218`
- `EV-ECI-01-344`
- `EV-ECI-01-380`

Source IDs:

- `ECI-01`

Related Findings:

- `HWA-001`
- `VVPAT-001`

Related Trust Assumptions:

- None explicitly identified in repository metadata.

## Official Evidence

### EV-ECI-01-007

- Evidence ID: `EV-ECI-01-007`
- Source ID: `ECI-01`
- Page Number: 6
- Exact extracted text:

```text
CLOSE button was not pressed by PO at the end of poll and as 141
mentioned in Form 17-C (wining margin is less)
28 Annexure-28 Mandatory verification of paper slips of VVPAT of 05 randonmly
selected - polling station
29 Annexure-29 Mandatory verification of paper slips of VVPAT of 05 randonmly
selected - polling station (Observer)
30 Annexure-30 Samples of Container and Pigeonholes 144
31 Annexure-31 Result of Printed paper count 145
32 Annexure-32 Account of Votes Recorded (Form - 17C) 146-148
33 Annexure-33 Appointment of Officer for shredding VVPAT Slips 149
34 Annexure-34 Certificate - VVPAT paper Slips Pertaining to Mock poll 150
35 Annexure-35 Certificate - All the VVPAT paper slips Pertaining to Mock poll &
Actual Poll
36 Annexure-36 Report Format for Sector Officers /Zonal Magistrate etc. 152-153
```

- Repository notes: Section Title: 6 Annexure-6 Mock Poll certification during FLC of VVPATs 107; Topic: VVPAT; Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-208

- Evidence ID: `EV-ECI-01-208`
- Source ID: `ECI-01`
- Page Number: 61
- Exact extracted text:

```text
from the VVPAT after mock poll or CRC not done in CU after mock poll or other
such cases of human error.
b) In case there is any mismatch between electronic candidate-wise result of the
Control Unit and the candidate-wise VVPAT slips manual count, recount the
VVPAT slips of that particular VVPAT till it tallies with the EVM count or one of
the previous VVPAT slips count. However, in all such cases before taking up the
recount, VVPAT slips
c) pertaining to the candidates whose result of CU count and VVPAT count is not
tallying, counting supervisor must recheck the election symbols of each VVPAT slip
carefully of each bundle one-by-one and ensure that all bundles contain the VVPAT
slip of the candidate concerned only. Recount to be done, only after following the
above process.
d) Even after following the above process, if the electronic count of the Control Unit
and VVPAT slips manual count still do not tally, the VVPAT slip count will prevail
```

- Repository notes: Section Title: from the VVPAT after mock poll or CRC not done in CU after mock poll or other; Topic: VVPAT; Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-215

- Evidence ID: `EV-ECI-01-215`
- Source ID: `ECI-01`
- Page Number: 63
- Exact extracted text:

```text
polling stations sequentially i.e. one after another.
14.7.8 Strictly conduct the verification count of the VVPAT paper slips of randomly selected 05
(five) polling stations in accordance with the instructions of the Commission on counting
of printed paper slips.
14.7.9 The Returning Officer and the Assistant Returning Officer, as the case may be, should
personally supervise the counting of VVPAT paper slips at the VCB. The Observer
concerned should maintain close and direct oversight on the entire exercise and ensure strict
compliance of the Commission’s instructions.
14.7.10 In case there is any mismatch between electronic count of the Control Unit and VVPAT
slips manual count, recounting of the VVPAT slips of that particular EVM to be counted
till it tallies either with the EVM count or one of the previous VVPAT slips counts.
14.7.11After completing the process as specified in para 14.7.10. above, if there is any discrepancy
between EVM count and VVPAT paper slips count, as per Rule 56(D)(4)(b) of the
Conduct of Elections Rules 1961, the VVPAT paper slips count should prevail. Hence,
```

- Repository notes: Section Title: polling stations sequentially i.e. one after another.; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-216

- Evidence ID: `EV-ECI-01-216`
- Source ID: `ECI-01`
- Page Number: 63
- Exact extracted text:

```text
if there is any discrepancy between the count of votes displayed on the Control Unit and
the count of printed paper slips in respect of that polling station, amend the result sheet
as per the printed paper slips count.
14.7.12 The above process must be fully video recorded.
14.7.13 After completion of the above process, the Returning Officer should give a certificate
in the annexed format (Annexure-28) separately for each polling station to the Chief
Electoral Officer concerned. The CEO should compile the reports for the entire State/
UT and submit a consolidated summarized report to the Commission within 7 days from
the end of counting process.
```

- Repository notes: Section Title: polling stations sequentially i.e. one after another.; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-218

- Evidence ID: `EV-ECI-01-218`
- Source ID: `ECI-01`
- Page Number: 64
- Exact extracted text:

```text
a separate round.
g) In respect of Step c & d, amend the result sheet as per the printed paper slips count,
if the paper counts differ from electronic count (CUs) to VVPAT paper slips count
in terms of Rule 56D of the Conduct of Elections Rules 1961.
14.9 ARRANGEMENTS FOR COUNTING OF VVPAT PAPER SLIPS:
a) Returning Officer should earmark one of the Counting Tables inside the Counting
Hall as VVPAT Counting Booth (VCB) for Counting of VVPAT Paper Slips.
a) VCB should have minimum length 6 ft, breadth 6 ft and height 8 ft.
a) All four sides and ceiling should be covered with narrow wire mesh and a circular
hole of 5 cm radius at suitable height for the counting agents’ transactions.
a) Installation of CCTV on ceiling just above the counting table for monitoring and
recording purpose.
a) Seating arrangements for atleast 4 persons inside the VCB.
14.10 PROCEDURE TO COUNT VVPAT PAPER SLIPS:
```

- Repository notes: Section Title: If the RO decides to count the printed paper slips of any polling station(s) on an appeal for; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-344

- Evidence ID: `EV-ECI-01-344`
- Source ID: `ECI-01`
- Page Number: 127
- Exact extracted text:

```text
(Mock Poll certification during Preparation of EVMs)
Date:……………..
Name of State/UT:
Name of District:
Name of Assembly/Parliamentary Constituency: Address of hall:
It is certified that during commissioning of EVMs and VVPATs, mock poll of 1000 votes have
been cast on 5% randomly selected EVMs, as well as VVPATs. The electronic result tallied with
paper count, picked up by me. There are no discrepancies between the votes polled during the
mock poll.
```

- Repository notes: Section Title: (Mock Poll certification during Preparation of EVMs); Topic: VVPAT; Testing / Preparation; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-380

- Evidence ID: `EV-ECI-01-380`
- Source ID: `ECI-01`
- Page Number: 145
- Exact extracted text:

```text
Annexure - 31
ANNEXURE TO PART-II OF FORM 17-C
RESULT OF PRINTED PAPER COUNT
Polling Station No ___________ Total number of VVPATs used:__________________
Unique ID of VVPAT:
Sl.No. of Name of Number of votes Number of test Number of
candidate candidate as per count of votes to be deducted valid votes.
Printed Paper as per item 5 of (3-4)
Slip of VVPAT Part I
(1) (2) (3) (4) (5)
1.
2.
3.
4.
```

- Repository notes: Section Title: Page 145; Topic: VVPAT; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

## Source Inventory

### ECI-01

- Source ID: `ECI-01`
- Repository filename: `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Reference identifier: `ECI-01`
- Reference row: | ECI-01 | Manual on Electronic Voting Machine and VVPAT | `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf` | ECI, inferred from filename | TODO | TODO | Metadata not yet verified. |

## Relevant Source Extracts

- Official evidence excerpts already present in the repository are included above under `Official Evidence`.
- No separate repository source-excerpt file was identified for this claim.
- Original source reference: `ECI-01` -> `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`

## Cross References

Related claims:

- None explicitly identified in repository metadata.

Related findings:

- `HWA-001`
- `VVPAT-001`

Related trust assumptions:

- None explicitly identified in repository metadata.

Related appendices:

- None explicitly identified in repository metadata.

Related report sections:

- Volume II: System Architecture and Trust Model (line 329)
- Volume V: Digital Vote Recording Architecture (line 1378)

## Repository Validation

Missing evidence:

- None.

Missing source IDs:

- None.

Missing report sections:

- None.

Placeholder references:

- `ECI-01`

OCR verification flags:

- None.

TODO markers:

- `ECI-01`

## Reviewer Workspace

### Official Evidence Summary

The linked official evidence entries document the claim recorded for `CLM-023`.

- Official claim: Official procedures specify VVPAT slip counting, recounting, mismatch handling, and use of printed paper-slip count.
- Evidence IDs: `EV-ECI-01-007`, `EV-ECI-01-208`, `EV-ECI-01-215`, `EV-ECI-01-216`, `EV-ECI-01-218`, `EV-ECI-01-344`, `EV-ECI-01-380`
- Source IDs: `ECI-01`
- Volumes referenced: Volume II, Volume V

### Independent Technical Evidence

No independent technical evidence is integrated in this compact reviewer section for this claim. The evaluation is limited to the cited repository evidence and the completed reviewer finding supplied for integration.

### Technical Analysis

No additional technical analysis is added in this integration pass. The claim is treated within the descriptive or procedural scope stated in the claim traceability matrix.

### Assurance Assessment

Supported within the stated claim scope. The assurance distinction remains limited: the repository records official documentation and procedural descriptions, but this integration does not independently verify implementation effectiveness, deployment completeness, operational compliance, or resistance to all tampering scenarios.

### Evidence Gaps

No claim-specific evidence gaps were supplied for this compact evaluation beyond the repository validation flags already present in this package, including placeholder references, OCR verification flags, and TODO markers where listed.

### Auditor Questions

No claim-specific auditor questions were supplied for this compact evaluation.

### Preliminary Finding

**Status: Supported**

**Rationale:** The repository evidence package contains official-document evidence for the claim as worded in the claim traceability matrix. This finding supports the presence and traceability of the official claim within the cited source material. It does not convert documented procedure into demonstrated implementation, official assertion into independent verification, architecture into deployment assurance, OTP firmware into firmware authenticity, or procedural controls into proof that tampering is impossible.

### References

Repository references used by this review package:

- `ECI-01`

Supporting evidence entries:

- `EV-ECI-01-007`
- `EV-ECI-01-208`
- `EV-ECI-01-215`
- `EV-ECI-01-216`
- `EV-ECI-01-218`
- `EV-ECI-01-344`
- `EV-ECI-01-380`

Related report volumes: Volume II, Volume V

Related findings recorded in repository metadata: `HWA-001`, `VVPAT-001`

Related trust assumptions recorded in repository metadata: None identified in repository metadata.

### Editorial Notes

Compact reviewer integration form used for this descriptive or procedural claim. No technical reassessment, claim split, or evidence reinterpretation was performed in this integration pass.

---

# CLM-024 Review Package

## Claim Information

Claim ID: CLM-024

Claim Title: Official procedures specify post-poll custody, strong-room storage, and handling of polled and unpolled EVMs/VVPATs.

Official Claim: Official procedures specify post-poll custody, strong-room storage, and handling of polled and unpolled EVMs/VVPATs.

Current CTM Status: Not Yet Evaluated

Volumes Referenced: Volume II, Volume IV

## Traceability

Evidence IDs:

- `EV-ECI-01-015`
- `EV-ECI-01-040`
- `EV-ECI-01-059`
- `EV-ECI-01-060`
- `EV-ECI-01-061`
- `EV-ECI-01-062`
- `EV-ECI-01-063`
- `EV-ECI-01-064`
- `EV-ECI-01-065`
- `EV-ECI-01-072`
- `EV-ECI-01-074`
- `EV-ECI-01-080`
- `EV-ECI-01-081`
- `EV-ECI-01-084`
- `EV-ECI-01-085`
- `EV-ECI-01-087`
- `EV-ECI-01-155`
- `EV-ECI-01-191`
- `EV-ECI-01-194`
- `EV-ECI-01-196`
- `EV-ECI-01-248`
- `EV-ECI-01-330`
- `EV-ECI-01-332`
- `EV-ECI-01-333`
- `EV-ECI-01-334`
- `EV-ECI-01-336`
- `EV-MISC-01-042`
- `EV-MISC-01-065`
- `EV-MISC-01-066`
- `EV-MISC-01-069`
- `EV-MISC-01-072`
- `EV-MISC-01-073`
- `EV-MISC-01-074`
- `EV-MISC-01-098`
- `EV-MISC-01-132`
- `EV-MISC-02-124`

Source IDs:

- `ECI-01`
- `MISC-01`
- `MISC-02`

Related Findings:

- `HWA-001`
- `MEM-001`
- `VVPAT-001`

Related Trust Assumptions:

- None explicitly identified in repository metadata.

## Official Evidence

### EV-ECI-01-015

- Evidence ID: `EV-ECI-01-015`
- Source ID: `ECI-01`
- Page Number: 9
- Exact extracted text:

```text
by 5th day of April, July, October and January every year and submit report to the CEO
concerned in Annexure-2.
• The CEO shall submit consolidated report to the Commission by 15th day of every month.
1.1.6. After completion of FLC, store EVMs/VVPATs in Strong Room till first randomization of
EVMs & VVPATs with minimum 1 section security and CCTV coverage.
```

- Repository notes: Section Title: 1.1.3 Custody of Warehouse Keys: DEO to remain over all in-charge of the safe custody; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Testing / Preparation; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-040

- Evidence ID: `EV-ECI-01-040`
- Source ID: `ECI-01`
- Page Number: 18
- Exact extracted text:

```text
(c) The remaining BUs should be available in the FLC strong room at the District level for
allocating to the PC/AC where more than one BU would be needed after withdrawal of
candidatures. However, this additional allocation after withdrawal should also be randomized.
3.3. IDENTIFICATION AND RECOGNITION OF EVMs & VVPATs FOR
SIMULTANEOUS ELECTIONs
For clear identification and recognition of EVMs and VVPATs for simultaneous elections:
(i) Paste distinct colour (same that of ballot paper) self-adhesive stickers containing the words
‘LOK SABHA’ or ‘LEGISLATIVE ASSEMBLY’, as the case may be, on the carrying cases
of BU, CU and VVPAT.
(ii) Apart from the above, paste distinct colour (same that of ballot paper) self-adhesive stickers
containing the words ‘LOK SABHA’ or ‘LEGISLATIVE ASSEMBLY’, as the case may be,
on top cover ‘BATTERY SECTION’ of the CU and on top of VVPAT.
(iii) Size of self-adhesive sticker - 6 cm x 3 cm.
```

- Repository notes: Section Title: Page 18; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-059

- Evidence ID: `EV-ECI-01-059`
- Source ID: `ECI-01`
- Page Number: 26
- Exact extracted text:

```text
a. After first randomization of EVMs, hand over EVMs and VVPATs to the RO/ARO
concerned, as the case may be, under proper armed police escort.
```

- Repository notes: Section Title: CHAPTER - 6; Topic: VVPAT; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-060

- Evidence ID: `EV-ECI-01-060`
- Source ID: `ECI-01`
- Page Number: 26
- Exact extracted text:

```text
• Store EVMs/VVPATs in a strong room in the presence of representatives of National/State
Level Political Parties under Videography.
```

- Repository notes: Section Title: CHAPTER - 6; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-061

- Evidence ID: `EV-ECI-01-061`
- Source ID: `ECI-01`
- Page Number: 26
- Exact extracted text:

```text
b. Store EVMs and VVPATs in separate strong rooms Assembly Constituency (AC)/Assembly
Segment (AS) wise.
```

- Repository notes: Section Title: CHAPTER - 6; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-062

- Evidence ID: `EV-ECI-01-062`
- Source ID: `ECI-01`
- Page Number: 26
- Exact extracted text:

```text
c. In case of simultaneous elections, store EVMs and VVPATs pertaining to AC/AS separately
in separate strong rooms.
```

- Repository notes: Section Title: CHAPTER - 6; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-063

- Evidence ID: `EV-ECI-01-063`
- Source ID: `ECI-01`
- Page Number: 26
- Exact extracted text:

```text
d. In exceptional cases, only with the prior approval of the Commission make temporary
separate strong rooms for each AC/AS within large strong room with separate entry.
```

- Repository notes: Section Title: CHAPTER - 6; Topic: Procedural Safeguard / Chain of Custody; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-064

- Evidence ID: `EV-ECI-01-064`
- Source ID: `ECI-01`
- Page Number: 26
- Exact extracted text:

```text
f. After commissioning, keep EVMs & VVPATs again in the strong room and open on the day
of dispersal in the presence of candidates or their representatives.
```

- Repository notes: Section Title: CHAPTER - 6; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Testing / Preparation; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-065

- Evidence ID: `EV-ECI-01-065`
- Source ID: `ECI-01`
- Page Number: 26
- Exact extracted text:

```text
a. After completion of poll, escort back the complete set of machines (BU, CU & VVPAT) of a
particular polling station to the Polled strong room.
```

- Repository notes: Section Title: CHAPTER - 6; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-072

- Evidence ID: `EV-ECI-01-072`
- Source ID: `ECI-01`
- Page Number: 28
- Exact extracted text:

```text
• Intimate all contesting Candidates 24 Hr. in advance for deputing their representatives for
watching the security arrangements of strong room and allow them to stay outside the inner
perimeter. If entrance of the Strong Room is not visible, arrange CCTV display for them.
```

- Repository notes: Section Title: 6.1.4 Protocol for Polled EVMs:; Topic: Procedural Safeguard / Chain of Custody; Testing / Preparation; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-074

- Evidence ID: `EV-ECI-01-074`
- Source ID: `ECI-01`
- Page Number: 28
- Exact extracted text:

```text
• DCs and SPs are responsible for security of strong room within the district and meticulous
implementation of the protocol. Copy of the Manual to be circulated to all candidates, DEOs,
ROs and CPF commandant.
```

- Repository notes: Section Title: 6.1.4 Protocol for Polled EVMs:; Topic: Procedural Safeguard / Chain of Custody; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-080

- Evidence ID: `EV-ECI-01-080`
- Source ID: `ECI-01`
- Page Number: 29
- Exact extracted text:

```text
i. Inform all the contesting candidates/their agents well in advance in writing about the location
of EVM and VVPATs strong room. Allow them to put their seals on the double lock system.
```

- Repository notes: Section Title: • DEOs are custodian of EVMs and VVPATs.; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Testing / Preparation; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-081

- Evidence ID: `EV-ECI-01-081`
- Source ID: `ECI-01`
- Page Number: 29
- Exact extracted text:

```text
ii. Guidelines to follow if the strong room is at different place than the counting centre:
```

- Repository notes: Section Title: • DEOs are custodian of EVMs and VVPATs.; Topic: Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-084

- Evidence ID: `EV-ECI-01-084`
- Source ID: `ECI-01`
- Page Number: 29
- Exact extracted text:

```text
iii. Do not keep EVMs and VVPATs of 2 or more than 2 Assembly Segments/ Constituencies
in the same strong room till completion of Election Period (EP).
```

- Repository notes: Section Title: • DEOs are custodian of EVMs and VVPATs.; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-085

- Evidence ID: `EV-ECI-01-085`
- Source ID: `ECI-01`
- Page Number: 29
- Exact extracted text:

```text
iv. In case of simultaneous elections, store EVMs and VVPATs pertaining to AC and AS in
separate strong rooms i.e. do not keep EVMs and VVPATs pertaining to AC with EVMs and
VVPATs pertaining to AS of PC in the same strong room.
```

- Repository notes: Section Title: • DEOs are custodian of EVMs and VVPATs.; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-087

- Evidence ID: `EV-ECI-01-087`
- Source ID: `ECI-01`
- Page Number: 29
- Exact extracted text:

```text
(b) Keep EVMs and VVPATs in two strong rooms, adjacent to each other within a building
and paste notice indicating the particular of elections, AC/AS name and No. and serial
number of polling stations outside of all such strong rooms.
```

- Repository notes: Section Title: • DEOs are custodian of EVMs and VVPATs.; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-155

- Evidence ID: `EV-ECI-01-155`
- Source ID: `ECI-01`
- Page Number: 43
- Exact extracted text:

```text
• Maintain a logbook for opening and closing of the said strong room.
• Follow the aforesaid process for P+1 arrival of Polling Parties. Minimum half section CAPF
will guard the intermediate strong room, where polled EVMs are stored.
```

- Repository notes: Section Title: NOTE: Instruct the polling parties for not testing the VVPAT at the time of dispersal; Topic: Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Memory / Storage; Related Findings: MEM-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-191

- Evidence ID: `EV-ECI-01-191`
- Source ID: `ECI-01`
- Page Number: 55
- Exact extracted text:

```text
Common Instructions for Safe Storage and Safety of all 04 Categories of EVMs & VVPATs
1. Advance identification of storage space & earmark as per Category A, B, C & D intimate
to all contesting candidates in writing with acknowledgement.
2. Under any circumstances don’t store C & D category machines in strong room having
category A & B machines to ensure unused machines are not blocked with the polled
machines till the EP period is over.
3. Armed Police cover for all Polling parties or authorized officials at all times.
4. After the Polls also follow the same protocol for all categories of EVMs/VVPATs.
5. After the Polls safely deposit all categories of EVMs/VVPATs at the pre-designated receipt
centre on the same day.
6. Do not keep any election related material in EVM/VVPAT warehouses/strong rooms.
7. Security arrangements for all categories of machines as per ECI instructions.
```

- Repository notes: Section Title: CHAPTER- 12; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Memory / Storage; Related Findings: HWA-001, MEM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-194

- Evidence ID: `EV-ECI-01-194`
- Source ID: `ECI-01`
- Page Number: 56
- Exact extracted text:

```text
Store Category ‘D’ in unused Reserve Strong Room
1. Store unused Reserve EVMs & VVPATs in a separate room other than Polled Strong room
so that these are made available for the purpose of any Re-Polls.
2. Paste an ‘Unused EVMs’ on the carrying cases of such category of BUs, CUs and VVPATs.
3. Sector Officers shall submit a detailed account of the Reserve EVMs/VVPATs in
Annexure-36 at the time of deposition of the Reserve EVMs/VVPATs after the close of
poll on the same day.
4. The RO shall furnish a Certificate in the prescribed format (Annexure-37).
```

- Repository notes: Section Title: Store Category ‘C’ in Un-polled Strong Room; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-196

- Evidence ID: `EV-ECI-01-196`
- Source ID: `ECI-01`
- Page Number: 56
- Exact extracted text:

```text
depute their representatives.
• Minimum 1/2 Section security to warehouse/strong room, where Categories C & D EVMs-
VVPATs are stored.
```

- Repository notes: Section Title: Store Category ‘C’ in Un-polled Strong Room; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Memory / Storage; Related Findings: MEM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-248

- Evidence ID: `EV-ECI-01-248`
- Source ID: `ECI-01`
- Page Number: 77
- Exact extracted text:

```text
Returning Officer
(Commissioning of EVMs/VVPATs & Allocation of EVMs Polling Station wise)
• Store first randomized EVMs/VVPATs in Strong Rooms
• After finalization of List of contesting Candidates Second randomization of EVMs/
VVPATs is done to allocate EVMs/VVPATs Polling Station wise before preparation of
EVMs/VVPATs.
• Commissioning of EVMs/VVPATs is done in the presence of Candidates/their Agents.
• Prepared EVMs/VVPATs are again stored in Strong Room in the presence of Candidates/
their Agents.
• On day of dispersal of polling parties, Strong rooms are reopened and EVMs/VVPATs
with election material handed over to polling parties in the presence of Candidates/their
agents
```

- Repository notes: Section Title: Polling Parties; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Memory / Storage; Related Findings: MEM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-330

- Evidence ID: `EV-ECI-01-330`
- Source ID: `ECI-01`
- Page Number: 120
- Exact extracted text:

```text
Report on Arrangement at Strong Room
Name of State:
Name of District:
No. & Name of AC:
Address of Strong Room visited:
We have jointly visited the above mentioned strong room on………….All necessary arrangements
at the strong room have been made for storage of polled EVMs & VVPATs pertaining to the ongoing
General/Bye-election……………………………………………………………………… It
is also submitted that Commissions instructions on storage of EVMs & VVPATs have been
complied with. It is further certified that:
If No, remarks
S. No. Particulars Status
thereon
1. Whether strong room is spacious to accommodate all polled Yes/No
```

- Repository notes: Section Title: EVMs and VVPATs?; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Memory / Storage; Related Findings: MEM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-332

- Evidence ID: `EV-ECI-01-332`
- Source ID: `ECI-01`
- Page Number: 120
- Exact extracted text:

```text
clock police security at strong room as per the norms pre-
scribed by Commission vide letter no. 51/8/7/2018-EMPS,
dated 29th August, 2018?
9. Whether adequate arrangement for fire extinguisher has been Yes/No
made?
10. Whether alternate arrangement for lighting at strong room Yes/No
has been made?
11. Whether round the clock 02 tier security arrangements have Yes/No
been planned at the strong room having polled EVMs and
VVPATs?
```

- Repository notes: Section Title: EVMs and VVPATs?; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-333

- Evidence ID: `EV-ECI-01-333`
- Source ID: `ECI-01`
- Page Number: 121
- Exact extracted text:

```text
12. Whether arrangement for providing log book to CPF has Yes/No
been made to maintain details of visitors?
13. Whether arrangement for providing video camera to CPF has
been made to record the visit of any permitted officials?
14. Whether there is provision for candidates representatives to Yes/No
stay outside the inner perimeter at a location which enables
them to view entry point of the strong room?
15. If no direct view, whether CCTV arrangements have been Yes/No
planned to enable them to watch the main gate of the strong
room?
16. Whether round the clock control room has been planned at Yes/No
the storage centre?
17. Whether candidates have been intimated in writing to depute
their representatives to keep watch on the security arrange-
```

- Repository notes: Section Title: ments of the strong room after the poll? Yes/No; Topic: Procedural Safeguard / Chain of Custody; Memory / Storage; Related Findings: MEM-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-334

- Evidence ID: `EV-ECI-01-334`
- Source ID: `ECI-01`
- Page Number: 121
- Exact extracted text:

```text
ments of the strong room after the poll? Yes/No
18. Whether you are satisfied with arrangements of strong room? Yes/No
```

- Repository notes: Section Title: ments of the strong room after the poll? Yes/No; Topic: Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-336

- Evidence ID: `EV-ECI-01-336`
- Source ID: `ECI-01`
- Page Number: 122
- Exact extracted text:

```text
1. Whether Counting Hall is spacious to accommodate infrastructure, officials Yes/No
and counting agents?
2. Whether smooth flow of EVMs/VVPATs from the strong room to counting Yes/No
hall and vice versa has been made?
3. Whether adequate lighting with proper standby arrangements (generator etc.) Yes/No
has been made?
4. Whether 100 meter perimeter around the counting centre has been demarcat- Yes/No
ed as ‘Pedestrian Zone’ and barricaded?
5. Whether 03 (three) cordoning security system has been made? [1st (outer) cor- Yes/No
don to start from pedestrian zone having adequate local police, 2nd (middle)
cordon at the gate of counting premises/campus manned by SAP and 3rd
(inner) cordon at the door of counting hall manned by CPF]
6. Whether proper barricade using transparent material/wire mash for each Yes/No
counting table to prevent agents/candidates/counting agents etc. from han-
```

- Repository notes: Section Title: 1. Whether Counting Hall is spacious to accommodate infrastructure, officials Yes/No; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-042

- Evidence ID: `EV-MISC-01-042`
- Source ID: `MISC-01`
- Page Number: 31
- Exact extracted text:

```text
Returning/Assistant Returning officer
 Store first randomized EVMs in Strong Rooms
 After finalization of List of contesting Candidates Second
randomization of EVMs is done to allocate EVMs Polling Station
wise before preparation of EVMs.
 Preparation of EVMs is done in the presence of Candidates/their
Agents.
 Prepared EVMs are again stored in Strong Room in the presence of
Candidates/their Agents.
 On day of dispersal of polling parties, Strong rooms are reopened and
EVMs with election material handed over to polling parties in the
presence of Candidates/their agents
```

- Repository notes: Section Title: Page 31; Topic: Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Memory / Storage; Related Findings: MEM-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-065

- Evidence ID: `EV-MISC-01-065`
- Source ID: `MISC-01`
- Page Number: 47
- Exact extracted text:

```text
1. Storage
B. Election Period (Stored in strong Room):
i. FLC to 1st Randomization
ii. After 1st Randomization to dispersal
iii. Poll Day to before Counting Day
iv. Counting Day
```

- Repository notes: Section Title: 1. Storage; Topic: Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Memory / Storage; Related Findings: MEM-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-066

- Evidence ID: `EV-MISC-01-066`
- Source ID: `MISC-01`
- Page Number: 48
- Exact extracted text:

```text
1. Storage
B. Election Period:
i. FLC to 1st Randomization
o Custody of DEO
o Strong Room with Double Lock System
o All keys of Lock-1 with DEO and all keys of Lock-2 with Dy.DEO
o One Section Armed Security
o CCTV
o Open for taking out Awareness/Training units (10%) and after 1st
Randomization in presence of political parties (National & State
Recognised) under videography
```

- Repository notes: Section Title: 1. Storage; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Memory / Storage; Related Findings: HWA-001, MEM-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-069

- Evidence ID: `EV-MISC-01-069`
- Source ID: `MISC-01`
- Page Number: 51
- Exact extracted text:

```text
1. Storage
B. Election Period:
iv. Counting Day
o One Platoon Armed Security
o Three tier Security on Counting Day: Inner- CPAF,
Middle-SAP, Outer-DAP
o CCTV coverage for movement of CUs, VVPATs etc
o Opening/Closing of Strong Room in presence of
Observer, candidates/ their agents under videography
```

- Repository notes: Section Title: 1. Storage; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Memory / Storage; Related Findings: MEM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-072

- Evidence ID: `EV-MISC-01-072`
- Source ID: `MISC-01`
- Page Number: 53
- Exact extracted text:

```text
Pre-Poll Storage: After first Randomization of EVMs & VVPATs till dispersal
of polling parties
 After first randomization of EVMs, hand over EVMs and VVPATs to the
RO/ARO concerned, as the case may be, under proper armed police
escort.
 Guidelines to be followed:
 Store EVMs/VVPATs in a strong room in the presence of representatives
of National/State Level Political Parties under Videography.
 Keep Training and awareness EVMs & VVPATs in a separate strong room.
```

- Repository notes: Section Title: STORAGE & MOVEMENT OF EVMs & VVPATs AND; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Memory / Storage; Related Findings: MEM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-073

- Evidence ID: `EV-MISC-01-073`
- Source ID: `MISC-01`
- Page Number: 54
- Exact extracted text:

```text
STORAGE & MOVEMENT OF EVMs & VVPATs AND OPENING OF
EVM-WAREHOUSE
 1 Section Security and CCTV coverage 24X7
 Store EVMs and VVPATs in separate strong rooms Assembly
Constituency (AC)/Assembly Segment (AS) wise.
 Open the Strong Room at the time of commissioning of
EVMs & VVPATs.
 Log Book has to be maintained.
 After commissioning, keep EVMs & VVPATs again in the
strong room and open on the day of dispersal in the
presence of candidates or their representatives.
```

- Repository notes: Section Title: STORAGE & MOVEMENT OF EVMs & VVPATs AND OPENING OF; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Testing / Preparation; Memory / Storage; Related Findings: MEM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-074

- Evidence ID: `EV-MISC-01-074`
- Source ID: `MISC-01`
- Page Number: 55
- Exact extracted text:

```text
STORAGE OF EVMs AFTER POLL
1) Category ‘A’ - Polled EVMs & VVPATs
2) Category ‘B’ – Non-functional Polled EVMs & VVPATs
3) Category ‘C’ - Non-functional Un-polled EVMs & VVPATs
4) Category ‘D’ - Unused Reserve EVMs & VVPATs
Three categories of strong rooms:
1. Polled EVM Strong Room (Store category ‘A’ & ‘B’) (Collected at Collection
Centre)
2. Repair Strong Room (Store category ‘C’), not in the vicinity of polled EVM
strong room (Collected at separate Collection Centre)
3. Reserve Strong Room (Store category ‘D’), not in the vicinity of polled EVM
strong room (Collected at separate Collection Centre)
```

- Repository notes: Section Title: STORAGE OF EVMs AFTER POLL; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Memory / Storage; Related Findings: MEM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-098

- Evidence ID: `EV-MISC-01-098`
- Source ID: `MISC-01`
- Page Number: 68
- Exact extracted text:

```text
 Large Preparation hall to accommodate EVMs/VVPATs, officers
nominated by the DEO, engineers of concerned manufacturers and
representatives of candidates. The hall for commissioning should near
to the strong room.
 Log Book has to be maintained.
 Register has to maintained to keep the record of officials moving in and
out of the hall
 A counter has to setup for collecting mobile phones/other valuable and
electronic devices.
 Fully sanitized to ensure that the hall is free from any electronic
components or devices.
 Single entry and exit point to hall with full security by armed police
forces round the clock with 24X7 CCTV coverage.
```

- Repository notes: Section Title:  Large Preparation hall to accommodate EVMs/VVPATs, officers; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Manufacturing / Firmware; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-132

- Evidence ID: `EV-MISC-01-132`
- Source ID: `MISC-01`
- Page Number: 92
- Exact extracted text:

```text
Process Flow
1.Order Generation
1. Manufacturer order
2. Scan process before sending units
3. Scan process before receiving units
4. Order receiving at District Warehouse
2.First Level Check
1. FLC announce by Manufacturer/DEO
2. FLC carries out through temp user
3. FLC ok units will be transferred to Strong room
4. Not ok units will be transferred to the Repair room
3.Randomization
4.Scheduling of the Randomization
5.First Randomization
```

- Repository notes: Section Title: 6.Second Randomization; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Memory / Storage; Manufacturing / Firmware; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-02-124

- Evidence ID: `EV-MISC-02-124`
- Source ID: `MISC-02`
- Page Number: 43
- Exact extracted text:

```text
18. Now the EVM is ready to be transported from the polling station to the Storage Centre
```

- Repository notes: Section Title: Page 43; Topic: Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Memory / Storage; Related Findings: MEM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

## Source Inventory

### ECI-01

- Source ID: `ECI-01`
- Repository filename: `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Reference identifier: `ECI-01`
- Reference row: | ECI-01 | Manual on Electronic Voting Machine and VVPAT | `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf` | ECI, inferred from filename | TODO | TODO | Metadata not yet verified. |

### MISC-01

- Source ID: `MISC-01`
- Repository filename: `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Reference identifier: `MISC-01`
- Reference row: | MISC-01 | Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail | `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

### MISC-02

- Source ID: `MISC-02`
- Repository filename: `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf`
- Reference identifier: `MISC-02`
- Reference row: | MISC-02 | Electronic Voting Machine Mk IV Instruction Manual | `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

## Relevant Source Extracts

- Official evidence excerpts already present in the repository are included above under `Official Evidence`.
- No separate repository source-excerpt file was identified for this claim.
- Original source reference: `ECI-01` -> `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Original source reference: `MISC-01` -> `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Original source reference: `MISC-02` -> `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf`

## Cross References

Related claims:

- None explicitly identified in repository metadata.

Related findings:

- `HWA-001`
- `MEM-001`
- `VVPAT-001`

Related trust assumptions:

- None explicitly identified in repository metadata.

Related appendices:

- None explicitly identified in repository metadata.

Related report sections:

- Volume II: System Architecture and Trust Model (line 329)
- Volume IV: Trust Model and Security Assumptions (line 1044)

## Repository Validation

Missing evidence:

- None.

Missing source IDs:

- None.

Missing report sections:

- None.

Placeholder references:

- `ECI-01`
- `MISC-01`
- `MISC-02`

OCR verification flags:

- `EV-MISC-02-124`

TODO markers:

- `ECI-01`
- `EV-ECI-01-063`
- `EV-ECI-01-072`
- `EV-ECI-01-074`
- `EV-ECI-01-081`
- `EV-ECI-01-334`
- `MISC-01`
- `MISC-02`

## Reviewer Workspace

### Official Evidence Summary

The linked official evidence entries document the claim recorded for `CLM-024`.

- Official claim: Official procedures specify post-poll custody, strong-room storage, and handling of polled and unpolled EVMs/VVPATs.
- Evidence IDs: `EV-ECI-01-015`, `EV-ECI-01-040`, `EV-ECI-01-059`, `EV-ECI-01-060`, `EV-ECI-01-061`, `EV-ECI-01-062`, `EV-ECI-01-063`, `EV-ECI-01-064`, `EV-ECI-01-065`, `EV-ECI-01-072`, `EV-ECI-01-074`, `EV-ECI-01-080`, `EV-ECI-01-081`, `EV-ECI-01-084`, `EV-ECI-01-085`, `EV-ECI-01-087`, `EV-ECI-01-155`, `EV-ECI-01-191`, `EV-ECI-01-194`, `EV-ECI-01-196`, `EV-ECI-01-248`, `EV-ECI-01-330`, `EV-ECI-01-332`, `EV-ECI-01-333`, `EV-ECI-01-334`, `EV-ECI-01-336`, `EV-MISC-01-042`, `EV-MISC-01-065`, `EV-MISC-01-066`, `EV-MISC-01-069`, `EV-MISC-01-072`, `EV-MISC-01-073`, `EV-MISC-01-074`, `EV-MISC-01-098`, `EV-MISC-01-132`, `EV-MISC-02-124`
- Source IDs: `ECI-01`, `MISC-01`, `MISC-02`
- Volumes referenced: Volume II, Volume IV

### Independent Technical Evidence

No independent technical evidence is integrated in this compact reviewer section for this claim. The evaluation is limited to the cited repository evidence and the completed reviewer finding supplied for integration.

### Technical Analysis

No additional technical analysis is added in this integration pass. The claim is treated within the descriptive or procedural scope stated in the claim traceability matrix.

### Assurance Assessment

Supported within the stated claim scope. The assurance distinction remains limited: the repository records official documentation and procedural descriptions, but this integration does not independently verify implementation effectiveness, deployment completeness, operational compliance, or resistance to all tampering scenarios.

### Evidence Gaps

No claim-specific evidence gaps were supplied for this compact evaluation beyond the repository validation flags already present in this package, including placeholder references, OCR verification flags, and TODO markers where listed.

### Auditor Questions

No claim-specific auditor questions were supplied for this compact evaluation.

### Preliminary Finding

**Status: Supported**

**Rationale:** The repository evidence package contains official-document evidence for the claim as worded in the claim traceability matrix. This finding supports the presence and traceability of the official claim within the cited source material. It does not convert documented procedure into demonstrated implementation, official assertion into independent verification, architecture into deployment assurance, OTP firmware into firmware authenticity, or procedural controls into proof that tampering is impossible.

### References

Repository references used by this review package:

- `ECI-01`
- `MISC-01`
- `MISC-02`

Supporting evidence entries:

- `EV-ECI-01-015`
- `EV-ECI-01-040`
- `EV-ECI-01-059`
- `EV-ECI-01-060`
- `EV-ECI-01-061`
- `EV-ECI-01-062`
- `EV-ECI-01-063`
- `EV-ECI-01-064`
- `EV-ECI-01-065`
- `EV-ECI-01-072`
- `EV-ECI-01-074`
- `EV-ECI-01-080`
- `EV-ECI-01-081`
- `EV-ECI-01-084`
- `EV-ECI-01-085`
- `EV-ECI-01-087`
- `EV-ECI-01-155`
- `EV-ECI-01-191`
- `EV-ECI-01-194`
- `EV-ECI-01-196`
- `EV-ECI-01-248`
- `EV-ECI-01-330`
- `EV-ECI-01-332`
- `EV-ECI-01-333`
- `EV-ECI-01-334`
- `EV-ECI-01-336`
- `EV-MISC-01-042`
- `EV-MISC-01-065`
- `EV-MISC-01-066`
- `EV-MISC-01-069`
- `EV-MISC-01-072`
- `EV-MISC-01-073`
- `EV-MISC-01-074`
- `EV-MISC-01-098`
- `EV-MISC-01-132`
- `EV-MISC-02-124`

Related report volumes: Volume II, Volume IV

Related findings recorded in repository metadata: `HWA-001`, `MEM-001`, `VVPAT-001`

Related trust assumptions recorded in repository metadata: None identified in repository metadata.

### Editorial Notes

Compact reviewer integration form used for this descriptive or procedural claim. No technical reassessment, claim split, or evidence reinterpretation was performed in this integration pass.

---

# CLM-025 Review Package

## Claim Information

Claim ID: CLM-025

Claim Title: Official procedures specify retention, clearing, or disposal of EVM/VVPAT data or slips after election-petition periods.

Official Claim: Official procedures specify retention, clearing, or disposal of EVM/VVPAT data or slips after election-petition periods.

Current CTM Status: Not Yet Evaluated

Volumes Referenced: Volume IV, Volume V

## Traceability

Evidence IDs:

- `EV-ECI-01-089`
- `EV-ECI-01-092`
- `EV-ECI-01-094`
- `EV-ECI-01-096`
- `EV-ECI-01-229`
- `EV-ECI-01-230`
- `EV-ECI-01-251`
- `EV-ECI-01-252`
- `EV-ECI-01-392`
- `EV-ECI-01-393`
- `EV-MISC-01-046`
- `EV-MISC-01-061`
- `EV-MISC-01-133`
- `EV-MISC-01-144`
- `EV-MISC-01-145`

Source IDs:

- `ECI-01`
- `MISC-01`

Related Findings:

- `HWA-001`
- `MEM-001`
- `VVPAT-001`

Related Trust Assumptions:

- None explicitly identified in repository metadata.

## Official Evidence

### EV-ECI-01-089

- Evidence ID: `EV-ECI-01-089`
- Source ID: `ECI-01`
- Page Number: 29
- Exact extracted text:

```text
A. Do not touch any EVM and VVPATs used in an election which are in the custody of the
DEO, under the standard protocol of security, till confirmation of Election Petition (EP)
position from the High Court concerned, after the completion of the period for filing
Election Petition i.e. 45 days from the date of declaration of the result.
```

- Repository notes: Section Title: • DEOs are custodian of EVMs and VVPATs.; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-092

- Evidence ID: `EV-ECI-01-092`
- Source ID: `ECI-01`
- Page Number: 30
- Exact extracted text:

```text
D. If there is no election petition filed or no other court cases are pending, after the aforesaid
period, use EVMs/VVPATs for any future election or any other purpose like movement,
physical verification of EVMs and VVPATs etc.
```

- Repository notes: Section Title: (b) Do not open the Strong Room in which the defective EVMs/VVPAT pertaining to any; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-094

- Evidence ID: `EV-ECI-01-094`
- Source ID: `ECI-01`
- Page Number: 30
- Exact extracted text:

```text
(ii) After disposal of election petition/court case, the CEO shall take the following action:
o Ascertain the position of appeal from the Supreme Court.
o If no appeal is filed, the DEO shall be permitted to open the warehouse, if needed.
o Petitioners/respondents of the EP/Court case shall be invited through a Notice regarding
opening of the strong room.
```

- Repository notes: Section Title: (b) Do not open the Strong Room in which the defective EVMs/VVPAT pertaining to any; Topic: Procedural Safeguard / Chain of Custody; Memory / Storage; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-096

- Evidence ID: `EV-ECI-01-096`
- Source ID: `ECI-01`
- Page Number: 30
- Exact extracted text:

```text
F. If any other Court Case is pending, like, booth capturing, etc., in which any EVM is involved,
keep the EVM concerned or the EVM(s) used at such Polling Station(s) concerned till the
final disposal of the said case. After the final disposal of the election petitions or other court
cases, as the case may be, referred to above, use the EVMs for subsequent elections.
```

- Repository notes: Section Title: (b) Do not open the Strong Room in which the defective EVMs/VVPAT pertaining to any; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-229

- Evidence ID: `EV-ECI-01-229`
- Source ID: `ECI-01`
- Page Number: 68
- Exact extracted text:

```text
A. In the case of elections, where no election petition has been filed or no other court cases are
pending, after the aforesaid period, the VVPATs to be available for use in any future election
or any other purpose like training, awareness, movement, physical verification etc. Before
taking out VVPAT slips from the drop box of VVPAT, the following action to be taken:
a) A Notice informing the opening of Strong Room having VVPATs should be given to the
representatives of all political parties in writing at least 48 hours in advance, requesting them
to remain present at the time of opening of strong room.
b) The strong room to be opened in the presence of the District Election Officer and
representatives of Political Parties.
c) Remove the Power Packs of Control Units, Paper Rolls of VVPATs.
d) VVPAT paper slips pertaining to mock poll and actual poll shall be disposed off as per
following procedure:
(i) VVPAT paper slips may be disposed off by using Paper Shredding Machine within seven
days of the order of District Election Officer..
```

- Repository notes: Section Title: Page 68; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-230

- Evidence ID: `EV-ECI-01-230`
- Source ID: `ECI-01`
- Page Number: 68
- Exact extracted text:

```text
(ii) The above shredding shall be done in the presence of a Gazetted Officer duly nominated by
the District Election Officer concerned in the format attached as Annexure-33.
(iii) The District Election Officers shall submit a certificate in the format attached as Annexure-34,
to the Chief Electoral Officer concerned in this regard within 15 days of confirmation of
Election Petition status.
(iv) The Chief Electoral Officers shall submit a consolidate certificate in the format attached
as Annexure-35, to the Commission within 30 days of confirmation of Election Petition
status.
e) Ensure thorough checking of officials deputed for the removal of VVPAT paper slips. All
pockets must be empty before entering the Sealing Room/Strong Room and thorough
checking of officials leaving the sealing room to be done in addition to DFMD/Metal
Detector Checking.
f) VVPAT should not be kept in the same warehouse where EVMs are stored.
g) Conduct videography of the entire process.
```

- Repository notes: Section Title: Page 68; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Testing / Preparation; Memory / Storage; Related Findings: HWA-001, MEM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-251

- Evidence ID: `EV-ECI-01-251`
- Source ID: `ECI-01`
- Page Number: 78
- Exact extracted text:

```text
Retention of Polled Data in EVMs
• Period for filing Election Petition(EP) is 45-days from the date of declaration of result.
• Data Retention period for EVMs/VVPATs involved in EP is till the final disposal of EP
including Appeal, if any.
• DEOs can clear data/slips from the EVMs/VVPATs involved in any EP, but where use
of EVMs is not in question, after obtaining permission from the concerned High Court,
for using in any subsequent election.
• DEOs can clear data from EVMs where no EP is filed, after verifying the position from
the High Court after period for filing EPs is over.
```

- Repository notes: Section Title: Retention of Polled Data in EVMs; Topic: VVPAT; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-252

- Evidence ID: `EV-ECI-01-252`
- Source ID: `ECI-01`
- Page Number: 78
- Exact extracted text:

```text
PROCESS TIME SCHEDULE
1 2
Allocation of EVMs/VVPATs by ECI P-200
Ordering of consumables LOI P-200
Dispatch from Donor States P-180
Receipt at Borrower States P-150
FLC start P-120
FLC completion P-50
Dispatch of FLC not ok to BEL/ECIL P-45
1st Randomization of EVMs/VVPATs P-21
2nd Randomization of EVMs/VVPATs P-14
Handing over of unused Defective EVMs/VVPAT to C+7
manufacturers for repair
Completion of Repairs C+90
```

- Repository notes: Section Title: Retention of Polled Data in EVMs; Topic: VVPAT; Testing / Preparation; Manufacturing / Firmware; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-392

- Evidence ID: `EV-ECI-01-392`
- Source ID: `ECI-01`
- Page Number: 151
- Exact extracted text:

```text
Certificate
I, hereby, certify that certificates regarding disposal of all the VVPAT paper slips
pertaining to mock poll and
actual poll of ………………………..(name of election), which are not involved in any Election
Petition or Court Case, have been received from all District Election Officers in the State.
```

- Repository notes: Section Title: VVPAT paper slips pertaining to mock poll and actual poll of ………………………..(name; Topic: VVPAT; Testing / Preparation; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-393

- Evidence ID: `EV-ECI-01-393`
- Source ID: `ECI-01`
- Page Number: 151
- Exact extracted text:

```text
VVPAT paper slips pertaining to mock poll and actual poll of ………………………..(name
of election) of the following district(s), have not been disposed of due to pendency of Election
Petition or Court Case:
```

- Repository notes: Section Title: VVPAT paper slips pertaining to mock poll and actual poll of ………………………..(name; Topic: VVPAT; Testing / Preparation; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-046

- Evidence ID: `EV-MISC-01-046`
- Source ID: `MISC-01`
- Page Number: 34
- Exact extracted text:

```text
Retention of Polled Data in EVMs
 Period for filing Election Petition(EP) is 45-days from the date of
declaration of result;
 Data Retention period is six-months from the date of declaration of
result.
 DEOs can clear data from the EVMs not involved in any EP, on
completion of six-months.
 Data can be cleared from the EVMs not involved in any EP, after
completion of period of filing EP and before completion of retention
period with the permission of the Commission for using in any
subsequent election.
```

- Repository notes: Section Title: Retention of Polled Data in EVMs; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-061

- Evidence ID: `EV-MISC-01-061`
- Source ID: `MISC-01`
- Page Number: 44
- Exact extracted text:

```text
1. Storage
A. Non-election Period: After Election Petition till start of FLC
```

- Repository notes: Section Title: 1. Storage; Topic: Testing / Preparation; Memory / Storage; Related Findings: MEM-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-133

- Evidence ID: `EV-MISC-01-133`
- Source ID: `MISC-01`
- Page Number: 92
- Exact extracted text:

```text
6.Second Randomization
7.Supplementary Randomization
8.Replacement
9.Replacement of the units during the poll at different levels
10.Undo of the replacement, if required
11.Election Petition
12.Mark EP
13.Unmark EP
```

- Repository notes: Section Title: 6.Second Randomization; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-144

- Evidence ID: `EV-MISC-01-144`
- Source ID: `MISC-01`
- Page Number: 97
- Exact extracted text:

```text
2. Karnataka High Court (Michael Fernandes Vs C K Jafer Sharif and Ors
Election Petition No. 29 of 1999)
The issue of possible tampering of EVM has been raised before the Karnataka
High Court. After going into all aspects of the technological soundness and the
administrative measures involved in the use of EVMs at elections in India, have held
that the EVMs in India are credible, reliable and totally tamperproof. The Hon’ble
Karnataka High Court held that ‘This invention is undoubtedly a great achievement in the
electronic and computer technology and a national pride’.
```

- Repository notes: Section Title: Page 97; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-145

- Evidence ID: `EV-MISC-01-145`
- Source ID: `MISC-01`
- Page Number: 98
- Exact extracted text:

```text
The issue of possible tampering of EVM has also been raised before the Bombay
High Court (Nagpur Bench). The Hon’ble Bombay High Court (Nagpur Bench),
examined the experts produced by the petitioner as witness before the High Court. The
order of the Hon’ble High Court records that the two experts produced as witnesses
admitted that the hardware and software used in the EVMs are matters not known to
public at large, or even experts including the witnesses, and they admitted that the
information or data in the EVMs is not made open unauthorized.
4. Kerala High Court (TA Ahammed Kabeer Vs AA Azeez and Ors Election Petition No. 4 of 2001)
In one of the cases as directed by the Hon’ble High Court of Kerala in Election Petition
No.4/2001, the process of detecting votes cast by impersonators was carried out before
the Hon’ble Court in the case of General Election from 125-Evavipuram Assembly
Constituency in Kerala in 2001. The High Court in its order dated 6.2.2002 had recorded
its appreciation on the efficiency of the mechanism. The judgment of the Kerala High
Court in the said Election Petition was upheld by the Hon’ble Supreme Court in Civil
```

- Repository notes: Section Title: The issue of possible tampering of EVM has also been raised before the Bombay; Topic: Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

## Source Inventory

### ECI-01

- Source ID: `ECI-01`
- Repository filename: `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Reference identifier: `ECI-01`
- Reference row: | ECI-01 | Manual on Electronic Voting Machine and VVPAT | `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf` | ECI, inferred from filename | TODO | TODO | Metadata not yet verified. |

### MISC-01

- Source ID: `MISC-01`
- Repository filename: `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Reference identifier: `MISC-01`
- Reference row: | MISC-01 | Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail | `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

## Relevant Source Extracts

- Official evidence excerpts already present in the repository are included above under `Official Evidence`.
- No separate repository source-excerpt file was identified for this claim.
- Original source reference: `ECI-01` -> `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Original source reference: `MISC-01` -> `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`

## Cross References

Related claims:

- None explicitly identified in repository metadata.

Related findings:

- `HWA-001`
- `MEM-001`
- `VVPAT-001`

Related trust assumptions:

- None explicitly identified in repository metadata.

Related appendices:

- None explicitly identified in repository metadata.

Related report sections:

- Volume IV: Trust Model and Security Assumptions (line 1044)
- Volume V: Digital Vote Recording Architecture (line 1378)

## Repository Validation

Missing evidence:

- None.

Missing source IDs:

- None.

Missing report sections:

- None.

Placeholder references:

- `ECI-01`
- `MISC-01`

OCR verification flags:

- None.

TODO markers:

- `ECI-01`
- `EV-ECI-01-094`
- `EV-ECI-01-096`
- `EV-MISC-01-046`
- `EV-MISC-01-144`
- `MISC-01`

## Reviewer Workspace

### Official Evidence Summary

The linked official evidence entries document the claim recorded for `CLM-025`.

- Official claim: Official procedures specify retention, clearing, or disposal of EVM/VVPAT data or slips after election-petition periods.
- Evidence IDs: `EV-ECI-01-089`, `EV-ECI-01-092`, `EV-ECI-01-094`, `EV-ECI-01-096`, `EV-ECI-01-229`, `EV-ECI-01-230`, `EV-ECI-01-251`, `EV-ECI-01-252`, `EV-ECI-01-392`, `EV-ECI-01-393`, `EV-MISC-01-046`, `EV-MISC-01-061`, `EV-MISC-01-133`, `EV-MISC-01-144`, `EV-MISC-01-145`
- Source IDs: `ECI-01`, `MISC-01`
- Volumes referenced: Volume IV, Volume V

### Independent Technical Evidence

No independent technical evidence is integrated in this compact reviewer section for this claim. The evaluation is limited to the cited repository evidence and the completed reviewer finding supplied for integration.

### Technical Analysis

No additional technical analysis is added in this integration pass. The claim is treated within the descriptive or procedural scope stated in the claim traceability matrix.

### Assurance Assessment

Supported within the stated claim scope. The assurance distinction remains limited: the repository records official documentation and procedural descriptions, but this integration does not independently verify implementation effectiveness, deployment completeness, operational compliance, or resistance to all tampering scenarios.

### Evidence Gaps

No claim-specific evidence gaps were supplied for this compact evaluation beyond the repository validation flags already present in this package, including placeholder references, OCR verification flags, and TODO markers where listed.

### Auditor Questions

No claim-specific auditor questions were supplied for this compact evaluation.

### Preliminary Finding

**Status: Supported**

**Rationale:** The repository evidence package contains official-document evidence for the claim as worded in the claim traceability matrix. This finding supports the presence and traceability of the official claim within the cited source material. It does not convert documented procedure into demonstrated implementation, official assertion into independent verification, architecture into deployment assurance, OTP firmware into firmware authenticity, or procedural controls into proof that tampering is impossible.

### References

Repository references used by this review package:

- `ECI-01`
- `MISC-01`

Supporting evidence entries:

- `EV-ECI-01-089`
- `EV-ECI-01-092`
- `EV-ECI-01-094`
- `EV-ECI-01-096`
- `EV-ECI-01-229`
- `EV-ECI-01-230`
- `EV-ECI-01-251`
- `EV-ECI-01-252`
- `EV-ECI-01-392`
- `EV-ECI-01-393`
- `EV-MISC-01-046`
- `EV-MISC-01-061`
- `EV-MISC-01-133`
- `EV-MISC-01-144`
- `EV-MISC-01-145`

Related report volumes: Volume IV, Volume V

Related findings recorded in repository metadata: `HWA-001`, `MEM-001`, `VVPAT-001`

Related trust assumptions recorded in repository metadata: None identified in repository metadata.

### Editorial Notes

Compact reviewer integration form used for this descriptive or procedural claim. No technical reassessment, claim split, or evidence reinterpretation was performed in this integration pass.

---

# CLM-026 Review Package

## Claim Information

Claim ID: CLM-026

Claim Title: Official procedures describe use of the EVM Management System or software tools for status, inventory, user, or process tracking.

Official Claim: Official procedures describe use of the EVM Management System or software tools for status, inventory, user, or process tracking.

Current CTM Status: Not Yet Evaluated

Volumes Referenced: Volume II, Volume IV

## Traceability

Evidence IDs:

- `EV-ECI-01-004`
- `EV-ECI-01-018`
- `EV-ECI-01-024`
- `EV-ECI-01-026`
- `EV-ECI-01-028`
- `EV-ECI-01-032`
- `EV-ECI-01-034`
- `EV-ECI-01-036`
- `EV-ECI-01-043`
- `EV-ECI-01-044`
- `EV-ECI-01-097`
- `EV-ECI-01-100`
- `EV-ECI-01-109`
- `EV-ECI-01-116`
- `EV-ECI-01-152`
- `EV-ECI-01-153`
- `EV-ECI-01-154`
- `EV-ECI-01-198`
- `EV-ECI-01-238`
- `EV-ECI-01-242`
- `EV-ECI-01-285`
- `EV-ECI-01-295`
- `EV-ECI-01-296`
- `EV-ECI-01-297`
- `EV-ECI-01-298`
- `EV-ECI-01-299`
- `EV-ECI-01-301`
- `EV-ECI-01-314`
- `EV-ECI-01-367`
- `EV-ECI-01-390`
- `EV-MISC-01-059`
- `EV-MISC-01-060`
- `EV-MISC-01-079`
- `EV-MISC-01-081`
- `EV-MISC-01-083`
- `EV-MISC-01-116`
- `EV-MISC-01-130`
- `EV-MISC-01-131`
- `EV-MISC-01-134`
- `EV-MISC-01-135`
- `EV-MISC-02-018`
- `EV-MISC-02-128`
- `EV-MISC-02-167`
- `EV-MISC-03-014`
- `EV-MISC-03-139`

Source IDs:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

Related Findings:

- `COM-001`
- `HWA-001`
- `MEM-001`
- `VVPAT-001`

Related Trust Assumptions:

- None explicitly identified in repository metadata.

## Official Evidence

### EV-ECI-01-004

- Evidence ID: `EV-ECI-01-004`
- Source ID: `ECI-01`
- Page Number: 5
- Exact extracted text:

```text
10 Chapter - 15 DO’s AND DON’Ts ON USE OF VVPAT 71
11 Chapter - 16 EXAMPLE OF CRITICAL MISTAKES 72-73
PART - III
INTRODUCTION OF EVMs AND VVPATs
1 Chapter - 17 INTRODUCTION 76-79
3 Chapter - 18 LEGAL PROVISIONS FOR THE USE OF EVMs & VVPATs 80-93
4 Chapter - 19 EVM MANAGEMENT SYSTEM 94-96
5 Chapter - 20 DISPOSAL OF EVMs 97
PART - IV
ANNEXURES
1 Annexure-1 Master Stock Register 100
2 Annexure-2 Quarterly/Monthly Inspection Report 101
3 Annexure-3 Attendance Register for Political Patires- FLC Hall 102
4 Annexure-4 Inspection Report on FLC Preparedness and FLC Quality Check 103-105
```

- Repository notes: Section Title: PART - I; Topic: VVPAT; Testing / Preparation; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-018

- Evidence ID: `EV-ECI-01-018`
- Source ID: `ECI-01`
- Page Number: 11
- Exact extracted text:

```text
f. Single entry and exit to hall with full security by armed police forces (minimum one section)
round the clock with 24X7 CCTV coverage.
g. Paste copy of the Detailed Standard Operating Procedure (SOP) mentioning step by step
instructions in FLC hall.
h. Entry to hall through Door frame metal detector (DFMD) on production of Identity card of
authorised official/pass issued by DEO.
i. Proper frisking of every person/officer/engineer at every entry with record in the log book
for every entry and exit.
j. Cell phones, camera, spy pens etc. not to be allowed inside the FLC hall and kept at the
collection centre made outside the hall except for two mobiles, to be used by the election
officials nominated by DEO for marking FLC-OK and one mobile to BEL/ECIL
engineer to mark FLC-Reject in EMS using mobile app with proper reason.
k. No other equipment allowed inside the hall except those mentioned in FLC Standard
Operating Procedure (SoP).
```

- Repository notes: Section Title: f. Single entry and exit to hall with full security by armed police forces (minimum one section); Topic: Procedural Safeguard / Chain of Custody; Testing / Preparation; Manufacturing / Firmware; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-024

- Evidence ID: `EV-ECI-01-024`
- Source ID: `ECI-01`
- Page Number: 13
- Exact extracted text:

```text
• Allow representatives Pick machines randomly for the purpose of mock poll and also
to do the mock poll themselves if they desire and take their signatures in the register at
Annexure-7 and Annexure-8 respectively.
e) Destruction of VVPAT paper slips generated during FLC on daily basis through shredding
machine.
2.7 Sealing of plastic cabinet of Control Unit of EVMs with Pink Paper Seal:
Sealing of plastic cabinet of Control Unit of EVMs with pink paper seal:
```

- Repository notes: Section Title: • Allow representatives Pick machines randomly for the purpose of mock poll and also; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-026

- Evidence ID: `EV-ECI-01-026`
- Source ID: `ECI-01`
- Page Number: 13
- Exact extracted text:

```text
cable, RTC cell, spindle etc. are allowed for which no soldering is required, so BEL/ECIL
deputes engineers with adequate number of spares with them.
• Mark defective units (containing Unit ID of BU/CU/VVPAT with defect observed) in EMS.
```

- Repository notes: Section Title: • Allow representatives Pick machines randomly for the purpose of mock poll and also; Topic: VVPAT; Hardware Description; Testing / Preparation; Communication; Manufacturing / Firmware; Related Findings: HWA-001, COM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-028

- Evidence ID: `EV-ECI-01-028`
- Source ID: `ECI-01`
- Page Number: 14
- Exact extracted text:

```text
• Send FLC completion Certificate to the Commission in the format given at Annexure-11.
Update FLC status (FLC OK or FLC Reject) of the EVMs in EMS on daily basis using
mobile app.
```

- Repository notes: Section Title: • If any EVM is found defective, keep aside and send back to factory within 7 days of; Topic: Testing / Preparation; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-032

- Evidence ID: `EV-ECI-01-032`
- Source ID: `ECI-01`
- Page Number: 15
- Exact extracted text:

```text
Before 1st Randomization, take out 10% EVMs and VVPATs for training and awareness
purpose and mark as “Training and Awareness” in EVM Management Software (EMS).
```

- Repository notes: Section Title: Before 1st Randomization, take out 10% EVMs and VVPATs for training and awareness; Topic: VVPAT; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-034

- Evidence ID: `EV-ECI-01-034`
- Source ID: `ECI-01`
- Page Number: 15
- Exact extracted text:

```text
Execute Randomization in such a way that the CUs, BUs and VVPATs are randomly
selected using EMS to match the poll day requirement including the Reserve required
for each Assembly Constituency (AC)/Assembly Segment (AS).
```

- Repository notes: Section Title: Before 1st Randomization, take out 10% EVMs and VVPATs for training and awareness; Topic: VVPAT; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-036

- Evidence ID: `EV-ECI-01-036`
- Source ID: `ECI-01`
- Page Number: 16
- Exact extracted text:

```text
Receiving of Randomized machines in AC/AS Strong Room using Mobile App.
```

- Repository notes: Section Title: Provide the list of randomized BUs, CUs and VVPATs to each recognized political party; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-043

- Evidence ID: `EV-ECI-01-043`
- Source ID: `ECI-01`
- Page Number: 19
- Exact extracted text:

```text
No electronic repair can be done during FLC (except mechanical).
Shifting of these defective EVMs/VVPATs through EMS only.
```

- Repository notes: Section Title: CHAPTER - 4; Topic: VVPAT; Testing / Preparation; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-044

- Evidence ID: `EV-ECI-01-044`
- Source ID: `ECI-01`
- Page Number: 20
- Exact extracted text:

```text
CHAPTER-5
TRAINING AND AWARENESS
 Take out Only FLC OK machines (upper ceiling of 10% of the total number of polling
stations in the District) for the purpose of Training and Awareness and change their status
‘Training and Awareness” in EMS so that these EVMs and VVPATs cannot be used for
Randomization.
 No distinction between training and awareness EVMs/VVPATs to utilize maximum number
of EVMs/VVPATs for training and awareness purpose inter- changeably.
 Affix Yellow Colour Sticker mentioning “Training/Awareness” on such EVMs and VVPATs
and store in a separate designated warehouse with same protocol followed as is done for
strong room having FLC OK EVMs and VVPAT with keys kept with two separate officers.
 Invite the Political Parties, Candidates/their agents to witness the process and share the list
of the machines taken out for Training and Awareness purpose. Circulate a copy of finalized schedule
of Awareness and video graph the entire process.
```

- Repository notes: Section Title: CHAPTER-5; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Memory / Storage; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-097

- Evidence ID: `EV-ECI-01-097`
- Source ID: `ECI-01`
- Page Number: 31
- Exact extracted text:

```text
(a) Movement of EVMs & VVPATs through EVM Management System (EMS).
(b) Use only containerized trucks or sealed trucks with proper locking arrangements.
(c) Seal all trucks transporting EVMs/VVPATs with lock and paper seals.
(d) Use GPS enabled Vehicles for movement of EVM/VVPAT.
(e) Inform Political Parties in advance about opening, stocking & sealing of warehouses while
shifting EVMs and VVPATs. However, if no representative attends, the work should not stop.
```

- Repository notes: Section Title: 6.2.2 Lost/stolen EVMs; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Memory / Storage; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-100

- Evidence ID: `EV-ECI-01-100`
- Source ID: `ECI-01`
- Page Number: 32
- Exact extracted text:

```text
Inter-state Movement
• Appoint Nodal Officer at State as well as District level for constant coordination and
smooth transportation.
• Borrowing State/UT to depute its official at Sender State/UT with security personnel
• Ensure the location of districts for collection of EVMs/VVPATs are in a cluster or on the
same route
• Ensure that neither defective nor EVMs/VVPATs under conflict in EMS are transferred to
the borrowing State/UT
```

- Repository notes: Section Title: Intra-State (inter-district) shifting of First Level Checking (FLC) completed EVMs/; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Testing / Preparation; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-109

- Evidence ID: `EV-ECI-01-109`
- Source ID: `ECI-01`
- Page Number: 32
- Exact extracted text:

```text
6.4. Use of vehicles with GPS tracking/Mobile app-based tracking for movement of
EVM & VVPATs
```

- Repository notes: Section Title: Intra-State (inter-district) shifting of First Level Checking (FLC) completed EVMs/; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-116

- Evidence ID: `EV-ECI-01-116`
- Source ID: `ECI-01`
- Page Number: 34
- Exact extracted text:

```text
Do Second Randomization after Finalization of List of Contesting Candidates and just
before Commissioning of EVM/ VVPATs using EMS
```

- Repository notes: Section Title: SECOND RANDOMIZATION OF EVMs/VVPATs; Topic: VVPAT; Testing / Preparation; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-152

- Evidence ID: `EV-ECI-01-152`
- Source ID: `ECI-01`
- Page Number: 42
- Exact extracted text:

```text
CHAPTER – 9
DISPERSAL OF EVMs/VVPATs
9.1 Inform date and time of opening of strong room in writing to the candidates/ agents whenever
the EVMs/VVPATs are taken out of the strong room for dispatch to polling stations.
9.2 At the time of dispatch, Advise the Presiding Officers to:
(a) Compare the machine number inscribed on the metal label and the adhesive sticker.
(b) Verify the Polling Station Number indicated on the sticker and compare it with PS no.
mentioned in the address tag before accepting the EVM/VVPATs.
(c) In case of any discrepancy, bring to the notice of the officer in charge of dispatch arrangement
and reconcile.
(d) Advise the candidates to share the machine number of the EVM (both CU/ BU) /VVPATs
allotted to the specific PS with their polling agents appointed by them.
ROLE OF POLLING PARTIES
1. At the time of dispersal of Polling parties, hand over two copies of trouble shooting
```

- Repository notes: Section Title: instructions (Annexure-22) and a list of additional items of Polling material (Annexure; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Manufacturing / Firmware; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-153

- Evidence ID: `EV-ECI-01-153`
- Source ID: `ECI-01`
- Page Number: 42
- Exact extracted text:

```text
instructions (Annexure-22) and a list of additional items of Polling material (Annexure
24) to the Presiding Officer.
2. Procure adequate number of black paper envelopes and plastic boxes for storing the
Mock Poll paper ballot slips removed from the VVPAT.
EVM-Intermediate Strong Rooms for Polling Team staying with EVMs/VVPATs at
intermediate location before poll and after poll
SOP for P-2/P-3 dispatch and P+1 arrival of Polling Parties:
• Earmark a Govt. building at the cluster point for polling parties and EVMs and VVPATs of
P-2/P-3 dispatch Polling Stations and RO will inform the same to all the contesting candidates
in writing. Do not use Police Stations for such cluster points.
• Earmark a room as strong room for storing EVMs & VVPATs of the P-2/P-3 PSs at these
designated Govt. buildings. Keep all EVMs & VVPATs in the said strong room and seal in
the presence of Sector Officers and video graph the entire process. Allow the contesting
candidate to nominate their representative to watch the whole process, if they desire.
```

- Repository notes: Section Title: instructions (Annexure-22) and a list of additional items of Polling material (Annexure; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-154

- Evidence ID: `EV-ECI-01-154`
- Source ID: `ECI-01`
- Page Number: 42
- Exact extracted text:

```text
• In case there is more than one assembly segment involved, make a sturdy partition for each
AS of the said strong room in such a way that it can be properly secured by double lock
system/seals etc. Under no circumstance, mix the unit’s of one AS with those of another AS
in one strong room.
```

- Repository notes: Section Title: instructions (Annexure-22) and a list of additional items of Polling material (Annexure; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-198

- Evidence ID: `EV-ECI-01-198`
- Source ID: `ECI-01`
- Page Number: 57
- Exact extracted text:

```text
6. Paste ‘NOT TO BE COUNTED’ sticker with bold print on the old EVMs/VVPATs, to
remove any confusion at the time of counting.
7. Enter the unique ID number of the EVMs/VVPATs used in re-poll in EMS.
```

- Repository notes: Section Title: 6. Paste ‘NOT TO BE COUNTED’ sticker with bold print on the old EVMs/VVPATs, to; Topic: VVPAT; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-238

- Evidence ID: `EV-ECI-01-238`
- Source ID: `ECI-01`
- Page Number: 72
- Exact extracted text:

```text
CHAPTER - 16
EXAMPLES OF CRITICAL MISTAKES
1. First Level Checking of EVMs and VVPATs
• Non-Updation of FLC-OK or FLC-Reject status in EMS through Mobile-App on day
to day basis.
• FLC of VVPATs without using Dummy Ballot Paper on BU.
• Non-Uploading of 16 candidates (including NOTA) Dummy Symbols in the 1% VVPATs
used for testing with 4-BUs having 64 dummy symbols (including NOTA)
• Irregularity on use of Dummy Symbols
2. Commissioning of EVMs and VVPATs
• Non-checking of candidate symbols uploaded in VVPAT during commissioning.
• In case of M3 EVMs, M3 VVPATs and all Bus should be connected at the time of
commissioning of the EVMs otherwise EVM will not accept a VVPAT or BU at a later
stage.
```

- Repository notes: Section Title: CHAPTER - 16; Topic: VVPAT; Testing / Preparation; Communication; Related Findings: COM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-242

- Evidence ID: `EV-ECI-01-242`
- Source ID: `ECI-01`
- Page Number: 75
- Exact extracted text:

```text
INTRODUCTION OF EVMs AND VVPATs
Sl. No. Chapter No Contents Page No.
1 Chapter – 17 INTRODUCTION 76-79
2 Chapter – 18 LEGAL PROVISION FOR THE USE OF EVMs & VVPATs 80-93
3 Chapter – 19 EVM MANAGEMENT SYSTEM 94-96
4 Chapter – 20 DISPOSAL OF EVMs 97
```

- Repository notes: Section Title: INTRODUCTION OF EVMs AND VVPATs; Topic: VVPAT; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-285

- Evidence ID: `EV-ECI-01-285`
- Source ID: `ECI-01`
- Page Number: 90
- Exact extracted text:

```text
‘55C. Scrutiny and inspection of voting machines.—
(1) The returning officer may have the control units of the voting machines used at more than
one polling station taken up for scrutiny and inspection and votes recorded in such units
counted simultaneously.
(2) Before the votes recorded in any control unit of voting machine are counted under sub-rule
(1), the candidate or his election agent or his counting agent present at the counting table
shall be allowed to inspect the paper seal and such other vital seals as might have been affixed
on the unit and to satisfy themselves that the seals are intact.
(3) The returning officer shall satisfy himself that none of the voting machines has in fact been
tampered with.
(4) If the returning officer is satisfied that any voting machine has in fact been tampered with,
he shall not count the votes recorded in that machine and shall follow the procedure laid
down in section 58, or section 58A or section 64A, as may be applicable in respect of the
polling station or stations where that machine was used.
```

- Repository notes: Section Title: 56C. Counting of votes.—; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-295

- Evidence ID: `EV-ECI-01-295`
- Source ID: `ECI-01`
- Page Number: 94
- Exact extracted text:

```text
CHAPTER – 19
EVM MANAGEMENT SYSTEM (EMS)
EVM Management System (EMS) is an application developed by ECI for managing a centralized
database of EVM machines of all 36 States and UTs of India. It allows Tracking inventories of
Control Units, Balloting Units and VVPATs with their locations. This application comprises of Web
based module and an android based mobile application. All the official from ECI, Manufacturer,
CEO, DEO, Warehouse in-charge, AC and PC user are the stakeholders of the application. The
Mobile application is only meant for the Temporary users for scanning the machines. New Stock
entry will be done at manufacturer level only. Web- based application having core functionalities
related to EVMs/VVPATs. EMS Application has six user modules i.e. (ECI Admin, Manufacturer,
CEO /CEO office, DEO /DDEO, Warehouse-in- charge (States/UTs & Manufacturer both)
and Temp User (Mobile App User – ECI User’s & Manufacturer’s User Both).
In EMS Application an email-id and one Mobile number is used only for one user. User for CEO
of States is created by ECI Admin. After creating CEO user, he can create their CEO Office/DEO
```

- Repository notes: Section Title: users and DEO can create Warehouse users.; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Memory / Storage; Manufacturing / Firmware; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-296

- Evidence ID: `EV-ECI-01-296`
- Source ID: `ECI-01`
- Page Number: 94
- Exact extracted text:

```text
users and DEO can create Warehouse users.
After creating user, a link will be sent to their registered email id and OTP on registered mobile
number. User has to click on that link after that he has to enter the OTP received on registered
mobile numbers, after submitting user can create their own password. In EMS there is no
restriction for creation of Temporary users; DEO can create as number of temporary users to
work at warehouse level. EMS application covers the following functional modules in web:
i. User & Entity Management
ii. Production of new units
iii. Shifting of Units
iv. First Level Check (FLC)
v. Awareness
vi. Randomization
vii. Supplementary Randomization
viii. Replacement Units
```

- Repository notes: Section Title: users and DEO can create Warehouse users.; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Memory / Storage; Manufacturing / Firmware; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-297

- Evidence ID: `EV-ECI-01-297`
- Source ID: `ECI-01`
- Page Number: 94
- Exact extracted text:

```text
ix. Election Petition & Reserve Unit Handling
x. Conflict Handling
Various reports are made available in the EMS for its users at the level of ECI Admin/ CEO/
DEO/WH Manager / Manufacturer to check the status of work allocated and to identify pending
issues. For detailed application User Manual kindly see at https://supports.ecitech.in. Users
can also raise queries/tickets for any issue related to EMS through the user created for them at
https://supports.ecitech.in
```

- Repository notes: Section Title: users and DEO can create Warehouse users.; Topic: Hardware Description; Manufacturing / Firmware; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-298

- Evidence ID: `EV-ECI-01-298`
- Source ID: `ECI-01`
- Page Number: 95
- Exact extracted text:

```text
Mobile Applications
Android based Mobile Applications interfaced with the EMS application, developed for supporting
application which will be used by temporary users for mainly scanning at warehouse level during
sending and receiving and temp user will be able to access following modules to corresponding
warehouses.
i. Dashboard
ii. Send/ Receive
iii. First Level Check
iv. Awareness
v. Assembly Constituency(AC) Level Randomization
vi. Polling Station(PS) Randomization
vii. Receiving of reserve units
viii. Conflict handling
ix. Pending Uploads
```

- Repository notes: Section Title: Page 95; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Memory / Storage; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-299

- Evidence ID: `EV-ECI-01-299`
- Source ID: `ECI-01`
- Page Number: 95
- Exact extracted text:

```text
Only the work assign to the user will be displayed in their login, user will not be able to operate
other features of application is the work is not assign to him. Download of the Mobile Application
is available on top of Home Page of EVM Management System Application.
EVM Management System (EMS)
Salient Feature EMS Life Cycle
 EVM units (BU /CU /VVPAT) lifecycle management from production to destruction
 EVM order management from Intra-State, Intra-District and Inter-State.
Management
 To provide order modification & order cancellation facilities
 Make easy to search details of units by providing unit ID or few basic details
 Capture information of replaced units during commissioning, dispersal, mock poll & actual
poll
 Capture defect description of units during marking unit as a defective
 Blocking & Unblocking of Units
```

- Repository notes: Section Title: Page 95; Topic: VVPAT; Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-301

- Evidence ID: `EV-ECI-01-301`
- Source ID: `ECI-01`
- Page Number: 97
- Exact extracted text:

```text
CHAPTER – 20
DISPOSAL OF EVMs
Guidelines to follow for destruction of EVMs/VVPATs by the manufacturer:
1. Separate PCBs from Plastic Housings.
2. Remove/chop off all components mounted on PCBs of CU, BU & Display and crush.
3. Cut the bare PCBs into minimum 4 pieces and crush and the remaining plastic assemblies/
housing cut into 4 to 6 pieces.
4. Recycle Plastic waste to ensure that environment is protected.
5. Videography the entire process of the disposal/destruction of EVMs.
6. Send a copy of the video of disposal/destruction of EVMs to the CEO concerned and ECI
to ensure that the whole process is viewed by both of them to certify that nothing adverse
is noticed.
7. Follow the guidelines/safeguards for destruction of electronic items, issued by the Pollution
Control Board/Ministry of Environment and Forests etc. or any other law for the time being
```

- Repository notes: Section Title: Page 97; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Manufacturing / Firmware; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-314

- Evidence ID: `EV-ECI-01-314`
- Source ID: `ECI-01`
- Page Number: 104
- Exact extracted text:

```text
18. Whether all required registers and formats mentioned in the Commission’s
letter No. 51/8/16/4/2017-EMS, dated 30th August, 2017 are ready and kept
in FLC hall.
19. Number of Armed Police Personnel planned in each shift.
20 Whether all National and State Recognized Political Parties at district and State
level have been invited in writing and notices duly served.
```

- Repository notes: Section Title: Part-II (Inspection Report of quality of FLC); Topic: Testing / Preparation; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-367

- Evidence ID: `EV-ECI-01-367`
- Source ID: `ECI-01`
- Page Number: 138
- Exact extracted text:

```text
Annexure - 24
CHECK LIST OF ADDITIONAL ITEMS OF POLLING MATERIALS TO BE
PROVIDED TO THE POLLING PARTY
1. Voter Verifiable Paper Audit Trail (VVPAT) Printer Unit : 1 No.
2. Carrying Case for the VVPAT system : 1 No.
3. Envelope made of thick black paper : 2 Nos.
(For sealing printed paper slips of Mock Poll)
4. Plastic Box for Black Paper Envelope Sealing : 1 No.
5. Pink Paper Seal for sealing Plastic Box : 2 Nos.
6. Form of declaration by elector underrule49MA : 10 copies
of the Conduct of Elections Rules
7. Small roll of half inch width transparent cello tape : 1 No.
(For securing connecting cable to leg table)
```

- Repository notes: Section Title: Page 138; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-390

- Evidence ID: `EV-ECI-01-390`
- Source ID: `ECI-01`
- Page Number: 150
- Exact extracted text:

```text
Certificate
I,……………………………………….., District Election Officer,………………….,
hereby, certify that all the VVPAT paper slips pertaining to mock poll and actual poll of
………………………..(name of election), which are not involved in any Election Petition or
Court Case, have been shredded out as per Commission’s letter No. 51/8/VVPAT/2019-EMS,
dated …….September, 2019.
```

- Repository notes: Section Title: I, further certify that all the VVPAT paper slips pertaining to mock poll and actual poll; Topic: VVPAT; Testing / Preparation; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-059

- Evidence ID: `EV-MISC-01-059`
- Source ID: `MISC-01`
- Page Number: 42
- Exact extracted text:

```text
Planned Allocation Secured Transportation
EVMs are allocated to poll going State • Movement of EVMs/VVPATs mandatorily
by the Commission. managed through EVM Management System
(EMS).
• Only Containerized/Sealed Trucks used.
Received by District Election Officer • All Trucks sealed with Lock and Paper Seals.
(DEO) who is personally responsible • Mandatory GPS tracking of EVM vehicles.
for secured storage. • All movement under 24X7 Police Escort.
• Videography done of shifting process.
EMS used for inventory management • Political parties informed in advance about the
of all EVMs nationwide for the sake of opening, stocking and sealing of warehouses
transparency. while moving EVMs/VVPATs.
```

- Repository notes: Section Title: Page 42; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Memory / Storage; Related Findings: HWA-001, MEM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-060

- Evidence ID: `EV-MISC-01-060`
- Source ID: `MISC-01`
- Page Number: 43
- Exact extracted text:

```text
Sub-topics
1. Storage
2. FLC
3. Training & Awareness
4. Randomizations 1st & 2nd
5. Commissioning/Preparation
6. Dispersal Day
7. Poll Day
8. Example of Critical Mistakes
9. EMS
```

- Repository notes: Section Title: Page 43; Topic: Testing / Preparation; Vote Recording / Counting; Memory / Storage; Related Findings: MEM-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-079

- Evidence ID: `EV-MISC-01-079`
- Source ID: `MISC-01`
- Page Number: 58
- Exact extracted text:

```text
 Marking on FLC Status on EMS
o DEO to provide 2 mobiles
o FLC OK to be scanned by election official
o FLC Rejected to be scanned by BEL/ECIL engineer
```

- Repository notes: Section Title: 2. First Level Checking; Topic: Testing / Preparation; Manufacturing / Firmware; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-081

- Evidence ID: `EV-MISC-01-081`
- Source ID: `MISC-01`
- Page Number: 59
- Exact extracted text:

```text
3. Training & Awareness
 Take out max 10% (of polling stations) FLC OK
machines for training purpose in EMS before
Randomization (Yellow sticker/List to Pol. Parities etc)
 Deputation of trained authorized officer by DEO for
training and awareness purpose
 Demonstration Centers at DEO/SDM/RO offices
 Mobile demonstration vans
 Digital Outreach (dovetailed with SVEEP plan)
```

- Repository notes: Section Title: Page 59; Topic: Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-083

- Evidence ID: `EV-MISC-01-083`
- Source ID: `MISC-01`
- Page Number: 61
- Exact extracted text:

```text
4. RANDOMIZATION
 EVMs are Randomized twice using EMS.
 No human intervention in randomisation.
 Only FLC approved EVMs recorded in EMS get picked up for first
randomisation.
1st Randomization 2nd Randomization
```

- Repository notes: Section Title: 4. RANDOMIZATION; Topic: Testing / Preparation; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-116

- Evidence ID: `EV-MISC-01-116`
- Source ID: `MISC-01`
- Page Number: 78
- Exact extracted text:

```text
Conduct of higher rate mock poll
1. Checking of VVPATs- In 100% VVPATs, one vote to each
candidate shall be given to check that the VVPATs is printing
the paper accurately.
2. Mock poll of 1000 votes on 5% randomly selected EVMs as
well as VVPATs.
3. Tally the electronic result with paper count. Allow
Candidates/their representatives to pick machines randomly
for this purpose.
4. Allow representatives of candidates to do the mock poll
themselves and take their signatures in a register in
Annexure– 22 as token of having done mock poll themselves.
5. Ensure that the pink paper seal of the CU applied at the time
of FLC is not damaged in any manner during commissioning.
```

- Repository notes: Section Title: Conduct of higher rate mock poll; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-130

- Evidence ID: `EV-MISC-01-130`
- Source ID: `MISC-01`
- Page Number: 90
- Exact extracted text:

```text
EVM Management System is designed to manage inventory of EVM units. EMS
is a centralized online tracking system, which keep track of movement and
placement of each machine from its production to it destruction.
```

- Repository notes: Section Title: EVM Management System (EMS); Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-131

- Evidence ID: `EV-MISC-01-131`
- Source ID: `MISC-01`
- Page Number: 91
- Exact extracted text:

```text
EMS Mobile App is a core application of EMS, which allows users to scan the
permanently encoded barcode of each machine (EVM/VVPAT) while they are in
movement. It is used to scan the barcode on EVM/VVPAT at every entry and exit
point before movement of these units.
This is a vital application which ensures that the EVM machines record are kept up to
date, each machine is trackable, any replacement, training and repair are handled
securely.
```

- Repository notes: Section Title: Page 91; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-134

- Evidence ID: `EV-MISC-01-134`
- Source ID: `MISC-01`
- Page Number: 93
- Exact extracted text:

```text
Mustering Day: On mustering day, machines can be
found defective while dispersing. Those machines
must be replaced and it should be updated in EMS
Poll Day: Machines can be found defective while
conducting Mock Poll and Actual Poll. Those
machines must be replaced and it should be
updated in EMS.
```

- Repository notes: Section Title: Page 93; Topic: Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-135

- Evidence ID: `EV-MISC-01-135`
- Source ID: `MISC-01`
- Page Number: 94
- Exact extracted text:

```text
EXAMPLES OF CRITICAL MISTAKES
First Level Checking of EVMs and VVPATs
 Non-Updation of FLC-OK or FLC-Reject status in EMS through Mobile-App on day to
day basis.
 FLC of VVPATs without using Dummy Ballot Paper on BU.
 Non-Uploading of 16 candidates (including NOTA) Dummy Symbols in the 1%
VVPATs used for testing with 4-BUs having 64 dummy symbols (including NOTA)
 Irregularity on use of Dummy Symbols
Commissioning of EVMs and VVPATs
 Non-checking of candidate symbols uploaded in VVPAT during commissioning.
 In case of M3 EVMs, M3 VVPATs and all BUs should be connected at the time of
commissioning of the EVMs otherwise EVM will not accept a VVPAT or BU at a later
stage.
Transportation of VVPATs
```

- Repository notes: Section Title:  Not Locking the paper roll when transporting the VVPAT from one place to another; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Testing / Preparation; Communication; Related Findings: COM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-02-018

- Evidence ID: `EV-MISC-02-018`
- Source ID: `MISC-02`
- Page Number: 10
- Exact extracted text:

```text
UNIT [F* Pitteddaul layla | ‘ tah CONTROL
INTERCONNECTING / ee ee ee ae
CAB — Sct eeenn |
| FIG. 1(A) BU, CU carrying cases (Open condition)
INSPECTION
| 8. After opening the carrying cases, verify that the cases contain the items shown in Fig. 2
(i-e., Ballot Unit along with the interconnecting cable and Control Unit). ,
INTERCONNECTING : GRE ;
CONTROL ee a UNIT
| <a cn |
| _ el aa
es & a
FIG. 2 Items of EVM
i it a : : st at
```

- Repository notes: Section Title: UNIT [F* Pitteddaul layla | ‘ tah CONTROL; Topic: Hardware Description; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-128

- Evidence ID: `EV-MISC-02-128`
- Source ID: `MISC-02`
- Page Number: 45
- Exact extracted text:

```text
- 38 -
vital nature of the green paper seal, the candidates and their counting agents
| ' should be allowed reasonable opportunity to satisfy themselves that the paper
seal is the same which had been fixed by the Presiding Officer at the polling
| station before the commencement of poll. If the green paper seal is found not
| to be the same as those which had been fixed by the Presiding Officer at the
| polling station before the commencement of the poll or if they have been
found to be tampered with, keep aside the Control Unit and bring it to the
counting supervisor’s notice, do not proceed to ascertain the result of the
votes recorded in that unit.
|
| 4. After checking that the green paper seal is intact, switch ‘ON’ the Control Unit
| by pushing the power switch to ‘ON’ position. The ON iamp will then glow
| GREEN.
```

- Repository notes: Section Title: 5. Pierce the green paper seal over the ‘Result’ button. Press ‘Result’ button.; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-167

- Evidence ID: `EV-MISC-02-167`
- Source ID: `MISC-02`
- Page Number: 57
- Exact extracted text:

```text
rh - 50 - .
| (f) Then press SET key on the Time Initializer Unit to set the RTC of the Control
Unit. Time Initializer Unit will display ‘SETTING TIME’ for a few seconds. CU
will start displaying the Date and Time set.
(g) The CU has now been set for new Date and Time.
Ij : Note: In case of any problem of CU not displaying Date and Time, Check
the cable and connectors of Time Initializer Unit and Control Unit.
it (h) Switch OFF the Control Unit.
| | 3. Items supplied with the Time Initializer Unit are as given below :
(a) Time Initializer Unit (TI Unit), ;
| i (b) TI and CU interconnecting cable, and
1 (c) Battery.
Hh | ;
|
```

- Repository notes: Section Title: Page 57; Topic: Hardware Description; Communication; Manufacturing / Firmware; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-014

- Evidence ID: `EV-MISC-03-014`
- Source ID: `MISC-03`
- Page Number: 10
- Exact extracted text:

```text
CABLE
FIG. 1(A) - BU and CU carrying cases (Open condition)
INSPECTION
13. After opening the carrying cases, verify thal the cases contain the items shown in Fig. 2
{i.e., Ballot Unit along with the interconnecting cable and Control Unit). ;
INTERCONNECTING
CABLE tees
see Hee et
gE GW OS ice TTD 5 ta
‘ — Se, Y- te BALLOT
CONTROL pe et Ms. ee
UNIT —_— Re We Se.
FIG. 2 - Items of EVM
DN eee
```

- Repository notes: Section Title: Page 10; Topic: Hardware Description; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-139

- Evidence ID: `EV-MISC-03-139`
- Source ID: `MISC-03`
- Page Number: 65
- Exact extracted text:

```text
the Result section. Thereafter, open the cover of the Result section. On opening the cover
of Result section, one green paper shall be visible through the two apertures of the
compartment of the ‘Result’ and ‘Print’ buttons underneath.
NOTE: Do not break / open the seal of special tag of inner ‘Result’
section compartment.
In case of Control Unit of EVM, the green paper seal is only vital seal. if this green paper
seal is intact, the Kesult Section of the Control Unit could not have been accessed and the
recording of the votes by the machine could not be affected in any manner. If any of the
other seals, that is to say, the seals on the carrying case of the Control Unit or the seals
on the Candidate Set section or on the Result section are found damaged but the green
paper seal and thread seal are intact, the result of the poll at the polling station can be
ascertained. In view of the vital nature of the green paper seal, the candidates and their
counting agents should be allowed reasonable opportunity to satisfy themselves that the
paper seal is the same which had been fixed by the Presiding Officer at the polling station
```

- Repository notes: Section Title: | Returning Officer proposes to provide at each counting place.; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

## Source Inventory

### ECI-01

- Source ID: `ECI-01`
- Repository filename: `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Reference identifier: `ECI-01`
- Reference row: | ECI-01 | Manual on Electronic Voting Machine and VVPAT | `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf` | ECI, inferred from filename | TODO | TODO | Metadata not yet verified. |

### MISC-01

- Source ID: `MISC-01`
- Repository filename: `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Reference identifier: `MISC-01`
- Reference row: | MISC-01 | Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail | `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

### MISC-02

- Source ID: `MISC-02`
- Repository filename: `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf`
- Reference identifier: `MISC-02`
- Reference row: | MISC-02 | Electronic Voting Machine Mk IV Instruction Manual | `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

### MISC-03

- Source ID: `MISC-03`
- Repository filename: `sources/official/EVM Multipost.pdf`
- Reference identifier: `MISC-03`
- Reference row: | MISC-03 | EVM Multipost | `sources/official/EVM Multipost.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

## Relevant Source Extracts

- Official evidence excerpts already present in the repository are included above under `Official Evidence`.
- No separate repository source-excerpt file was identified for this claim.
- Original source reference: `ECI-01` -> `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Original source reference: `MISC-01` -> `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Original source reference: `MISC-02` -> `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf`
- Original source reference: `MISC-03` -> `sources/official/EVM Multipost.pdf`

## Cross References

Related claims:

- None explicitly identified in repository metadata.

Related findings:

- `COM-001`
- `HWA-001`
- `MEM-001`
- `VVPAT-001`

Related trust assumptions:

- None explicitly identified in repository metadata.

Related appendices:

- None explicitly identified in repository metadata.

Related report sections:

- Volume II: System Architecture and Trust Model (line 329)
- Volume IV: Trust Model and Security Assumptions (line 1044)

## Repository Validation

Missing evidence:

- None.

Missing source IDs:

- None.

Missing report sections:

- None.

Placeholder references:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

OCR verification flags:

- `EV-MISC-02-018`
- `EV-MISC-02-128`
- `EV-MISC-02-167`
- `EV-MISC-03-014`
- `EV-MISC-03-139`

TODO markers:

- `ECI-01`
- `EV-ECI-01-028`
- `EV-ECI-01-314`
- `EV-MISC-01-083`
- `MISC-01`
- `MISC-02`
- `MISC-03`

## Reviewer Workspace

### Official Evidence Summary

The linked official evidence entries document the claim recorded for `CLM-026`.

- Official claim: Official procedures describe use of the EVM Management System or software tools for status, inventory, user, or process tracking.
- Evidence IDs: `EV-ECI-01-004`, `EV-ECI-01-018`, `EV-ECI-01-024`, `EV-ECI-01-026`, `EV-ECI-01-028`, `EV-ECI-01-032`, `EV-ECI-01-034`, `EV-ECI-01-036`, `EV-ECI-01-043`, `EV-ECI-01-044`, `EV-ECI-01-097`, `EV-ECI-01-100`, `EV-ECI-01-109`, `EV-ECI-01-116`, `EV-ECI-01-152`, `EV-ECI-01-153`, `EV-ECI-01-154`, `EV-ECI-01-198`, `EV-ECI-01-238`, `EV-ECI-01-242`, `EV-ECI-01-285`, `EV-ECI-01-295`, `EV-ECI-01-296`, `EV-ECI-01-297`, `EV-ECI-01-298`, `EV-ECI-01-299`, `EV-ECI-01-301`, `EV-ECI-01-314`, `EV-ECI-01-367`, `EV-ECI-01-390`, `EV-MISC-01-059`, `EV-MISC-01-060`, `EV-MISC-01-079`, `EV-MISC-01-081`, `EV-MISC-01-083`, `EV-MISC-01-116`, `EV-MISC-01-130`, `EV-MISC-01-131`, `EV-MISC-01-134`, `EV-MISC-01-135`, `EV-MISC-02-018`, `EV-MISC-02-128`, `EV-MISC-02-167`, `EV-MISC-03-014`, `EV-MISC-03-139`
- Source IDs: `ECI-01`, `MISC-01`, `MISC-02`, `MISC-03`
- Volumes referenced: Volume II, Volume IV

### Independent Technical Evidence

No independent technical evidence is integrated in this compact reviewer section for this claim. The evaluation is limited to the cited repository evidence and the completed reviewer finding supplied for integration.

### Technical Analysis

No additional technical analysis is added in this integration pass. The claim is treated within the descriptive or procedural scope stated in the claim traceability matrix.

### Assurance Assessment

Supported within the stated claim scope. The assurance distinction remains limited: the repository records official documentation and procedural descriptions, but this integration does not independently verify implementation effectiveness, deployment completeness, operational compliance, or resistance to all tampering scenarios.

### Evidence Gaps

No claim-specific evidence gaps were supplied for this compact evaluation beyond the repository validation flags already present in this package, including placeholder references, OCR verification flags, and TODO markers where listed.

### Auditor Questions

No claim-specific auditor questions were supplied for this compact evaluation.

### Preliminary Finding

**Status: Supported**

**Rationale:** The repository evidence package contains official-document evidence for the claim as worded in the claim traceability matrix. This finding supports the presence and traceability of the official claim within the cited source material. It does not convert documented procedure into demonstrated implementation, official assertion into independent verification, architecture into deployment assurance, OTP firmware into firmware authenticity, or procedural controls into proof that tampering is impossible.

### References

Repository references used by this review package:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

Supporting evidence entries:

- `EV-ECI-01-004`
- `EV-ECI-01-018`
- `EV-ECI-01-024`
- `EV-ECI-01-026`
- `EV-ECI-01-028`
- `EV-ECI-01-032`
- `EV-ECI-01-034`
- `EV-ECI-01-036`
- `EV-ECI-01-043`
- `EV-ECI-01-044`
- `EV-ECI-01-097`
- `EV-ECI-01-100`
- `EV-ECI-01-109`
- `EV-ECI-01-116`
- `EV-ECI-01-152`
- `EV-ECI-01-153`
- `EV-ECI-01-154`
- `EV-ECI-01-198`
- `EV-ECI-01-238`
- `EV-ECI-01-242`
- `EV-ECI-01-285`
- `EV-ECI-01-295`
- `EV-ECI-01-296`
- `EV-ECI-01-297`
- `EV-ECI-01-298`
- `EV-ECI-01-299`
- `EV-ECI-01-301`
- `EV-ECI-01-314`
- `EV-ECI-01-367`
- `EV-ECI-01-390`
- `EV-MISC-01-059`
- `EV-MISC-01-060`
- `EV-MISC-01-079`
- `EV-MISC-01-081`
- `EV-MISC-01-083`
- `EV-MISC-01-116`
- `EV-MISC-01-130`
- `EV-MISC-01-131`
- `EV-MISC-01-134`
- `EV-MISC-01-135`
- `EV-MISC-02-018`
- `EV-MISC-02-128`
- `EV-MISC-02-167`
- `EV-MISC-03-014`
- `EV-MISC-03-139`

Related report volumes: Volume II, Volume IV

Related findings recorded in repository metadata: `COM-001`, `HWA-001`, `MEM-001`, `VVPAT-001`

Related trust assumptions recorded in repository metadata: None identified in repository metadata.

### Editorial Notes

Compact reviewer integration form used for this descriptive or procedural claim. No technical reassessment, claim split, or evidence reinterpretation was performed in this integration pass.

---

# CLM-027 Review Package

## Claim Information

Claim ID: CLM-027

Claim Title: Official procedures specify participation, supervision, signatures, access, or observation by officials, candidates, agents, parties, or observers.

Official Claim: Official procedures specify participation, supervision, signatures, access, or observation by officials, candidates, agents, parties, or observers.

Current CTM Status: Not Yet Evaluated

Volumes Referenced: Volume II, Volume IV

## Traceability

Evidence IDs:

- `EV-ECI-01-023`
- `EV-ECI-01-037`
- `EV-ECI-01-038`
- `EV-ECI-01-079`
- `EV-ECI-01-082`
- `EV-ECI-01-086`
- `EV-ECI-01-098`
- `EV-ECI-01-099`
- `EV-ECI-01-111`
- `EV-ECI-01-112`
- `EV-ECI-01-113`
- `EV-ECI-01-114`
- `EV-ECI-01-201`
- `EV-ECI-01-202`
- `EV-ECI-01-257`
- `EV-ECI-01-259`
- `EV-ECI-01-278`
- `EV-ECI-01-342`
- `EV-ECI-01-350`
- `EV-ECI-01-359`
- `EV-ECI-01-362`
- `EV-ECI-01-377`
- `EV-ECI-01-381`
- `EV-ECI-01-384`
- `EV-ECI-01-387`
- `EV-MISC-01-035`
- `EV-MISC-01-036`
- `EV-MISC-01-037`
- `EV-MISC-02-008`
- `EV-MISC-02-023`
- `EV-MISC-02-024`
- `EV-MISC-02-122`
- `EV-MISC-02-145`
- `EV-MISC-03-077`
- `EV-MISC-03-078`
- `EV-MISC-03-130`
- `EV-MISC-03-156`

Source IDs:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

Related Findings:

- `HWA-001`
- `MEM-001`
- `VVPAT-001`

Related Trust Assumptions:

- None explicitly identified in repository metadata.

## Official Evidence

### EV-ECI-01-023

- Evidence ID: `EV-ECI-01-023`
- Source ID: `ECI-01`
- Page Number: 12
- Exact extracted text:

```text
1% EVMs, 1000 votes in 2% EVMs and 500 votes in 2% EVMs), using VVPATs, in
the presence of political parties. Count Printed ballot slips of each VVPAT and tally with
the electronic result of the CU and show to the representatives of the political parties
present and take their signatures in a register at Annexure-6. as their confirmation of no
discrepancy between the electronic count and VVPAT paper slips.
```

- Repository notes: Section Title: e. No entrance of engineers, technicians or other technical staff except authorised engineers/; Topic: VVPAT; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-037

- Evidence ID: `EV-ECI-01-037`
- Source ID: `ECI-01`
- Page Number: 16
- Exact extracted text:

```text
During the General Elections to the Lok Sabha, the States/UTs may face the following scenarios:
Scenario No.1: When the entire district consists of the PC, the District Election Officer
(DEO) is the custodian of EVMs/VVPATs of that district and the Returning Officer of that PC.
Ex: PC consists of only one District-A having 9 Assembly Segments (AS) (a, b, c, d, e, f, g, h and
i).
District-A (1-PC = 9 AS: fully covered in District -A)
```

- Repository notes: Section Title: Provide the list of randomized BUs, CUs and VVPATs to each recognized political party; Topic: VVPAT; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-038

- Evidence ID: `EV-ECI-01-038`
- Source ID: `ECI-01`
- Page Number: 16
- Exact extracted text:

```text
a b c
d e f Shaded Area is PC
g h i
Scenario No.2: When the entire two or more districts consist of the PC, the DEOs are the
custodian of EVMs/VVPATs of the respective district and the DEO of one district is the
Returning Officer of that PC.
Ex: PC consists of two Districts-A & B. District-A having 9 AS (a, b, c, d, e, f, g, h and i) and
District-B having 4 AS (j, k, l and m). DEO of District-A is the RO of PC.
District-A District-B
```

- Repository notes: Section Title: Provide the list of randomized BUs, CUs and VVPATs to each recognized political party; Topic: VVPAT; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-079

- Evidence ID: `EV-ECI-01-079`
- Source ID: `ECI-01`
- Page Number: 29
- Exact extracted text:

```text
• DEOs are custodian of EVMs and VVPATs.
```

- Repository notes: Section Title: • DEOs are custodian of EVMs and VVPATs.; Topic: VVPAT; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-082

- Evidence ID: `EV-ECI-01-082`
- Source ID: `ECI-01`
- Page Number: 29
- Exact extracted text:

```text
(a) Allow the contesting candidates/their agents to follow the vehicles carrying EVMs and
VVPATs and give intimation in writing.
```

- Repository notes: Section Title: • DEOs are custodian of EVMs and VVPATs.; Topic: VVPAT; Testing / Preparation; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-086

- Evidence ID: `EV-ECI-01-086`
- Source ID: `ECI-01`
- Page Number: 29
- Exact extracted text:

```text
v. Guidelines to be followed in case of not keeping the EVMs and VVPATs pertaining to 1 AC/
PS in a single room:
```

- Repository notes: Section Title: • DEOs are custodian of EVMs and VVPATs.; Topic: VVPAT; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-098

- Evidence ID: `EV-ECI-01-098`
- Source ID: `ECI-01`
- Page Number: 31
- Exact extracted text:

```text
(f) DEO to video-graph the whole process of transfer/receipt of EVM.
TRANSPORTATION
Factory to State
• Transportation arrangement of New EVMs/VVPATs done by Manufacturer
• Consignee State/UT to depute its official at Factory with security personnel
• State/UT to bear the transportation charges of shifting of repaired EVM & VVPATs
```

- Repository notes: Section Title: 6.2.2 Lost/stolen EVMs; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Testing / Preparation; Manufacturing / Firmware; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-099

- Evidence ID: `EV-ECI-01-099`
- Source ID: `ECI-01`
- Page Number: 31
- Exact extracted text:

```text
Intra-State & Intra District Movement
• CEO is competent authority to issue permission to DEO for shifting under intimation to
the Commission
• Share list of EVMs/VVPATs to political parties/candidates/their representatives
• Smooth Movement to avoid physical damage.
• Proper entry of moving out the EVMs & VVPATs in the Master Stock Register/Move-
ment Register to be ensured by nominated officer with the acknowledgement from the
officer receiving the same.
```

- Repository notes: Section Title: 6.2.2 Lost/stolen EVMs; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-111

- Evidence ID: `EV-ECI-01-111`
- Source ID: `ECI-01`
- Page Number: 33
- Exact extracted text:

```text
b) Set up ‘EVM Control Room at DEO as well as CEO level for round-the-clock monitoring
and tracking through GPS Monitors and other related IT infrastructure/applications.
```

- Repository notes: Section Title: b) Set up ‘EVM Control Room at DEO as well as CEO level for round-the-clock monitoring; Topic: Official Technical / Procedural Claim; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-112

- Evidence ID: `EV-ECI-01-112`
- Source ID: `ECI-01`
- Page Number: 33
- Exact extracted text:

```text
c) Sector Officers shall not remove the EVMs and VVPATs from the authorized vehicles except
where required for election purpose or for safe storage at designated places.
```

- Repository notes: Section Title: b) Set up ‘EVM Control Room at DEO as well as CEO level for round-the-clock monitoring; Topic: VVPAT; Memory / Storage; Related Findings: MEM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-113

- Evidence ID: `EV-ECI-01-113`
- Source ID: `ECI-01`
- Page Number: 33
- Exact extracted text:

```text
d) DEO notifies the registration number and details of all vehicles carrying Reserve EVMs/
VVPATs along with the name of the Sector Officer to all political parties/candidates and
Observers in the district.
```

- Repository notes: Section Title: b) Set up ‘EVM Control Room at DEO as well as CEO level for round-the-clock monitoring; Topic: VVPAT; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-114

- Evidence ID: `EV-ECI-01-114`
- Source ID: `ECI-01`
- Page Number: 33
- Exact extracted text:

```text
e) DEO is responsible for the effective end-to-end GPS based tracking and monitoring.
f) The General Observer shall monitor the compliance of these instructions and record an
entry to this effect in the General Observers’ diary.
```

- Repository notes: Section Title: b) Set up ‘EVM Control Room at DEO as well as CEO level for round-the-clock monitoring; Topic: Official Technical / Procedural Claim; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-201

- Evidence ID: `EV-ECI-01-201`
- Source ID: `ECI-01`
- Page Number: 58
- Exact extracted text:

```text
14.3.3 In both the cases where the margin of votes is more or less than the total votes polled
in that machine(s), the Returning Officer/Counting Supervisor should press the “Total”
button of the Control Unit to see the total votes polled in that machine(s).
14.3.4 In case, total votes polled in the machine(s) tallies with the total votes polled mentioned
in the Form-17 C, the Returning Officer/Counting Supervisor should press the “Close”
button of the Control Unit(s) so that “Result” button can be pressed for getting result data.
```

- Repository notes: Section Title: 14.3.3 In both the cases where the margin of votes is more or less than the total votes polled; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-202

- Evidence ID: `EV-ECI-01-202`
- Source ID: `ECI-01`
- Page Number: 59
- Exact extracted text:

```text
14.3.5 Explain the entire issue to the candidates and/or their authorized agents and recording a
proceeding in this behalf with the signatures of the candidates/their authorized agents.
Returning Officer and Observer should send a detailed report to the Commission in the
format mentioned at Annexure-25.
14.3.6 In case, total votes polled in the machine(s) does not tally with the total votes polled
mentioned in the Form-17 C, Returning Officer should refer the matter to the Commission
and action to be taken as per the direction of the Commission. In such a case, the
Returning Officer and Observer should also send a detailed report to the Commission in
the format mentioned at Annexure-26, where the margin of votes between the candidates
having highest vote and the runner up is more than the votes polled in the Control Unit in
question, and in Annexure-27, where such margin is less.
14.4 Instructions in case of Control Unit does not display result at the time of Counting.
a) First install new power packs in CU to obtain Result. Even then CU does not display
result, keep the CU inside its carrying case and then under the Returning Officer’s
```

- Repository notes: Section Title: 14.3.5 Explain the entire issue to the candidates and/or their authorized agents and recording a; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-257

- Evidence ID: `EV-ECI-01-257`
- Source ID: `ECI-01`
- Page Number: 80
- Exact extracted text:

```text
a) any ballot box used at a polling station or at a place fixed for the poll is unlawfully taken
out of the custody of the presiding officer or the returning officer, or is accidentally or
intentionally destroyed or lost, or is damaged or tampered with, to such an extent, that the
result of the poll at that polling station or place cannot be ascertained; or
b) any voting machine develops a mechanical failure during the course of the recording of
votes; or]
c) any such error or irregularity in procedure as is likely to vitiate the poll is committed at a
```

- Repository notes: Section Title: a) any ballot box used at a polling station or at a place fixed for the poll is unlawfully taken; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-259

- Evidence ID: `EV-ECI-01-259`
- Source ID: `ECI-01`
- Page Number: 81
- Exact extracted text:

```text
[(1)] Whoever commits an offence of booth capturing shall be punishable with imprisonment for
a term which [shall not be less than one year but which may extend to three years and with
fine, and where such offence is committed by a person in the service of the Government, he
shall be punishable with imprisonment for a term which shall not be less than three years but
which may extend to five years and with fine].
Explanation.— For the purposes of [this sub-section and section 20B], “booth capturing”
includes, among other things, all or any of the following activities, namely:—
(a) seizure of a polling station or a place fixed for the poll by any person or persons, making
polling authorities surrender the ballot papers or voting machines and doing of any other act
which affects the orderly conduct of elections;
(b) taking possession of a polling station or a place fixed for the poll by any person or persons
and allowing only his or their own supporters to exercise their right to vote and [prevent
others from free exercise of their right to vote];
(c) [coercing or intimidating or threatening directly or indirectly] any elector and preventing him
```

- Repository notes: Section Title: polling station or at a place fixed for the poll, the returning officer shall forthwith report the; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-278

- Evidence ID: `EV-ECI-01-278`
- Source ID: `ECI-01`
- Page Number: 87
- Exact extracted text:

```text
49R. Closing of poll.—
(1) The presiding officer shall close a polling station at the hour fixed in that behalf
under section 56 and shall not thereafter admit any elector into the polling station:
```

- Repository notes: Section Title: more than one elector at any polling station on the same day: Provided further that before; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-342

- Evidence ID: `EV-ECI-01-342`
- Source ID: `ECI-01`
- Page Number: 125
- Exact extracted text:

```text
Name of political party Signature of
S. Name of Identity document
with party affiliation, if candidate/ his
No. candidate No. with date representative
any
```

- Repository notes: Section Title: Part-II; Topic: Official Technical / Procedural Claim; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-350

- Evidence ID: `EV-ECI-01-350`
- Source ID: `ECI-01`
- Page Number: 131
- Exact extracted text:

```text
Name of Polling Name of Name of Signature of Polling
S. No. Agent
Agent Party Candidate
```

- Repository notes: Section Title: (b) Following polling agents witness the replacement process:; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-359

- Evidence ID: `EV-ECI-01-359`
- Source ID: `ECI-01`
- Page Number: 134
- Exact extracted text:

```text
S. Name of Signature of
Name of Polling Agent Name of Party Polling Agent
No. Candidate
```

- Repository notes: Section Title: S. No. Particulars BU CU VVPAT; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-362

- Evidence ID: `EV-ECI-01-362`
- Source ID: `ECI-01`
- Page Number: 135
- Exact extracted text:

```text
Name of Name of Signature of
S. No. Name of Polling Agent Polling Agent
Party Candidate
```

- Repository notes: Section Title: Page 135; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-377

- Evidence ID: `EV-ECI-01-377`
- Source ID: `ECI-01`
- Page Number: 142
- Exact extracted text:

```text
Signature of Counting Agents 1……………………..
2……………………..
3……………………..
Signature of Counting Supervisor
Signature of Returning Officer
Signature of General Observer
```

- Repository notes: Section Title: Mandatory verification of paper slips of VVPAT of 01 randomly; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-381

- Evidence ID: `EV-ECI-01-381`
- Source ID: `ECI-01`
- Page Number: 145
- Exact extracted text:

```text
5.
6.
Total
Whether the total number of votes shown above tallies with the total number of votes shown
against item 6 of Part I or any discrepancy noticed between the two totals.(YES/NO)
Place…………………..
Date…………………….
Signature of Counting Supervisor
Name of candidate/election agent/counting agent Full signature
1.
2.
3.
4.
5.
```

- Repository notes: Section Title: Page 145; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-384

- Evidence ID: `EV-ECI-01-384`
- Source ID: `ECI-01`
- Page Number: 146
- Exact extracted text:

```text
6. Total number of votes recorded as per voting machine:………………………………….
7. Whether the total number of votes as shown against item 6 tallies with the total number
of votes as shown against item 2 minus numbers of voters deciding not to record votes
as against item 3 minus number of voters as against item 4(i.e. 2-3-4) or any discrepancy
noticed:…………………………………
8. NumberofvoterstowhomtenderedBallotpaperswereissuedunderrule49P:…………..
9. Number of tendered Ballot papers: Sl.No.
Total From To
(a) received for use …………………………………………………
(b) issued to electors …………………………………………………
(c) not used and returned ………………………………………....………
10. Account of papers seals
Signature of polling agents
```

- Repository notes: Section Title: Page 146; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Manufacturing / Firmware; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-387

- Evidence ID: `EV-ECI-01-387`
- Source ID: `ECI-01`
- Page Number: 148
- Exact extracted text:

```text
(1) (2) (3) (4) (5)
1.
2.
3.
4.
5.
6.
Total
Whether the total number of votes shown above tallies with the total number of votes shown
against item 6 of Part I or any discrepancy noticed between the two totals.
Place…………………..
Date…………………….
Signature of Counting Supervisor
Name of candidate/election agent/counting agent Full signature
```

- Repository notes: Section Title: PART II- RESULT OF COUNTING; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-035

- Evidence ID: `EV-MISC-01-035`
- Source ID: `MISC-01`
- Page Number: 27
- Exact extracted text:

```text
BU & VVPAT
Presiding
Officer with CU
Officer
Voter 27
```

- Repository notes: Section Title: POLLING STATION LAYOUT; Topic: VVPAT; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-036

- Evidence ID: `EV-MISC-01-036`
- Source ID: `MISC-01`
- Page Number: 29
- Exact extracted text:

```text
Officers Involved in EVM-VVPAT Management
District Election Officer (DEO)
```

- Repository notes: Section Title: Officers Involved in EVM-VVPAT Management; Topic: VVPAT; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-037

- Evidence ID: `EV-MISC-01-037`
- Source ID: `MISC-01`
- Page Number: 29
- Exact extracted text:

```text
NOTE: EVM-VVPAT Nodal and Sector Officers are also involved in the overall EVM-VVPAT
Management
```

- Repository notes: Section Title: Officers Involved in EVM-VVPAT Management; Topic: VVPAT; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-02-008

- Evidence ID: `EV-MISC-02-008`
- Source ID: `MISC-02`
- Page Number: 6
- Exact extracted text:

```text
A Prior to the Date of Poll (At the Returning Officer’s Headquarters) 41 ,
B Day of Poll (At the Polling Station) 42
```

- Repository notes: Section Title: A Prior to the Date of Poll (At the Returning Officer’s Headquarters) 41 ,; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-023

- Evidence ID: `EV-MISC-02-023`
- Source ID: `MISC-02`
- Page Number: 12
- Exact extracted text:

```text
when the ‘Ballot’ button on the Control Unit is pressed by the Presiding Officer to
enable the voter to cast his / her vote. It goes OFF when the voter has cast his / her
vote.
13. The Slide Switch Window is on the top right side. The Slide Switch inside the Ballot |
Unit can be operated to reveal through the window, the numbers ‘1’, ‘2’, ‘3’ and
‘4°. When only one Ballot Unit is to be used, the switch is operated to show the ,
number ‘1’ through the window. If a second Ballot Unit is used, the switch in that |
unit is operated to display the number ‘2’ through the window and so on. The Slide
Switch is arrested in its position when top cover of BU is closed. |
14. The voter records his / her vote by pressing the Candidate’s button against the
| name and symbol of the candidate of his / her choice. When the button is pressed,
| the Lamp (Candidate’s Lamp) on the left side of that button glows RED and the
| voter’s choice is recorded. ,
| 15. The Ballot Unit has a provision for inserting on its top face the ballot paper in which '
```

- Repository notes: Section Title: when the ‘Ballot’ button on the Control Unit is pressed by the Presiding Officer to; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-024

- Evidence ID: `EV-MISC-02-024`
- Source ID: `MISC-02`
- Page Number: 12
- Exact extracted text:

```text
. the Sl. Nos., Names and Symbols of the contesting candidates are printed. A
transparent acrylic screen (ballot paper screen) protects the ballot Paper.
16. The top cover of the Ballot Unit is opened by pressing simultaneously, towards the
right, the latches at the top and bottom of the right edge of the unit. The inside of the
unit is as in Fig. 5. Sixteen candidate’s buttons are visible, each having an associated
masking tab. The buttons, which are required to be used, should not be covered or
masked. The buttons not required to be used should be covered or masked with their
associated masking tabs.
;
‘
J Ly : Fs
```

- Repository notes: Section Title: when the ‘Ballot’ button on the Control Unit is pressed by the Presiding Officer to; Topic: Hardware Description; Testing / Preparation; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-122

- Evidence ID: `EV-MISC-02-122`
- Source ID: `MISC-02`
- Page Number: 43
- Exact extracted text:

```text
|
Presiding Officer's seal and also with the seals of such polling agents as are
present and desirous of putting their seals.
```

- Repository notes: Section Title: Page 43; Topic: Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-145

- Evidence ID: `EV-MISC-02-145`
- Source ID: `MISC-02`
- Page Number: 49
- Exact extracted text:

```text
2. Press the ‘Ballot’ button on the Control Unit on completion of identification of first
voter, application of indelible ink and obtaining his / her signature / thumb
impression.
```

- Repository notes: Section Title: 1. Press the ‘Total’ button and ensure that the total number of votes polled is zero.; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-077

- Evidence ID: `EV-MISC-03-077`
- Source ID: `MISC-03`
- Page Number: 39
- Exact extracted text:

```text
2. After taking out the Ballot Unit from the carrying case, the top cover of the unit may be
opened carefully by pressing simultaneously, towards the right, the latches at the top and
bottom on the right edge of the unit (Fig. 14) and swinging the cover up (Fig. 5).
```

- Repository notes: Section Title: 1. Before supplying the EVMs to the Presiding Officers for use at polling stations, the machines; Topic: Hardware Description; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-078

- Evidence ID: `EV-MISC-03-078`
- Source ID: `MISC-03`
- Page Number: 39
- Exact extracted text:

```text
3. The Ballot Unit is prepared by the Returning Officer by:
```

- Repository notes: Section Title: 1. Before supplying the EVMs to the Presiding Officers for use at polling stations, the machines; Topic: Hardware Description; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-130

- Evidence ID: `EV-MISC-03-130`
- Source ID: `MISC-03`
- Page Number: 62
- Exact extracted text:

```text
I — a a —— z:
-55-
PROCEDURE DURING POLL
14, The polling shall commence at the hour fixed for such commencement. Press the ‘Total’
button and ensure that the total votes are zero. After all the procedural requirements
relating to identification of voter, application of indelible ink on his / her forefinger and
obtaining his / her signature / thumb impression in the Register of Voters have been
completed with regard to the first voter, the voter concerned has to be allowed for
recording his / her vote. For that purpose, press the ‘Ballot’ button on Ballot section of
the Control Unit which would make the Ballot Unit ready for recording of the vote by that |
voter as has been explained in Para 9 (a) of this Chapter.
CAUTION : Confirm the recording of votes by the machine duly pressing the
‘Total’ button, after completion of first or second vote.
15. Repeat that procedure in the case of every subsequent voter. It should be ensured that
```

- Repository notes: Section Title: Page 62; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-156

- Evidence ID: `EV-MISC-03-156`
- Source ID: `MISC-03`
- Page Number: 70
- Exact extracted text:

```text
- 64 -
APPENDIX
SUMMARY OF OPERATIONS
A. PRIOR TO THE DATE OF POLL (AT THE RETURNING OFFICER’S
HEADQUARTERS)
a
BALLOT UNIT CONTROL UNIT
es
```

- Repository notes: Section Title: 2. Insert the ballot paper properly under Ballot 2. Install new Battery (power pack).; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

## Source Inventory

### ECI-01

- Source ID: `ECI-01`
- Repository filename: `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Reference identifier: `ECI-01`
- Reference row: | ECI-01 | Manual on Electronic Voting Machine and VVPAT | `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf` | ECI, inferred from filename | TODO | TODO | Metadata not yet verified. |

### MISC-01

- Source ID: `MISC-01`
- Repository filename: `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Reference identifier: `MISC-01`
- Reference row: | MISC-01 | Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail | `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

### MISC-02

- Source ID: `MISC-02`
- Repository filename: `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf`
- Reference identifier: `MISC-02`
- Reference row: | MISC-02 | Electronic Voting Machine Mk IV Instruction Manual | `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

### MISC-03

- Source ID: `MISC-03`
- Repository filename: `sources/official/EVM Multipost.pdf`
- Reference identifier: `MISC-03`
- Reference row: | MISC-03 | EVM Multipost | `sources/official/EVM Multipost.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

## Relevant Source Extracts

- Official evidence excerpts already present in the repository are included above under `Official Evidence`.
- No separate repository source-excerpt file was identified for this claim.
- Original source reference: `ECI-01` -> `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Original source reference: `MISC-01` -> `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Original source reference: `MISC-02` -> `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf`
- Original source reference: `MISC-03` -> `sources/official/EVM Multipost.pdf`

## Cross References

Related claims:

- None explicitly identified in repository metadata.

Related findings:

- `HWA-001`
- `MEM-001`
- `VVPAT-001`

Related trust assumptions:

- None explicitly identified in repository metadata.

Related appendices:

- None explicitly identified in repository metadata.

Related report sections:

- Volume II: System Architecture and Trust Model (line 329)
- Volume IV: Trust Model and Security Assumptions (line 1044)

## Repository Validation

Missing evidence:

- None.

Missing source IDs:

- None.

Missing report sections:

- None.

Placeholder references:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

OCR verification flags:

- `EV-MISC-02-008`
- `EV-MISC-02-023`
- `EV-MISC-02-024`
- `EV-MISC-02-122`
- `EV-MISC-02-145`
- `EV-MISC-03-077`
- `EV-MISC-03-078`
- `EV-MISC-03-130`
- `EV-MISC-03-156`

TODO markers:

- `ECI-01`
- `EV-ECI-01-111`
- `EV-ECI-01-114`
- `EV-ECI-01-278`
- `EV-ECI-01-342`
- `EV-ECI-01-350`
- `EV-ECI-01-359`
- `EV-ECI-01-362`
- `EV-ECI-01-377`
- `EV-ECI-01-381`
- `EV-ECI-01-387`
- `EV-MISC-02-008`
- `MISC-01`
- `MISC-02`
- `MISC-03`

## Reviewer Workspace

### Official Evidence Summary

The linked official evidence entries document the claim recorded for `CLM-027`.

- Official claim: Official procedures specify participation, supervision, signatures, access, or observation by officials, candidates, agents, parties, or observers.
- Evidence IDs: `EV-ECI-01-023`, `EV-ECI-01-037`, `EV-ECI-01-038`, `EV-ECI-01-079`, `EV-ECI-01-082`, `EV-ECI-01-086`, `EV-ECI-01-098`, `EV-ECI-01-099`, `EV-ECI-01-111`, `EV-ECI-01-112`, `EV-ECI-01-113`, `EV-ECI-01-114`, `EV-ECI-01-201`, `EV-ECI-01-202`, `EV-ECI-01-257`, `EV-ECI-01-259`, `EV-ECI-01-278`, `EV-ECI-01-342`, `EV-ECI-01-350`, `EV-ECI-01-359`, `EV-ECI-01-362`, `EV-ECI-01-377`, `EV-ECI-01-381`, `EV-ECI-01-384`, `EV-ECI-01-387`, `EV-MISC-01-035`, `EV-MISC-01-036`, `EV-MISC-01-037`, `EV-MISC-02-008`, `EV-MISC-02-023`, `EV-MISC-02-024`, `EV-MISC-02-122`, `EV-MISC-02-145`, `EV-MISC-03-077`, `EV-MISC-03-078`, `EV-MISC-03-130`, `EV-MISC-03-156`
- Source IDs: `ECI-01`, `MISC-01`, `MISC-02`, `MISC-03`
- Volumes referenced: Volume II, Volume IV

### Independent Technical Evidence

No independent technical evidence is integrated in this compact reviewer section for this claim. The evaluation is limited to the cited repository evidence and the completed reviewer finding supplied for integration.

### Technical Analysis

No additional technical analysis is added in this integration pass. The claim is treated within the descriptive or procedural scope stated in the claim traceability matrix.

### Assurance Assessment

Supported within the stated claim scope. The assurance distinction remains limited: the repository records official documentation and procedural descriptions, but this integration does not independently verify implementation effectiveness, deployment completeness, operational compliance, or resistance to all tampering scenarios.

### Evidence Gaps

No claim-specific evidence gaps were supplied for this compact evaluation beyond the repository validation flags already present in this package, including placeholder references, OCR verification flags, and TODO markers where listed.

### Auditor Questions

No claim-specific auditor questions were supplied for this compact evaluation.

### Preliminary Finding

**Status: Supported**

**Rationale:** The repository evidence package contains official-document evidence for the claim as worded in the claim traceability matrix. This finding supports the presence and traceability of the official claim within the cited source material. It does not convert documented procedure into demonstrated implementation, official assertion into independent verification, architecture into deployment assurance, OTP firmware into firmware authenticity, or procedural controls into proof that tampering is impossible.

### References

Repository references used by this review package:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

Supporting evidence entries:

- `EV-ECI-01-023`
- `EV-ECI-01-037`
- `EV-ECI-01-038`
- `EV-ECI-01-079`
- `EV-ECI-01-082`
- `EV-ECI-01-086`
- `EV-ECI-01-098`
- `EV-ECI-01-099`
- `EV-ECI-01-111`
- `EV-ECI-01-112`
- `EV-ECI-01-113`
- `EV-ECI-01-114`
- `EV-ECI-01-201`
- `EV-ECI-01-202`
- `EV-ECI-01-257`
- `EV-ECI-01-259`
- `EV-ECI-01-278`
- `EV-ECI-01-342`
- `EV-ECI-01-350`
- `EV-ECI-01-359`
- `EV-ECI-01-362`
- `EV-ECI-01-377`
- `EV-ECI-01-381`
- `EV-ECI-01-384`
- `EV-ECI-01-387`
- `EV-MISC-01-035`
- `EV-MISC-01-036`
- `EV-MISC-01-037`
- `EV-MISC-02-008`
- `EV-MISC-02-023`
- `EV-MISC-02-024`
- `EV-MISC-02-122`
- `EV-MISC-02-145`
- `EV-MISC-03-077`
- `EV-MISC-03-078`
- `EV-MISC-03-130`
- `EV-MISC-03-156`

Related report volumes: Volume II, Volume IV

Related findings recorded in repository metadata: `HWA-001`, `MEM-001`, `VVPAT-001`

Related trust assumptions recorded in repository metadata: None identified in repository metadata.

### Editorial Notes

Compact reviewer integration form used for this descriptive or procedural claim. No technical reassessment, claim split, or evidence reinterpretation was performed in this integration pass.

---

# CLM-028 Review Package

## Claim Information

Claim ID: CLM-028

Claim Title: Official procedures specify accessibility arrangements such as Braille signage or dummy ballot sheets.

Official Claim: Official procedures specify accessibility arrangements such as Braille signage or dummy ballot sheets.

Current CTM Status: Not Yet Evaluated

Volumes Referenced: Volume II, Volume V

## Traceability

Evidence IDs:

- `EV-ECI-01-143`
- `EV-ECI-01-144`
- `EV-ECI-01-145`
- `EV-ECI-01-146`
- `EV-ECI-01-147`
- `EV-ECI-01-148`
- `EV-ECI-01-149`
- `EV-ECI-01-150`
- `EV-ECI-01-151`
- `EV-ECI-01-244`
- `EV-MISC-01-119`
- `EV-MISC-01-120`
- `EV-MISC-02-014`
- `EV-MISC-02-021`
- `EV-MISC-03-012`

Source IDs:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

Related Findings:

- `COM-001`
- `HWA-001`
- `MEM-001`
- `VVPAT-001`

Related Trust Assumptions:

- None explicitly identified in repository metadata.

## Official Evidence

### EV-ECI-01-143

- Evidence ID: `EV-ECI-01-143`
- Source ID: `ECI-01`
- Page Number: 39
- Exact extracted text:

```text
c. Tally the electronic result with paper count. Allow Candidates/their representatives to pick
machines randomly for this purpose.
d. Allow representatives of candidates to do the mock poll themselves and take their signatures
in a register in Annexure– 19 as token of having done mock poll themselves.
e. Ensure that the pink paper seal of the CU applied at the time of FLC is not damaged in any
manner during commissioning.
8.4.6. Supervision of the preparation: RO or one of the AROs will supervise the preparation
of EVMs/VVPATs under videography.
8.4.7. Introduction of Braille Signage Features in EVM: Make Additional Arrangements to
facilitate visually impaired electors to exercise their franchise.
(a) Do not paste any sticker on Braille on the right of the blue button (voting button) on the
BU because it has embossed serial numbers of the candidates in Braille signage.
(b) After finalization of list of the contesting candidates, immediately send the list of contesting
candidates to the Devnar Foundation for Blind/National Blind Association or to any other
```

- Repository notes: Section Title: c. Tally the electronic result with paper count. Allow Candidates/their representatives to pick; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-144

- Evidence ID: `EV-ECI-01-144`
- Source ID: `ECI-01`
- Page Number: 39
- Exact extracted text:

```text
source available for preparation of Dummy Ballot Sheets which contains the serial
numbers of the contesting candidates, names of the candidate arranged in the same serial
numbers order in which their names appear on the ballot paper on the BU.
(c) Indicate the party affiliation of each of the candidates by printing the name of the political
party concerned against the name of candidate. In the case of Independent candidates, print
the word “Independent”.
```

- Repository notes: Section Title: c. Tally the electronic result with paper count. Allow Candidates/their representatives to pick; Topic: Testing / Preparation; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-145

- Evidence ID: `EV-ECI-01-145`
- Source ID: `ECI-01`
- Page Number: 40
- Exact extracted text:

```text
(d) Prepare Dummy Ballot Sheet in regional languages (i.e. language printed on actual Ballot
Paper) in addition to English and supply a copy of the same to each of the PS.
(e) If more than 1 BU is used at a polling station, print separate dummy ballot sheet for each
BU.
8.5 Preparation of Dummy Ballot Sheet:
(i) Give serial Numbers in each Dummy Ballot Sheet from 01 to 16 i.e. If number of contesting
candidates are 19 including NOTA, number the serial number for the candidates in first
Dummy Ballot Sheet as 01 to 16 as mentioned on the Ballot Paper of first BU. For contesting
candidates at serial number 17-19 of BU-2, start the serial numbers again from 01 on 2nd
Dummy Ballot Sheet.
(ii) If more than 1 BU is used, print BU-01 in Braille on the TOP MIDDLE PART of first
Dummy Ballot Sheet and BU-02 in second dummy ballot sheet and so on.
(iii) Similarly, print Braille stickers ‘BU-01’, ‘BU-02’ and so on and affix on the corresponding
BU on the TOP MIDDLE PART’.
```

- Repository notes: Section Title: (d) Prepare Dummy Ballot Sheet in regional languages (i.e. language printed on actual Ballot; Topic: Testing / Preparation; Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-146

- Evidence ID: `EV-ECI-01-146`
- Source ID: `ECI-01`
- Page Number: 40
- Exact extracted text:

```text
(ix) Give the Dummy Ballot Sheet in Braille to the visually impaired voter on her request if she
prefers to cast her vote with the help of same. After she studies the contents of Dummy
```

- Repository notes: Section Title: (d) Prepare Dummy Ballot Sheet in regional languages (i.e. language printed on actual Ballot; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-147

- Evidence ID: `EV-ECI-01-147`
- Source ID: `ECI-01`
- Page Number: 40
- Exact extracted text:

```text
Ballot Sheet, allow her to proceed to the voting compartment to cast her vote.
(x) Such electors after reading the Dummy Ballot Sheet will be able to cast their vote by reading
the serial number of the candidate of their choice on the numeric sticker fixed on the EVM.
(xi) After the voter has cast her vote, ensure that the Dummy Ballot Sheet delivered to the voter
is returned to the Presiding Officer.
```

- Repository notes: Section Title: (d) Prepare Dummy Ballot Sheet in regional languages (i.e. language printed on actual Ballot; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-148

- Evidence ID: `EV-ECI-01-148`
- Source ID: `ECI-01`
- Page Number: 41
- Exact extracted text:

```text
(xii) After the close of poll, seal the Dummy Ballot Sheet in separate cover suprescribed “Dummy
Ballot Sheet” for visually impaired and send to the RO along with other Non-Statutory
forms.
(xiii) Keep a record of all such voters (who avail of the facility of Braille Sheet) in the following
Proforma and submit the same to the RO along with the EVM. RO will consolidate all the
information supplied by the Presiding Officers in this regard and submit the same to the
Commission through the CEO after declaration of result.
```

- Repository notes: Section Title: (xii) After the close of poll, seal the Dummy Ballot Sheet in separate cover suprescribed “Dummy; Topic: Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-149

- Evidence ID: `EV-ECI-01-149`
- Source ID: `ECI-01`
- Page Number: 41
- Exact extracted text:

```text
S.No. Number Number of such Number of such Number of
of visually voters who used voters who did not use voters who
impaired voters dummy ballot dummy ballot sheet and used both the
turned up for sheet in Braille preferred to vote using facilities
voting the provision of
```

- Repository notes: Section Title: (xii) After the close of poll, seal the Dummy Ballot Sheet in separate cover suprescribed “Dummy; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-150

- Evidence ID: `EV-ECI-01-150`
- Source ID: `ECI-01`
- Page Number: 41
- Exact extracted text:

```text
8.6. Destruction of VVPAT paper slips taken out during commissioning of EVMs and
VVPATs: VVPAT slips generated during Commissioning of EVM & VVPATs disposed off by
using Paper Shredding machine on daily basis in the presence of Returning Officer/Assistant
Returning Officer.
```

- Repository notes: Section Title: (xii) After the close of poll, seal the Dummy Ballot Sheet in separate cover suprescribed “Dummy; Topic: VVPAT; Hardware Description; Testing / Preparation; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-151

- Evidence ID: `EV-ECI-01-151`
- Source ID: `ECI-01`
- Page Number: 41
- Exact extracted text:

```text
Note:
In case any BU or CU does not work properly during commissioning of EVMs & VVPATs,
dispersal of polling parties or during mock-poll at polling station, the concerned unit (i.e. in
case BU or CU does not work properly, replace only BU or CU respectively from the
reserve one).
```

- Repository notes: Section Title: (xii) After the close of poll, seal the Dummy Ballot Sheet in separate cover suprescribed “Dummy; Topic: VVPAT; Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-244

- Evidence ID: `EV-ECI-01-244`
- Source ID: `ECI-01`
- Page Number: 76
- Exact extracted text:

```text
CU VVPAT BU
An EVM consists of two units, namely, Control Unit (CU) and Balloting Unit (BU) with a cable
(5 mt. long) for connecting the both. A Balloting Unit caters upto 16 candidates. In case of M3-
EVMs, 24 (Twenty Four) Balloting Units can be cascaded together for catering to 384 candidates
(including NOTA) which can be used with one Control Unit. It runs on a power pack (Battery)
having 7.5 volts. In case of M3 EVM, power packs are inserted in 5th, 9th, 13th, 17th& 21st
Balloting Units, if more than 4 BUs are connected to a Control Unit. On the right side of the BU
along the candidates’ vote button, digits 1 to 16 are embossed in Braille signage for guidance of
visually impaired electors.
Voter Verifiable Paper Audit Trail is an independent system attached with the Electronic Voting
Machines that allows the voters to verify that their votes are cast as intended. When a vote is cast,
a slip is printed on the VVPAT printer containing the serial number, name and symbol of the
candidate and remains exposed through a transparent window for about 7 seconds. Thereafter,
this printed slip automatically gets cut and falls in sealed drop box of the VVPAT.
```

- Repository notes: Section Title: CU VVPAT BU; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-119

- Evidence ID: `EV-MISC-01-119`
- Source ID: `MISC-01`
- Page Number: 80
- Exact extracted text:

```text
Introduction of Braille Signage Features in EVM:
Make Additional Arrangements to facilitate visually impaired electors to exercise their franchise.
• Do not paste any sticker on Braille on the right of the blue button (voting button) on the BU
because it has embossed serial numbers of the candidates in Braille signage.
• After finalization of list of the contesting candidates, immediately send the list of contesting
candidates to the Devnar Foundation for Blind/National Blind Association or to any other source
available for preparation of Dummy Ballot Sheets
Preparation of Dummy Ballot Sheet:
Give serial Numbers in each Dummy Ballot Sheet from 01 to 16 i.e. If number of contesting
candidates are 19 including NOTA, number the serial number for the candidates in first Dummy Ballot
Sheet as 01 to 16 as mentioned on the Ballot Paper of first BU. For contesting candidates at serial
number 17-19 of BU-2, start the serial numbers again from 01 on 2nd Dummy Ballot Sheet.
If more than 1 BU is used, print BU-01 in Braille on the TOP MIDDLE PART of first Dummy Ballot
Sheet and BU-02 in second dummy ballot sheet and so on.
```

- Repository notes: Section Title: Introduction of Braille Signage Features in EVM:; Topic: Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-120

- Evidence ID: `EV-MISC-01-120`
- Source ID: `MISC-01`
- Page Number: 80
- Exact extracted text:

```text
Similarly, print Braille stickers ‘BU-01’, ‘BU-02’ and so on and affix on the corresponding BU on
the TOP MIDDLE PART’.
```

- Repository notes: Section Title: Introduction of Braille Signage Features in EVM:; Topic: Official Technical / Procedural Claim; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-02-014

- Evidence ID: `EV-MISC-02-014`
- Source ID: `MISC-02`
- Page Number: 9
- Exact extracted text:

```text
{|
w Die
- Real Time Clock (RTC) : The real time clock is used to display the current time
and date. The current date and time is displayed with ‘power on’ and on pressing
the ‘Total’ button. Any malfunction of the RTC shall be displayed by “CLOCK
ERROR’ and all other functions will be working.
- Status of Battery Power : Battery Power status is displayed. If change of battery
is required, it also displays ‘CHANGE BATTERY’.
BS i * Power save mode : The unit goes into power save mode in idle state, thus
enhancing the life of the power pack.
| - Print : The result of poll data can be printed, if required.
| - Braille : Moulding of Braille on the Ballot Unit for visually challenged persons.
| 3. EVMoperates on a special power pack (commonly known as Battery). It is tamper-proof,
| error-free and easy to operate. It is easily portable. The polling information once ;
```

- Repository notes: Section Title: Page 9; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-021

- Evidence ID: `EV-MISC-02-021`
- Source ID: `MISC-02`
- Page Number: 11
- Exact extracted text:

```text
| 4 Pie \ Ne CANDIDATES’ SERIAL
4 Va OF se NUMBER (1 TO 16) IN
9-PIN MALE ‘ ns Cai BRAILLE SIGNAGE
| CONNECTOR ( yo cate
| FIG. 3 Ballot Unit
|
```

- Repository notes: Section Title: | 4 Pie \ Ne CANDIDATES’ SERIAL; Topic: Hardware Description; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-012

- Evidence ID: `EV-MISC-03-012`
- Source ID: `MISC-03`
- Page Number: 9
- Exact extracted text:

```text
- Print : The result of poll data can be printed, if required.
| - Braille : Moulding of Braille numerals on the Ballot Unit for visually challenged
| persons.
8. EVM - Muiti Post operates on a special power pack (commonly known as Battery).
The polling information once recorded is retained in its memory even when the battery
(power pack) is removed.
9. The machine, which is according to the design approved by the State Election Commission
(SEC), is manufactured by Bharat Electronics Limited (BEL). It is the end product of
considerable experience and extensive trials in Indian Elections under the guidance of
| the Election Commission of India (ECI).
10. This chapter aims at introducing the machine and familiarising the electoral officials with
its functioning.
HANDLE
panied HANDLE
```

- Repository notes: Section Title: - Print : The result of poll data can be printed, if required.; Topic: Hardware Description; Vote Recording / Counting; Memory / Storage; Manufacturing / Firmware; Related Findings: HWA-001, MEM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

## Source Inventory

### ECI-01

- Source ID: `ECI-01`
- Repository filename: `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Reference identifier: `ECI-01`
- Reference row: | ECI-01 | Manual on Electronic Voting Machine and VVPAT | `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf` | ECI, inferred from filename | TODO | TODO | Metadata not yet verified. |

### MISC-01

- Source ID: `MISC-01`
- Repository filename: `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Reference identifier: `MISC-01`
- Reference row: | MISC-01 | Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail | `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

### MISC-02

- Source ID: `MISC-02`
- Repository filename: `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf`
- Reference identifier: `MISC-02`
- Reference row: | MISC-02 | Electronic Voting Machine Mk IV Instruction Manual | `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

### MISC-03

- Source ID: `MISC-03`
- Repository filename: `sources/official/EVM Multipost.pdf`
- Reference identifier: `MISC-03`
- Reference row: | MISC-03 | EVM Multipost | `sources/official/EVM Multipost.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

## Relevant Source Extracts

- Official evidence excerpts already present in the repository are included above under `Official Evidence`.
- No separate repository source-excerpt file was identified for this claim.
- Original source reference: `ECI-01` -> `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Original source reference: `MISC-01` -> `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Original source reference: `MISC-02` -> `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf`
- Original source reference: `MISC-03` -> `sources/official/EVM Multipost.pdf`

## Cross References

Related claims:

- None explicitly identified in repository metadata.

Related findings:

- `COM-001`
- `HWA-001`
- `MEM-001`
- `VVPAT-001`

Related trust assumptions:

- None explicitly identified in repository metadata.

Related appendices:

- None explicitly identified in repository metadata.

Related report sections:

- Volume II: System Architecture and Trust Model (line 329)
- Volume V: Digital Vote Recording Architecture (line 1378)

## Repository Validation

Missing evidence:

- None.

Missing source IDs:

- None.

Missing report sections:

- None.

Placeholder references:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

OCR verification flags:

- `EV-MISC-02-014`
- `EV-MISC-02-021`
- `EV-MISC-03-012`

TODO markers:

- `ECI-01`
- `EV-ECI-01-144`
- `EV-ECI-01-145`
- `EV-ECI-01-146`
- `EV-ECI-01-147`
- `EV-ECI-01-149`
- `EV-MISC-01-119`
- `EV-MISC-01-120`
- `MISC-01`
- `MISC-02`
- `MISC-03`

## Reviewer Workspace

### Official Evidence Summary

The linked official evidence entries document the claim recorded for `CLM-028`.

- Official claim: Official procedures specify accessibility arrangements such as Braille signage or dummy ballot sheets.
- Evidence IDs: `EV-ECI-01-143`, `EV-ECI-01-144`, `EV-ECI-01-145`, `EV-ECI-01-146`, `EV-ECI-01-147`, `EV-ECI-01-148`, `EV-ECI-01-149`, `EV-ECI-01-150`, `EV-ECI-01-151`, `EV-ECI-01-244`, `EV-MISC-01-119`, `EV-MISC-01-120`, `EV-MISC-02-014`, `EV-MISC-02-021`, `EV-MISC-03-012`
- Source IDs: `ECI-01`, `MISC-01`, `MISC-02`, `MISC-03`
- Volumes referenced: Volume II, Volume V

### Independent Technical Evidence

No independent technical evidence is integrated in this compact reviewer section for this claim. The evaluation is limited to the cited repository evidence and the completed reviewer finding supplied for integration.

### Technical Analysis

No additional technical analysis is added in this integration pass. The claim is treated within the descriptive or procedural scope stated in the claim traceability matrix.

### Assurance Assessment

Supported within the stated claim scope. The assurance distinction remains limited: the repository records official documentation and procedural descriptions, but this integration does not independently verify implementation effectiveness, deployment completeness, operational compliance, or resistance to all tampering scenarios.

### Evidence Gaps

No claim-specific evidence gaps were supplied for this compact evaluation beyond the repository validation flags already present in this package, including placeholder references, OCR verification flags, and TODO markers where listed.

### Auditor Questions

No claim-specific auditor questions were supplied for this compact evaluation.

### Preliminary Finding

**Status: Supported**

**Rationale:** The repository evidence package contains official-document evidence for the claim as worded in the claim traceability matrix. This finding supports the presence and traceability of the official claim within the cited source material. It does not convert documented procedure into demonstrated implementation, official assertion into independent verification, architecture into deployment assurance, OTP firmware into firmware authenticity, or procedural controls into proof that tampering is impossible.

### References

Repository references used by this review package:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

Supporting evidence entries:

- `EV-ECI-01-143`
- `EV-ECI-01-144`
- `EV-ECI-01-145`
- `EV-ECI-01-146`
- `EV-ECI-01-147`
- `EV-ECI-01-148`
- `EV-ECI-01-149`
- `EV-ECI-01-150`
- `EV-ECI-01-151`
- `EV-ECI-01-244`
- `EV-MISC-01-119`
- `EV-MISC-01-120`
- `EV-MISC-02-014`
- `EV-MISC-02-021`
- `EV-MISC-03-012`

Related report volumes: Volume II, Volume V

Related findings recorded in repository metadata: `COM-001`, `HWA-001`, `MEM-001`, `VVPAT-001`

Related trust assumptions recorded in repository metadata: None identified in repository metadata.

### Editorial Notes

Compact reviewer integration form used for this descriptive or procedural claim. No technical reassessment, claim split, or evidence reinterpretation was performed in this integration pass.

---

# CLM-029 Review Package

## Claim Information

Claim ID: CLM-029

Claim Title: Official material describes multipost EVM configuration, posts, wards, or related multipost procedures.

Official Claim: Official material describes multipost EVM configuration, posts, wards, or related multipost procedures.

Current CTM Status: Not Yet Evaluated

Volumes Referenced: Volume II, Volume V

## Traceability

Evidence IDs:

- `EV-MISC-03-002`
- `EV-MISC-03-008`
- `EV-MISC-03-009`
- `EV-MISC-03-021`
- `EV-MISC-03-023`
- `EV-MISC-03-033`
- `EV-MISC-03-039`
- `EV-MISC-03-046`
- `EV-MISC-03-047`
- `EV-MISC-03-049`
- `EV-MISC-03-050`
- `EV-MISC-03-056`
- `EV-MISC-03-067`
- `EV-MISC-03-080`
- `EV-MISC-03-085`
- `EV-MISC-03-095`
- `EV-MISC-03-098`
- `EV-MISC-03-099`
- `EV-MISC-03-100`
- `EV-MISC-03-101`
- `EV-MISC-03-106`
- `EV-MISC-03-114`
- `EV-MISC-03-115`
- `EV-MISC-03-133`
- `EV-MISC-03-146`

Source IDs:

- `MISC-03`

Related Findings:

- `HWA-001`
- `MEM-001`

Related Trust Assumptions:

- None explicitly identified in repository metadata.

## Official Evidence

### EV-MISC-03-002

- Evidence ID: `EV-MISC-03-002`
- Source ID: `MISC-03`
- Page Number: 3
- Exact extracted text:

```text
EE ee
FOR OFFICIAL USE ONLY
UD
aeate Tae
ELECTRONIC VOTING MACHINE (EVM)
MULTI POST
USER MANUAL
PREPARED AND PUBLISHED BY
BHARAT ELECTRONICS LTD.
Jalahalli P.O., Bengaluru - 560 015.
Under the Authority of |
STATE ELECTION COMMISSION, HARYANA
_ ii e
```

- Repository notes: Section Title: Page 3; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-008

- Evidence ID: `EV-MISC-03-008`
- Source ID: `MISC-03`
- Page Number: 8
- Exact extracted text:

```text
Ee
nn
Ses
ELECTRONIC VOTING MACHINE (EVM) - MULTI POST
USER MANUAL
CHAPTER - 1
INTRODUCTION
|
PRELIMINARY
1. Electronic Voting Machine (EVM) - Multi Post is a reliable system for conducting Panchayat
elections in which the voter is allowed to vote for maximum of eight posts with a single
choice and each post catering to maximum of 16 candidates.
EVM - Multi Post - Basic Concept
2. EVM - Multi Post is designed for State Election Commissions, EVM - Multi Post aids in
```

- Repository notes: Section Title: ballot paper. EVMs can be reused in subsequent elections by simply pressing a button to |; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-009

- Evidence ID: `EV-MISC-03-009`
- Source ID: `MISC-03`
- Page Number: 8
- Exact extracted text:

```text
automating the Municipality & Panchayat Election process, which was held manually
using paper ballots.
3. EVM- Multi Post is 32-bit microcontroller-based designed to modernize the Election
process. It is simple to operate and can be installed in a short period. There is no scope
for invalid votes and total secrecy of voting data is maintained. EVM - Multi Post facilitates
quick and accurate counting. Itis possible to declare the results on the same day, at the
end of the poll. The voting data stored in EVMs can be retained for years and can be
extracted if necessary.
Need for EVM - Multi Post
4, EVM- Multi Post simplifies the Election process for the benefit of both Election Officials
and voters. The huge expenditure involved in printing millions of ballot papers, storing
and transporting them to booths etc., is obviated by the use of EVMs. In EVM - Multi Post,
only one ballot paper is fixed below the transparent acrylic sheet of the Ballot Unit and
lists the names of the posts, candidates in each post and their symbols as in the traditional |
```

- Repository notes: Section Title: ballot paper. EVMs can be reused in subsequent elections by simply pressing a button to |; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Memory / Storage; Manufacturing / Firmware; Related Findings: HWA-001, MEM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-021

- Evidence ID: `EV-MISC-03-021`
- Source ID: `MISC-03`
- Page Number: 13
- Exact extracted text:

```text
19. The voter records his / her vote by pressing the Candidate’s button against the name and |
symbol of the candidate of his / her choice for all the eight posts. When the button is
pressed, the Lamp (Candidate’s Lamp) on the left side of that button glows RED and the
voter’s choice is recorded. A beep sound is also heard.
```

- Repository notes: Section Title: 19. The voter records his / her vote by pressing the Candidate’s button against the name and |; Topic: Hardware Description; Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-023

- Evidence ID: `EV-MISC-03-023`
- Source ID: `MISC-03`
- Page Number: 13
- Exact extracted text:

```text
21. The top cover of the Ballot Unit can be opened by pressing simultaneously, towards the
right, the latches at the top and bottom of the right edge of the unit. The inside of the unit
is as shown in Fig. 5. Sixteen Candidates’ buttons are visible, each having an associated
masking tab. The buttons, which are required to be used, should not be masked. The
buttons not required to be used should be masked with their associated masking tabs.
The Ballot Unit can be held in the inclined condition by using the stand provided at the
bottom. A 9-pin socket is provided at the bottom side of the Ballot Unit (Fig. 5(A)) for
cascading the Ballot Units (in case of more than 16 contesting candidates).
```

- Repository notes: Section Title: 19. The voter records his / her vote by pressing the Candidate’s button against the name and |; Topic: Hardware Description; Testing / Preparation; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-033

- Evidence ID: `EV-MISC-03-033`
- Source ID: `MISC-03`
- Page Number: 18
- Exact extracted text:

```text
Ev
att~
‘ON’ Lamp
31. The ‘ON’ lamp is located at the top left corner of the display section. When the power
switch is pushed upwards to the ‘ON’ position, the lamp glows GREEN to indicate that
the EVM is ready for use (Fig. 13). If no button is operated for 2 minutes, the CU goes to
power save mode indicated by flickering of Green ‘ON’ lamp. The system comes out of
this mode with the activation of any button on the CU. The unit does not go into power
save mode in case of Real Time Clock (RTC) failure.
‘BUSY’ Lamp
52. The ‘Busy’ Lamp is located at the top right corner of the Display section. It glows RED,
when the ‘Ballot’ button is pressed by the polling official to enable the voter to record
his / her vote. It goes OFF when the voter has recorded his / her vote (Fig. 15).
‘ON’ LAMP ==) = eo ‘BUSY’ LAMP
```

- Repository notes: Section Title: Page 18; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-039

- Evidence ID: `EV-MISC-03-039`
- Source ID: `MISC-03`
- Page Number: 21
- Exact extracted text:

```text
i
= fies
Ward Number and Poll Station :
WARD NUM ¢
Total number of Posts :
FOTRE POSTS
Candidates for all the Posts :
POST! CRNIS
POST2 CANIS
Battery status of the system, depends on the battery current consumption, the following
message is displayed.
| BATRY HIGH
| if the Battery status is medium, the following message is displayed.
BATRY MEDIUM
```

- Repository notes: Section Title: Page 21; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-046

- Evidence ID: `EV-MISC-03-046`
- Source ID: `MISC-03`
- Page Number: 24
- Exact extracted text:

```text
if | ;
it
GET POLL
GET NUMBER
TOTAL POSTS
GET POST}
POST! FIRST
GET POST!
POST: FIRST
| SET POSTE |
POSTG FIRST |
|
|
```

- Repository notes: Section Title: Page 24; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-047

- Evidence ID: `EV-MISC-03-047`
- Source ID: `MISC-03`
- Page Number: 25
- Exact extracted text:

```text
‘ie.
SET POSTE
POST2 LAST
GET POSTS |
POSTS FIRST
GET POSTS
| POSTS LAST
| After selection, the CU displays the following messages :
WARD NUM |
TOTAL POSTS
POST! CANDS
|
|
```

- Repository notes: Section Title: Page 25; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-049

- Evidence ID: `EV-MISC-03-049`
- Source ID: `MISC-03`
- Page Number: 26
- Exact extracted text:

```text
&
Number of Voters :
TOTAL VOTERS
a}
Number of Votes :
TOTAL ¥OTES
j Details of Post 1:
POST! CANIS
Total polled votes for Post I :
POST! *OTES
|
```

- Repository notes: Section Title: Page 26; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-050

- Evidence ID: `EV-MISC-03-050`
- Source ID: `MISC-03`
- Page Number: 27
- Exact extracted text:

```text
Number of candidates contesting :
CAND -!
CAND -d
Total polled votes for Post 5 :
Number of candidates contesting :
CANT -!
CAND? -S
NOTA VoTes
```

- Repository notes: Section Title: Number of candidates contesting :; Topic: Testing / Preparation; Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-056

- Evidence ID: `EV-MISC-03-056`
- Source ID: `MISC-03`
- Page Number: 31
- Exact extracted text:

```text
-24-
TOTAL VOTERS
TOTAL VOTES
POST? CANDS
POST! VOTES
CANT - !
CAND - iS
POSTS CANDS
POSTS VOTES
CAND - :
```

- Repository notes: Section Title: Page 31; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-067

- Evidence ID: `EV-MISC-03-067`
- Source ID: `MISC-03`
- Page Number: 36
- Exact extracted text:

```text
from the Control Unit informing all present in the polling station that the vole has been
recorded. The candidate lamp is ON and a ‘beep’ sound is heard for 5 seconds. After the
completion of the voting process, ‘Busy’ lamp on the CU goes OFF.
Thumbwheel Switch (Figs. 5 and 5)
2. The thumbwheel! switch has markings from O to S. The right thumbwheel can have
positions ‘1’, ‘2’, ‘3’, ....... "9" and the left thumbwheel should be kept in position ‘0’, as
explained in Para 8 of Chapter-3. The position of the thumbwheel switch can
be seen through the window at the right top side of the Ballot Unit.
CONTROL UNIT
Power Switch (Fig. 12)
3. To switch ON the EVM, the ‘Power’ switch is to be pushed upwards to the position
marked ‘ON’.
Cand. Set Button (Fig. 8)
4, The ‘Cand. Set’ button is used for setting the EVM for the number of posts / first
```

- Repository notes: Section Title: from the Control Unit informing all present in the polling station that the vole has been; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-080

- Evidence ID: `EV-MISC-03-080`
- Source ID: `MISC-03`
- Page Number: 40
- Exact extracted text:

```text
oo SO eee ODS
-33-
OPENING OF BALLOT PAPER SCREEN
4. Open the Ballot paper screen, which is a transparent acrylic sheet, hinged to the top
cover on the extreme left side. The latches of the screen are inside of the top
cover (Fig. 15). By pressing the latches simultaneously, first slightly towards right and
then downwards, the ballot paper screen will become free for opening on the upper
side of the top cover (Fig. 16). While opening the screen, care should be taken to ensure .
that itis not damaged.
se
RELEASE LATCH OF = eo SS Ts Pa oe
BALLOT PAPER — FS _ =
(=| | = eee
PLASTIC PINS WITH pee | ee ee :
```

- Repository notes: Section Title: 5. ‘Place the ballot paper in the space provided for the purpose on the upper side of the top; Topic: Hardware Description; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-085

- Evidence ID: `EV-MISC-03-085`
- Source ID: `MISC-03`
- Page Number: 42
- Exact extracted text:

```text
Pee ee
FiG. 18 - Ballot Unit set for 3 posts (4, 4 and 5 candidates)
SETTING OF THUMBWHEEL SWITCH
8. The ‘Thumbwheel Switch’ window is on the top right side of the BU and it consists of two ]
thumbwheels. The right thumbwheel inside the Ballot Unit can be operated to show
| through the windows, the numbers 1, 2, 5 upto 9. The left thumbwheel should be
| operated to show the number 0 only. If only one Balfot Unit is to be used, set this switch
: to the position marked ‘OL’. If two Ballot Units are to be used, set the thumbwheel switch
position to ‘01’ in the first Ballot Unit in which the names of candidates at SI. Nos. | to
15 appear and in the second Ballot Unit set this switch to the position marked ‘02’. If
| three Ballot Units are to be used, the thumbwheel switch will be set to the position :
marked ‘OI’ in the first Ballot Unit in which the names of candidates at SI. Nos. | to 15
io. appear, to the position marked ‘02’ in the second Ballot Unit in which the names of
| contesting candidates at SI. Nos. 16 to 30 appear and to the position marked ‘03’ in the
```

- Repository notes: Section Title: third Ballot Unit. Likewise, if the Sth Ballot Unit is also to be used if the number of; Topic: Hardware Description; Testing / Preparation; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-095

- Evidence ID: `EV-MISC-03-095`
- Source ID: `MISC-03`
- Page Number: 46
- Exact extracted text:

```text
OO COS ee Dp |
-39-
Total number of Posts :
TOTAL POSTS
Candidates for all posts:
i
POST: CANDS |
iS
POSTS CANIS
Battery (power pack) status of the system, depends on the battery current consumption,
the following message is displayed.
BATRY HIGH
8S PERCENT
On unit discovery, the CU flashes the following message.
```

- Repository notes: Section Title: Page 46; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-098

- Evidence ID: `EV-MISC-03-098`
- Source ID: `MISC-03`
- Page Number: 47
- Exact extracted text:

```text
‘
| SET POLL
STATION 83!
Poet STA TION Use Ist, 2nd and 3rd Candidate's’
button on first BU to set poll station
} number
| GET NUMBER
Use Candidate’s button on first BU
| OF POSTS —
| TOTAL POSTS
os
|
SET POST!
First Candidate’s button on first BU
```

- Repository notes: Section Title: Page 47; Topic: Hardware Description; Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-099

- Evidence ID: `EV-MISC-03-099`
- Source ID: `MISC-03`
- Page Number: 48
- Exact extracted text:

```text
-4l -
POST! FIRST
CANT }
ae SE
| SET POST: 4th Candidate's button on first BU for
LAST CAND four candidates
‘ are
| POST! LAST
CAND Y
- r Minimum one button between first
SET POSTS and second post (Maximum number |
j as allowed for configuration of all
(ST CAND-—— posts) has to be left blank |
POST2 FIRST |
```

- Repository notes: Section Title: Page 48; Topic: Hardware Description; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-100

- Evidence ID: `EV-MISC-03-100`
- Source ID: `MISC-03`
- Page Number: 48
- Exact extracted text:

```text
| CANT 6
| SET POST2
| LAST CAND---
POST LAS!
CAND G
rT mcr Minimum one button between first
SET POSTS and second post (Maximum number
as allowed for configuration of all
ist CAMD-—< posts)
POSTS FinS?T
CAND fi
SET POSTS
| LAST CAND---
:
```

- Repository notes: Section Title: Page 48; Topic: Hardware Description; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-101

- Evidence ID: `EV-MISC-03-101`
- Source ID: `MISC-03`
- Page Number: 49
- Exact extracted text:

```text
-42-
POSTS LAST
CAND iS
After selection, the CU displays the following message :
WARD NUM :
POLL STN :
TOTAL POSTS
S
POST: CANDS
ty
| —
| POSTS CANIS
|
| &
```

- Repository notes: Section Title: wait til! all the displays (including the display ‘POLL C1 25£ i7') appears; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-106

- Evidence ID: `EV-MISC-03-106`
- Source ID: `MISC-03`
- Page Number: 50
- Exact extracted text:

```text
1rA
rie a
This way the machine is set for eight contesting posts.
——
```

- Repository notes: Section Title: Page 50; Topic: Hardware Description; Testing / Preparation; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-114

- Evidence ID: `EV-MISC-03-114`
- Source ID: `MISC-03`
- Page Number: 54
- Exact extracted text:

```text
Te
-47-
Total polled votes for Post! :
POST! vwOTES
£4
Number of contesting candidates : |
VOTES -B
— \
f
;
_ |
CAND - 1S
VOTES -8 |
Details of Post 8 :
```

- Repository notes: Section Title: Page 54; Topic: Testing / Preparation; Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-115

- Evidence ID: `EV-MISC-03-115`
- Source ID: `MISC-03`
- Page Number: 54
- Exact extracted text:

```text
POSTS CANIS
Hi GS |
Total polled votes for post 8:
POSTE VOTES
ca
ae
Number of candidates contesting :
CAN |
VPOTES -@
CAND - 'S
VOTES -@
```

- Repository notes: Section Title: Page 54; Topic: Testing / Preparation; Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-133

- Evidence ID: `EV-MISC-03-133`
- Source ID: `MISC-03`
- Page Number: 63
- Exact extracted text:

```text
- 56-
TOTAL POSTS
| POST? CANDS
| iS
POSTS CANIS
TOTAL VOTERS
C853
|
PROCEDURE AT THE CLOSE OF POLL
16. After the hour fixed for the close of the poll and the last voter has recorded his / her vote,
the EVM has to be closed so that no further recording of votes in the machine is possible.
| For that purpose, perform the following operations :
| (a) Open the compartment at the rear of the Control Unit in the manner as explained in
Para 30 of Chapter-1.
```

- Repository notes: Section Title: Page 63; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-146

- Evidence ID: `EV-MISC-03-146`
- Source ID: `MISC-03`
- Page Number: 68
- Exact extracted text:

```text
CAND -'S
POSTE CANDS
POSTS VOTES
CAND -:!
CAND - 30
NOTA VOTES
And so on till the last candidate ; .
```

- Repository notes: Section Title: Page 68; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

## Source Inventory

### MISC-03

- Source ID: `MISC-03`
- Repository filename: `sources/official/EVM Multipost.pdf`
- Reference identifier: `MISC-03`
- Reference row: | MISC-03 | EVM Multipost | `sources/official/EVM Multipost.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

## Relevant Source Extracts

- Official evidence excerpts already present in the repository are included above under `Official Evidence`.
- No separate repository source-excerpt file was identified for this claim.
- Original source reference: `MISC-03` -> `sources/official/EVM Multipost.pdf`

## Cross References

Related claims:

- None explicitly identified in repository metadata.

Related findings:

- `HWA-001`
- `MEM-001`

Related trust assumptions:

- None explicitly identified in repository metadata.

Related appendices:

- None explicitly identified in repository metadata.

Related report sections:

- Volume II: System Architecture and Trust Model (line 329)
- Volume V: Digital Vote Recording Architecture (line 1378)

## Repository Validation

Missing evidence:

- None.

Missing source IDs:

- None.

Missing report sections:

- None.

Placeholder references:

- `MISC-03`

OCR verification flags:

- `EV-MISC-03-002`
- `EV-MISC-03-008`
- `EV-MISC-03-009`
- `EV-MISC-03-021`
- `EV-MISC-03-023`
- `EV-MISC-03-033`
- `EV-MISC-03-039`
- `EV-MISC-03-046`
- `EV-MISC-03-047`
- `EV-MISC-03-049`
- `EV-MISC-03-050`
- `EV-MISC-03-056`
- `EV-MISC-03-067`
- `EV-MISC-03-080`
- `EV-MISC-03-085`
- `EV-MISC-03-095`
- `EV-MISC-03-098`
- `EV-MISC-03-099`
- `EV-MISC-03-100`
- `EV-MISC-03-101`
- `EV-MISC-03-106`
- `EV-MISC-03-114`
- `EV-MISC-03-115`
- `EV-MISC-03-133`
- `EV-MISC-03-146`

TODO markers:

- `EV-MISC-03-021`
- `EV-MISC-03-046`
- `EV-MISC-03-047`
- `EV-MISC-03-049`
- `EV-MISC-03-050`
- `EV-MISC-03-056`
- `EV-MISC-03-080`
- `EV-MISC-03-098`
- `EV-MISC-03-099`
- `EV-MISC-03-100`
- `EV-MISC-03-101`
- `EV-MISC-03-114`
- `EV-MISC-03-115`
- `EV-MISC-03-146`
- `MISC-03`

## Reviewer Workspace

### Official Evidence Summary

The linked official evidence entries document the claim recorded for `CLM-029`.

- Official claim: Official material describes multipost EVM configuration, posts, wards, or related multipost procedures.
- Evidence IDs: `EV-MISC-03-002`, `EV-MISC-03-008`, `EV-MISC-03-009`, `EV-MISC-03-021`, `EV-MISC-03-023`, `EV-MISC-03-033`, `EV-MISC-03-039`, `EV-MISC-03-046`, `EV-MISC-03-047`, `EV-MISC-03-049`, `EV-MISC-03-050`, `EV-MISC-03-056`, `EV-MISC-03-067`, `EV-MISC-03-080`, `EV-MISC-03-085`, `EV-MISC-03-095`, `EV-MISC-03-098`, `EV-MISC-03-099`, `EV-MISC-03-100`, `EV-MISC-03-101`, `EV-MISC-03-106`, `EV-MISC-03-114`, `EV-MISC-03-115`, `EV-MISC-03-133`, `EV-MISC-03-146`
- Source IDs: `MISC-03`
- Volumes referenced: Volume II, Volume V

### Independent Technical Evidence

No independent technical evidence is integrated in this compact reviewer section for this claim. The evaluation is limited to the cited repository evidence and the completed reviewer finding supplied for integration.

### Technical Analysis

No additional technical analysis is added in this integration pass. The claim is treated within the descriptive or procedural scope stated in the claim traceability matrix.

### Assurance Assessment

Supported within the stated claim scope. The assurance distinction remains limited: the repository records official documentation and procedural descriptions, but this integration does not independently verify implementation effectiveness, deployment completeness, operational compliance, or resistance to all tampering scenarios.

### Evidence Gaps

No claim-specific evidence gaps were supplied for this compact evaluation beyond the repository validation flags already present in this package, including placeholder references, OCR verification flags, and TODO markers where listed.

### Auditor Questions

No claim-specific auditor questions were supplied for this compact evaluation.

### Preliminary Finding

**Status: Supported**

**Rationale:** The repository evidence package contains official-document evidence for the claim as worded in the claim traceability matrix. This finding supports the presence and traceability of the official claim within the cited source material. It does not convert documented procedure into demonstrated implementation, official assertion into independent verification, architecture into deployment assurance, OTP firmware into firmware authenticity, or procedural controls into proof that tampering is impossible.

### References

Repository references used by this review package:

- `MISC-03`

Supporting evidence entries:

- `EV-MISC-03-002`
- `EV-MISC-03-008`
- `EV-MISC-03-009`
- `EV-MISC-03-021`
- `EV-MISC-03-023`
- `EV-MISC-03-033`
- `EV-MISC-03-039`
- `EV-MISC-03-046`
- `EV-MISC-03-047`
- `EV-MISC-03-049`
- `EV-MISC-03-050`
- `EV-MISC-03-056`
- `EV-MISC-03-067`
- `EV-MISC-03-080`
- `EV-MISC-03-085`
- `EV-MISC-03-095`
- `EV-MISC-03-098`
- `EV-MISC-03-099`
- `EV-MISC-03-100`
- `EV-MISC-03-101`
- `EV-MISC-03-106`
- `EV-MISC-03-114`
- `EV-MISC-03-115`
- `EV-MISC-03-133`
- `EV-MISC-03-146`

Related report volumes: Volume II, Volume V

Related findings recorded in repository metadata: `HWA-001`, `MEM-001`

Related trust assumptions recorded in repository metadata: None identified in repository metadata.

### Editorial Notes

Compact reviewer integration form used for this descriptive or procedural claim. No technical reassessment, claim split, or evidence reinterpretation was performed in this integration pass.

---

# CLM-030 Review Package

## Claim Information

Claim ID: CLM-030

Claim Title: Official manuals describe self-check, diagnostic, battery, date/time, serial-number, display-message, or hash-verification behavior.

Official Claim: Official manuals describe self-check, diagnostic, battery, date/time, serial-number, display-message, or hash-verification behavior.

Current CTM Status: Not Yet Evaluated

Volumes Referenced: Volume III, Volume V

## Traceability

Evidence IDs:

- `EV-ECI-01-013`
- `EV-ECI-01-025`
- `EV-ECI-01-066`
- `EV-ECI-01-067`
- `EV-ECI-01-140`
- `EV-ECI-01-141`
- `EV-ECI-01-170`
- `EV-ECI-01-172`
- `EV-ECI-01-184`
- `EV-ECI-01-187`
- `EV-ECI-01-199`
- `EV-ECI-01-200`
- `EV-ECI-01-266`
- `EV-ECI-01-267`
- `EV-ECI-01-275`
- `EV-ECI-01-288`
- `EV-ECI-01-289`
- `EV-ECI-01-290`
- `EV-ECI-01-302`
- `EV-ECI-01-364`
- `EV-ECI-01-365`
- `EV-ECI-01-394`
- `EV-ECI-01-398`
- `EV-MISC-01-115`
- `EV-MISC-02-013`
- `EV-MISC-02-048`
- `EV-MISC-02-049`
- `EV-MISC-02-065`
- `EV-MISC-02-069`
- `EV-MISC-02-085`
- `EV-MISC-02-102`
- `EV-MISC-02-109`
- `EV-MISC-02-110`
- `EV-MISC-02-115`
- `EV-MISC-02-119`
- `EV-MISC-02-125`
- `EV-MISC-02-140`
- `EV-MISC-02-150`
- `EV-MISC-02-164`
- `EV-MISC-02-165`
- `EV-MISC-03-011`
- `EV-MISC-03-034`
- `EV-MISC-03-035`
- `EV-MISC-03-036`
- `EV-MISC-03-038`
- `EV-MISC-03-048`
- `EV-MISC-03-052`
- `EV-MISC-03-053`
- `EV-MISC-03-054`
- `EV-MISC-03-055`
- `EV-MISC-03-059`
- `EV-MISC-03-069`
- `EV-MISC-03-070`
- `EV-MISC-03-076`
- `EV-MISC-03-094`
- `EV-MISC-03-113`
- `EV-MISC-03-119`
- `EV-MISC-03-120`
- `EV-MISC-03-122`
- `EV-MISC-03-123`
- `EV-MISC-03-126`
- `EV-MISC-03-131`
- `EV-MISC-03-132`
- `EV-MISC-03-134`
- `EV-MISC-03-135`
- `EV-MISC-03-137`
- `EV-MISC-03-143`
- `EV-MISC-03-144`
- `EV-MISC-03-145`
- `EV-MISC-03-158`
- `EV-MISC-03-166`

Source IDs:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

Related Findings:

- `COM-001`
- `HWA-001`
- `MEM-001`
- `VVPAT-001`

Related Trust Assumptions:

- None explicitly identified in repository metadata.

## Official Evidence

### EV-ECI-01-013

- Evidence ID: `EV-ECI-01-013`
- Source ID: `ECI-01`
- Page Number: 9
- Exact extracted text:

```text
1.1.3 Custody of Warehouse Keys: DEO to remain over all in-charge of the safe custody
of EVMs & VVPATs
• All the keys of Lock -1 with DEO & all the keys of Lock-2 with Dy. DEO
• Warehouse outside the District HQ- all the keys of Lock -1 with SDM & all the keys of Lock-
2 with Tehsildar.
• Deposit keys in Treasury and maintain proper log book for depositing and taking out the
keys.
• Handing over and taking over of the keys to be a part of CTC.
1.1.4 Protocol for opening of warehouse:
• Inform National and State recognized political parties in writing, at least 24 hours in advance,
about the date and time of opening and closure of EVM/VVPAT warehouse.
• Do not open Warehouse having EVMs/VVPATs in Election Petition or court cases for any
purpose.
• DEO to nominate an Officer not below the rank of Tehsildar for the purpose of opening/
```

- Repository notes: Section Title: 1.1.3 Custody of Warehouse Keys: DEO to remain over all in-charge of the safe custody; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Memory / Storage; Manufacturing / Firmware; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-025

- Evidence ID: `EV-ECI-01-025`
- Source ID: `ECI-01`
- Page Number: 13
- Exact extracted text:

```text
• Seal CU with Pink Paper Seal (supplied by Indian Security Press, Nashik) on the portion
between the Candidate Set Section and the Result Section of the CU
• Take signatures of the Engineer and the representatives of the political parties present
along with the party name in abbreviations below their signatures. Allow them to note
down the serial number of the pink paper seal.
• Maintain a register in Annexure-9 for mentioning the unique number of CU and serial
number of pink paper seal and take their signature and provide photocopy.
• Provide photocopy to the political parties and also to all the contesting candidates as
soon as last date of withdrawal of candidature is over and take their acknowledgement.
• Ensure the availability of photocopy of the register at the time of commissioning of
EVMs/VVPATs.
Defective units
• Do not perform any electronic repair during FLC of EVMs/VVPATs. However,
mechanical repairs i.e. replacement of broken/damaged switches, buttons, latches, hood,
```

- Repository notes: Section Title: • Allow representatives Pick machines randomly for the purpose of mock poll and also; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Manufacturing / Firmware; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-066

- Evidence ID: `EV-ECI-01-066`
- Source ID: `ECI-01`
- Page Number: 26
- Exact extracted text:

```text
c. Earmark specified parts of the floor space in the form of squares in advance for stacking
the voting machines received from particular polling stations with their serial numbers in one
square in the strong room. If not feasible, to accommodate all EVMs/VVPATs in one strong
Room follow the protocol mentioned below:
```

- Repository notes: Section Title: CHAPTER - 6; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Manufacturing / Firmware; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-067

- Evidence ID: `EV-ECI-01-067`
- Source ID: `ECI-01`
- Page Number: 27
- Exact extracted text:

```text
• Keep polled EVMs and VVPATs (including defective polled) in multiple strong rooms,
adjacent to each other, and outside each strong room paste a notice indicating the particulars
of the elections, AC/AS name and No. and serial number of polling stations whose EVMs/
VVPATs are kept inside.
```

- Repository notes: Section Title: • Keep polled EVMs and VVPATs (including defective polled) in multiple strong rooms,; Topic: VVPAT; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-140

- Evidence ID: `EV-ECI-01-140`
- Source ID: `ECI-01`
- Page Number: 38
- Exact extracted text:

```text
After installation of paper roll in the paper roll compartment of VVPAT, seal the latches of Paper
Roll Compartment by passing a thread through holes provided on the latches using Address Tag
showing the particulars of the election with the seal of the RO.
(Ensure Switching OFF of Control Unit before sealing of paper roll compartment)
NOTE : All Seals used at the time of commissioning of EVMs & VVPATs shall be signed by the Returning
officers and candidates / their agents.
8.4.3. Candidate Setting in Control Units:
a) Install new Power Pack in CU.
b) Connect cable of VVPAT with CU and cable of BU with VVPAT.
c) Unlock Paper Roll knob of VVPAT (Rotate to “Working Position)
d) Switch ON the CU.
e) Press Candidate Set button of CU. Display Panel of CU shows Set Candidate_ _.
f) Press last candidate button (NOTA button) of BU to set candidate in CU.
g) Mock Poll with one vote to each candidate to check that the VVPAT is printing the paper
```

- Repository notes: Section Title: c) Load allotted Serial numbers, names of candidates and symbols in VVPAT with the help of; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-141

- Evidence ID: `EV-ECI-01-141`
- Source ID: `ECI-01`
- Page Number: 38
- Exact extracted text:

```text
slips accurately.
h) Switch off the CU.
i) Seal the latches of paper roll compartment of VVPAT and Battery & Candidate Set
compartments of CU using thread seals and address tags.
j) Allow the candidates/their agents to affix their signatures with party abbreviations on Address
Tags.
```

- Repository notes: Section Title: c) Load allotted Serial numbers, names of candidates and symbols in VVPAT with the help of; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-170

- Evidence ID: `EV-ECI-01-170`
- Source ID: `ECI-01`
- Page Number: 48
- Exact extracted text:

```text
11.5. Mock poll in case of replacement of EVM/VVPAT
• In case the CU or BU or VVPAT does not work properly during mock poll, replace the
respective unit only.
• In case the CU or the BU does not work properly during actual poll, replace entire set of
CU, BU and VVPAT. In such case cast only one vote to each contesting candidate including
NOTA should be polled in the Mock Poll and follow other instructions of mock poll.
• In case the VVPAT does not work properly during actual poll, replace only VVPAT. NO
MOCK POLL is required in case of replacement of VVPAT only.
11.6. Recording of Poll Start and Poll End Date and Time
The Presiding Officer, at the end of Mock Poll at the Polling Station, shall check and note the
date and time shown in the display of the CU and also the actual date and time as well as any
discrepancy between the two, if any, in the mock Poll certificate (Annexure-21) and also in the
Presiding Officer Diary.
11.7. CRITICAL MISTAKES
```

- Repository notes: Section Title: 17. Switch OFF the CU and Seal the CU with Green Paper Seal, Special Tag, Address Tag and Outer; Topic: VVPAT; Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-172

- Evidence ID: `EV-ECI-01-172`
- Source ID: `ECI-01`
- Page Number: 49
- Exact extracted text:

```text
Note:
• Advice the Presiding Officer to show the Machine Numbers to the agents present
before the commencement of the mock Poll.
• The Presiding Officer will note the number and Serial Number of CU, BU and VVPAT
used at the Polling Station in his/her Diary.
```

- Repository notes: Section Title: 11.8. VARIOUS TYPES OF SEALS USED FOR SEALING EVMs & VVPATs; Topic: VVPAT; Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-184

- Evidence ID: `EV-ECI-01-184`
- Source ID: `ECI-01`
- Page Number: 53
- Exact extracted text:

```text
and again seal the Battery Section of CU with Address Tag and obtain their signatures :
Presiding Officer shall submit a report in Format prescribed by the Commission (Part - III
of Presiding Officer’s report Annexure - 21
5. If VVPAT has not printed the paper slip, or the printed paper slip remains uncut, then
i. Do not try to remove/cut hanging slip from the paper roll, no effort should be made to
make it fall into the drop box. It should be allowed to remain hanging as it means that the
vote has not been recorded in Control Unit and as it is not to be counted at the time of counting
of the printed-paper slips. The details of such an occurrence should be clearly recorded in the
Presiding Officer’s dairy in the following format: -.0
a. The date and time of the occurrence.
b. The name of the voter and his serial number in the part in the electoral roll, who was allowed
to cast his vote after replacement of VVPAT.
c. Whether the voter cast his vote after replacement of VVPAT or went away without casting
his vote.
```

- Repository notes: Section Title: and again seal the Battery Section of CU with Address Tag and obtain their signatures :; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-187

- Evidence ID: `EV-ECI-01-187`
- Source ID: `ECI-01`
- Page Number: 54
- Exact extracted text:

```text
• If, however, the allegation is found to be false and the paper slip so generated under sub-
rule (1) matches with the test vote recorded by the elector under sub-rule (2), then-
a) Make a remark to that effect against the second entry relating to that elector in Form 17A
mentioning the serial number and name of the candidate for whom such test vote has been
recorded;
b) Obtain the signature or thumb impression of that elector against such remarks; and make
necessary entries regarding such test vote in item 5 in Part I of Form 17C.”.
11.11. CLOSURE OF POLL
1. Close the poll at the time fixed for the purpose, even if it had commenced somewhat later
than the hour appointed for the commencement of poll owing to some unavoidable reason.
2. Presiding Officer will ensure that after the last voter has voted, the ‘CLOSE’ button is pressed
on the Control Unit. Note the total number of votes recorded in the EVM in Item 6 of
Part I of Form 17C.
4. Note of the Poll end date and time displayed on the CU in the Presiding Officer’s diary.
```

- Repository notes: Section Title: 6. Deposit all the sealed EVMs and VVPATs and election records to the Returning Officer, at; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-199

- Evidence ID: `EV-ECI-01-199`
- Source ID: `ECI-01`
- Page Number: 58
- Exact extracted text:

```text
CHAPTER – 14
COUNTING OF VOTES
14.1 General Instructions
14.1.1 At the time of counting, only bring CUs in Counting Hall.
14.1.2 Verify the unique ID of the CU, the Pink Paper Seal and the green paper seal and show to
the counting agents before starting the counting.
14.1.3 Verify the poll start date & time and poll end date & time displayed on the CU and show to
the counting agents.
14.1.4 Before taking signature of candidates/their agents/counting agents in Part II of Form
17C, in space between counting supervisor signature and signature of candidates/their
agents/counting agents, write in pen – “We, hereby certify that CU No(s)……………..
is/are the same which were used in the Polling Station No. ………………
14.2 Procedure in case of discrepancy in the date & time of start and end of poll
14.2.1 Compare the difference with the date & time noted in the mock poll certificate.
```

- Repository notes: Section Title: 14.3.3 In both the cases where the margin of votes is more or less than the total votes polled; Topic: Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-200

- Evidence ID: `EV-ECI-01-200`
- Source ID: `ECI-01`
- Page Number: 58
- Exact extracted text:

```text
14.2.2 If the difference does not match with the date & time difference of start and end of
poll at the time of counting, keep the EVMs/VVPATs aside and refer the matter to the
Commission.
14.2.3 If matches with the difference of date & time of start and end of poll noticed at the time
of counting, explain the discrepancy to the candidates and their representatives.
14.2.4 Count the votes polled in the EVM in the usual manner.
14.3 Procedure in case the close button is not pressed at the end of the poll – Take the
following action during counting of votes, in the presence of candidates/their authorized
agents, under videography: -
14.3.1 Keep the CU back inside its carrying case and then under Returning Officer’s custody in
the counting hall. Count the votes in other machines as usual.
14.3.2 When counting of votes in other machines is completed, the Returning Officer and the
Observer must see the margin of votes between the first candidate and the runner up
against the votes polled in such machine(s).
```

- Repository notes: Section Title: 14.3.3 In both the cases where the margin of votes is more or less than the total votes polled; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-266

- Evidence ID: `EV-ECI-01-266`
- Source ID: `ECI-01`
- Page Number: 84
- Exact extracted text:

```text
(c) where the printer for paper trail is used under the proviso to rule 49A, set the printer
as per the number of contesting candidates set in the Control Unit by –
i) loading in the printer the serial numbers and names of candidates and symbols allotted to them as given on the
balloting units under clause (a);
ii) loading paper in the printer; and
iii) sealing the printer in such manner as may be directed by the Election Commission”.
49C. Arrangements at the polling stations—
(1) Outside each polling station there shall be displayed prominently—
(a) a notice specifying the polling area, the electors of which are entitled to vote at the polling
station and, when the polling area has more than one polling station, the particulars of the
electors so entitled; and
(b) a copy of the list of contesting candidates.
(2) At each polling station there shall be set up one or more voting compartments in which the
electors can record their votes free from observation.
```

- Repository notes: Section Title: (3) The returning officer shall provide at each polling station one voting machine and copies of; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-267

- Evidence ID: `EV-ECI-01-267`
- Source ID: `ECI-01`
- Page Number: 84
- Exact extracted text:

```text
(3) The returning officer shall provide at each polling station one voting machine and copies of
relevant part of the electoral roll and such other election material as may be necessary for
taking the poll.
(4) Without prejudice to the provisions of sub-rule (3), the returning officer may, with the
previous approval of the Election Commission, provide one common voting machine for
two or more polling stations located in the same premises.
49E. Preparation of voting machine for poll—
(1) The control unit and balloting unit of every voting machine used at polling station and the
printer for paper trail where used, shall bear a label marked with—
(a) the serial number, if any, and the name of the constituency;
(b) the serial number and name of the polling station or stations as the case may be;
(c) the serial number of the unit; and
(d) the date of poll.
(2) Immediately before the commencement of the poll, the presiding officer shall demonstrate
```

- Repository notes: Section Title: (3) The returning officer shall provide at each polling station one voting machine and copies of; Topic: VVPAT; Hardware Description; Testing / Preparation; Vote Recording / Counting; Manufacturing / Firmware; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-275

- Evidence ID: `EV-ECI-01-275`
- Source ID: `ECI-01`
- Page Number: 87
- Exact extracted text:

```text
sub-rule (1) matches with the test vote recorded by the elector under sub-rule (2),
then, the presiding officer shall-
(i) make a remark to that effect against the second entry relating to that elector in Form
17A mentioning the serial number and name of the candidate for whom such test
votes has been recorded;
(ii) obtain the signature or thumb impression of that elector against such remarks; and
(iii) make necessary entries regarding such test vote in item 5 in Part I of Form 17C.
49N. Recording of votes of blind or infirm electors.—
(1) If the presiding officer is satisfied that owing to blindness or other physical infirmities an
elector is unable to recognise the symbol on the balloting unit of the voting machine or unable
to record his vote by pressing the appropriate button thereon without assistance the presiding
officer shall permit the elector to take with him a companion of not less than eighteen years
of age to the voting compartment for recording the vote on his behalf and in accordance
with his wishes: Provided that no person shall be permitted to act as the companion of
```

- Repository notes: Section Title: more than one elector at any polling station on the same day: Provided further that before; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-288

- Evidence ID: `EV-ECI-01-288`
- Source ID: `ECI-01`
- Page Number: 91
- Exact extracted text:

```text
agents may apply in writing to the returning officer to count the printed paper slips
in the drop box of the printer in respect of any polling station or polling stations.
(2) On such application being made, the returning officer shall, subject to such general
or special guidelines, as may be issued by the Election Commission, decide the matter
and may allow the application in whole or in part or may reject in whole, if it appears
to him to be frivolous or unreasonable.
(3) Every decision of the returning officer under sub-rule (2) shall be in writing and shall
contain the reasons there for.
(4) If the returning officer decides under sub-rule (2) to allow counting of the paper
slips either wholly or in part or parts, he shall-
(a) do the counting in the manner as may be directed by the Election Commission;
(b) if there is discrepancy between the votes displayed on the control unit and the
counting of the paper slips, amend the result sheet in Form 20 as per the paper slips
count;
```

- Repository notes: Section Title: (c) serial number of the control unit and printer wherever used;; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-289

- Evidence ID: `EV-ECI-01-289`
- Source ID: `ECI-01`
- Page Number: 91
- Exact extracted text:

```text
(c) announce the amendments so made by him; and
(d) complete and sign the result sheet.”
57C. Sealing of voting machines.—
(1) After the result of voting recorded in a control unit has been ascertained candidate-wise and
entered in Part II of Form 17C and Form 20 under rule 56C, the returning officer shall reseal
the unit with his seal and the seals of such of the candidates or their election agents present
who may desire to affix the seals thereon so however that the result of voting recorded in
the unit is not obliterated and the unit retains the memory of such result and where printer
for paper trail is used, the returning officer shall seal the paper slips in such manner,
as may be directed by the Election Commission.
(2) The control unit and the paper slips so sealed shall be kept in specially prepared boxes on
which the returning officer shall record the following particulars, namely:—
(a) the name of the constituency;
(b) the particulars of polling station or stations where the control unit has been used;
```

- Repository notes: Section Title: (c) serial number of the control unit and printer wherever used;; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Memory / Storage; Related Findings: HWA-001, MEM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-290

- Evidence ID: `EV-ECI-01-290`
- Source ID: `ECI-01`
- Page Number: 91
- Exact extracted text:

```text
(c) serial number of the control unit and printer wherever used;
(d) date of poll; and
(e) date of counting.’;
(ii) the provisions of rules 60 to 66 shall, so far as may be, apply in relation to voting by voting
machines and any reference in those rules to,—
```

- Repository notes: Section Title: (c) serial number of the control unit and printer wherever used;; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-302

- Evidence ID: `EV-ECI-01-302`
- Source ID: `ECI-01`
- Page Number: 97
- Exact extracted text:

```text
in force and ensure that e-wastes are channelized to registered dismantler or recycler
8. Maintain a register for proper record of each destroyed/destructed BU and CU–
• Serial number/ID of each BU and CU destroyed, date-wise, shall be entered in a register
(maintain separate registers for BU & CU);
• On the close of the day, record a certificate after the last entry to the effect that “today
on………….(date) …………. number of BU/CU (as the case may be) has been
destructed in my presence” and obtain signatures of the officer of the manufacturer
nominated for the purpose and signatures of the representative of the CEO concerned and
e-waste agency.
```

- Repository notes: Section Title: Page 97; Topic: Vote Recording / Counting; Manufacturing / Firmware; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-364

- Evidence ID: `EV-ECI-01-364`
- Source ID: `ECI-01`
- Page Number: 136
- Exact extracted text:

```text
c. In case the printed paper slip has not been cut and is hanging from the paper roll:
Replace the Printer, but no effort should be made to make it fall into the drop box. It should
be allowed to remain hanging, as it is not to be counted at the time of counting of the ballot
slips. The details of such an occurrence should be clearly recorded in the Presiding Officers
diary in the following format:
i. The date and time of the occurrence.
ii. The name of the voter and his serial number in part in the electoral roll who was allowed to
cast his vote after replacement of VVPAT.
iii. Whether the voter cast his vote after replacement of VVPAT or went away without casting
his vote.
iv. The Total number of votes cast before the occurrence.
d. In case a voter alleges after recording his vote that the printed paper slip generated by
the printer has shown the name or symbol of a candidate other than the one he voted
for: Action should be taken as per provisions of Rule 49MA of the Conduct of Elections
```

- Repository notes: Section Title: Page 136; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-365

- Evidence ID: `EV-ECI-01-365`
- Source ID: `ECI-01`
- Page Number: 136
- Exact extracted text:

```text
(Amendment) Rules, 2013:
(i) Obtain a declaration from the complainant in the Declaration Form (Annexure-23) under
his/her signature/thumb impression; (ii) Proceed to the voting compartment along with
the complainant and polling agents present in the polling station at that moment; (iii) The
voter shall be asked to cast a test vote in favour of any candidate and make second entry
related to that elector in the Form-17A;(iv)Observe carefully whether the Printer has printed
the paper slip correctly; (v) If the complaint of the elector is found genuine, the Presiding
Officer shall report the facts immediately to the RO and stop further polling at the station;
(vi) If the complaint of the elector is found false, make a remark to that effect against the
second entry relating to that elector in Form-17A mentioning the serial number and name of
the candidate for whom such test vote has been recorded and obtain the signature or thumb
impression against such remark. Further make necessary entries regarding such test vote in
item 5 in Part-I of Form17-C.
```

- Repository notes: Section Title: Page 136; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-394

- Evidence ID: `EV-ECI-01-394`
- Source ID: `ECI-01`
- Page Number: 152
- Exact extracted text:

```text
(To be filled at the time of dispersal)
a) Name of Sector Officer/Zonal Magistrate:………………………………………….....
b) Cell No.: ……………………………………………………..…………………………...
c) Polling Station Nos assigned : ………………………………………………………….
d) Date and Time of receiving Reserve EVMs/VVPATs. ……………………………......
e) Details of reserve EVMS and VVPATs provided ……………………………………...
Sl. No. Unique ID of BU Unique ID of CU Unique Id of VVPAT
```

- Repository notes: Section Title: (To be filled on Poll day); Topic: VVPAT; Vote Recording / Counting; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-398

- Evidence ID: `EV-ECI-01-398`
- Source ID: `ECI-01`
- Page Number: 153
- Exact extracted text:

```text
(c) At the time of deposition of EVMs and VVPATs at Reception Centre
(i) Date and Time of Deposition of the Reserve EVMs/ VVPATs………………….
(ii) Detail of unused/defective unused EVMs and VVPATs deposited at reception
centre
Sl. No. Unique ID of BU Unique ID of CU Unique Id of VVPAT
```

- Repository notes: Section Title: (c) At the time of deposition of EVMs and VVPATs at Reception Centre; Topic: VVPAT; Testing / Preparation; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-115

- Evidence ID: `EV-MISC-01-115`
- Source ID: `MISC-01`
- Page Number: 77
- Exact extracted text:

```text
REPLACEMENT PROTOCOL:
All ‘ERROR’ messages for BU, CU & VVPAT will be displayed on CU
only. Please read message and act accordingly. In case BU or CU or VVPAT
is not functioning, replace the respective unit only with reserve one.
DON’T DO
1. Don’t install serial number, name and symbol of candidates in VVPAT
without verifying with ballot paper.
2. Don’t set candidates in CU without connecting VVPAT.
3. Don’t preserve VVPAT slips printed during Commissioning. Shred them
on daily basis.
4. After completing the Mock of 1000 votes on 5% randomly selected
BUs, CUs and VVPATs please ensure to put new power packs in CUs
and VVPATs and paper roll of VVPATs
5. Don’t keep VVPAT knob in Working mode (Vertical position) after
```

- Repository notes: Section Title: Page 77; Topic: VVPAT; Hardware Description; Testing / Preparation; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-02-013

- Evidence ID: `EV-MISC-02-013`
- Source ID: `MISC-02`
- Page Number: 8
- Exact extracted text:

```text
2. EVM consists mainly of two units :
«J
(a) Control Unit (CU)
(b) Ballot Unit (BU) with cable for connecting it with the Control Unit. |
A Ballot Unit caters upto 16 candidates. Four Sallot Units linked together catering
in all to 64 candidates can be used with one Control Unit.
Special Features of the Electronic Voting Machine (EVM)
- Unique Serial Number : Each Control Unit (CU) Has a unique Serial Number,
which matches with the metal strip number and Bar Code on the rear side of
the CU.
```

- Repository notes: Section Title: EVM facilitates quick and accurate counting. It is possible to declare the results on the; Topic: Hardware Description; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-048

- Evidence ID: `EV-MISC-02-048`
- Source ID: `MISC-02`
- Page Number: 20
- Exact extracted text:

```text
ny
CHANGE Hy
(n) 3 a ig Indication for change of power pack as
BAT TERY battery status reached for replacement
| (o) BAT TERY Indicates that the capacity of the battery
is High
HIGH
i ie \7
(p) BAT TERY Indicates that the capacity of the battery
SAT TERY
(q) Indicates that the capacity of the battery
itv is Low
(r) BITE 16-8: [97 Indicates the Date and Time
ME 89-43-34
```

- Repository notes: Section Title: Page 20; Topic: Hardware Description; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-049

- Evidence ID: `EV-MISC-02-049`
- Source ID: `MISC-02`
- Page Number: 20
- Exact extracted text:

```text
| (s) FY se cArA Indicates the internal serial number of
St NO- HEI the Control Unit
a T Far
(t) COMPUTING Indicates that the RESULT is getting
RE SUL T computed
(u) PET !'}S-3e-'1f1 Indicates the Poll Starting Time and
. Poll End Time
PST 89-58-2828
i -
(v) RE SL ‘ Indicates the Result and Date of the
Poll
POT '6-8:-B7
PRINTING
(w) Indicates the printing is under progress
```

- Repository notes: Section Title: Page 20; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-065

- Evidence ID: `EV-MISC-02-065`
- Source ID: `MISC-02`
- Page Number: 23
- Exact extracted text:

```text
| 8. Once the ‘Close’ button is pressed, no further voting is possible. This button is
| to be pressed at the close of the poll. When this button is pressed, machine
displays ‘Closing’, Current Date and Time, Serial nurhber of the Control Unit,
i the number of candidates and total votes polled. Finally, display terminates
| with ‘POLL CLOSED’ message.
Result Button (Fig. 10) ’
9. When the ‘Result’ button is pressed, the result of the poll for which it is used
shall be displayed in the following sequence :
i
i * Computing result
| * Poll result with date
| ° Poll Start Time (PST) and Poll End Time (PET)
| ° Serial number of the Control Unit
* No. of candidates
```

- Repository notes: Section Title: * Total number of votes polled; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-069

- Evidence ID: `EV-MISC-02-069`
- Source ID: `MISC-02`
- Page Number: 25
- Exact extracted text:

```text
| his / her election agent, intimating him / her the place or places where the machines
| will be so prepared and the date and time at which such preparation will commence.
| He / she shall also intimate the candidate / his / her election agent, the number of
representatives that every candidate will be permitted to bring with him / her at the
| aforesaid place or places, depending on the number of machines to be prepared for
| use.
| BALLOT UNIT
2. After taking out the Ballot Unit from the carrying case, the top cover of the unit may
be opened carefully by pressing simultaneously, towards the right, the latches at
the top and bottom on the right edge of the unit (Fig. 14) and swinging the cover up
(Fig. 5).
I
| 3. The Ballot Unit has to be prepared by the Returning Officer by : ;
(a) Inserting the ballot paper
```

- Repository notes: Section Title: . (b) Masking the Candidates’ buttons, which are not required to be used.; Topic: Hardware Description; Testing / Preparation; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-085

- Evidence ID: `EV-MISC-02-085`
- Source ID: `MISC-02`
- Page Number: 31
- Exact extracted text:

```text
ME 89-43-34
Indicates the serial number of the Control
Unit
CANDIDATES
Indicates the contesting candidates are ten
TA
Ca
BATTERY
Indicates the status of the battery is ‘HIGH’
HIGH
(c) After the ‘ON’ lamp glows GREEN, press the ‘Cand. Set’ button (Fig. 8) in the
Candidate Set section. Thereupon the display panel in the Display section will flash
the letters :
SET .
```

- Repository notes: Section Title: CANDIDATE --; Topic: Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-102

- Evidence ID: `EV-MISC-02-102`
- Source ID: `MISC-02`
- Page Number: 37
- Exact extracted text:

```text
|
| RE SUL T
| POLL RESULT
| (PDT - Poll date)
! POT 16-8!-B7| |
| PST 89-S8-22 (PST - Poll start time)
POT: S-Je-: a (PET - Poll end time)
Stl NO-HE@G883
(Serial number of Control Unit)
CANDIDATES
: (The number of candidates - 9)
|
TOTAL POLLED
(The number of polled votes - 54)
```

- Repository notes: Section Title: Page 37; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-109

- Evidence ID: `EV-MISC-02-109`
- Source ID: `MISC-02`
- Page Number: 39
- Exact extracted text:

```text
| fixed in the frame and does not shift from its position, a thin
cardboard padding may be provided. The seal should be so fixed
that its green surface shows through the aperture from the outer
side. After fixing the seals, the door of the inner compartment should
be closed in such a manner that the two open ends of the paper seal
project outwards from the sides of the inner compartment as shown
in Fig. 21. On the white surface of the paper seal so projecting
outwards, the Presiding Officer should affix his signature in full
immediately below the serial number of the seal. It shall also be got
signed by such of the candidates / polling agents as are present and
desire to put their signatures. Note down the serial numbers of the
paper seal used and also allow the candidates / polling agents
present to note down those numbers. ,
```

- Repository notes: Section Title: (i) This seal has been printed specially by the Election Commission of; Topic: Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Manufacturing / Firmware; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-110

- Evidence ID: `EV-MISC-02-110`
- Source ID: `MISC-02`
- Page Number: 39
- Exact extracted text:

```text
(ii) Seal the inner door. For this purpose pass a thread through the two
holes provided for the purpose on the left side of the inner door and
put a thread seal with the seal of the Presiding Officer. Note down the
serial number of the special tag.
```

- Repository notes: Section Title: (i) This seal has been printed specially by the Election Commission of; Topic: Procedural Safeguard / Chain of Custody; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-115

- Evidence ID: `EV-MISC-02-115`
- Source ID: `MISC-02`
- Page Number: 41
- Exact extracted text:

```text
|
| = Bae
‘Total’ button should be pressed. The Display Panel will then show the total
| number of votes polled by that time with other data like, Battery status, Current
Date and Time and number of contesting candidates. Please remember that the
‘Total’ button is to be pressed only when the ‘Busy’ lamp is OFF.
CAUTION : Do not open ‘Close button flap’ during poll.
BAT TERY
HiGH
| QTE @!-@2-87
| TME B1-85-SB
| CANDIDATES
|
TOTAL POLLED
```

- Repository notes: Section Title: (a) Open the compartment at the rear of the Control Unit in the manner as explained; Topic: Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-119

- Evidence ID: `EV-MISC-02-119`
- Source ID: `MISC-02`
- Page Number: 42
- Exact extracted text:

```text
| - 35 -
BE tee i met
IME. §8-—aYH-S65
1 RIT LUIArarara =
sl NU HEF 4 (if serial number of the Control Unit is
HOOOOS)
CORTE NSS
|
CANDIDATES (if the machine is set for 16 candidates) i
TraivTcy crn: oT |
POT AL PULL el (if the total number of votes polled is 200) |
VOTES ~— Sen
| Now the EVM will not accept any further votes. {
| (e) Note down in the prescribed form the total number of votes polled at the
```

- Repository notes: Section Title: | polling station as displayed in the display panel.; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-125

- Evidence ID: `EV-MISC-02-125`
- Source ID: `MISC-02`
- Page Number: 44
- Exact extracted text:

```text
HBA x
CHAPTER - 5
PROCEDURE AT THE COUNTING PLACE
PRELIMINARY
1. The counting of votes recorded in the EVMs shall be done in the presence of
the candidates and / or their agents. The counting shall be done at such a
place or places and shall be commenced on such date and at such time as the
Returning Officer may fix. The Returning Officer shall, atleast one week before
the date of poll, intimate each contesting candidate or his / her election agent
in writing the place, date and time fixed for the counting of votes. He / she
shall also intimate the candidates / their election agents in writing about the
number of counting agents that each contesting candidate shall be eligible to |
appoint for each place of counting, depending on the number of counting |
tables which the Returning Officer proposes to provide at each counting place.
```

- Repository notes: Section Title: COUNTING PROCEDURE; Topic: Testing / Preparation; Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-140

- Evidence ID: `EV-MISC-02-140`
- Source ID: `MISC-02`
- Page Number: 48
- Exact extracted text:

```text
4. Set the slide switch to position marked 1, 4. Switch ‘ON’ the unit. Check that
2, 5 or 4 as may be appropriate. Set to the serial number displayed
‘1’ if only one Ballot Unit is used. matches with the metallic number
on the rear side of the Unit.
5. Seal the Ballot Unit and put in its 5. Set the number of contesting
carrying case. candidates.
6. Press the ‘Total’ button and check
if the time and date are displayed
| correctly. The ‘CLOCK ERROR’
indicates failure of the Real Time
Clock (RTC).
7. Switch ‘OFF’ the unit and dis-
connect the Ballot Unit from the
Control Unit.
```

- Repository notes: Section Title: . 8. Seal the ‘Cand. Set’ button; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-150

- Evidence ID: `EV-MISC-02-150`
- Source ID: `MISC-02`
- Page Number: 50
- Exact extracted text:

```text
C. DAY OF COUNTING (AT THE COUNTING PLACE)
\
1. Check the Control Unit carrying case seal, unpack it and place it on counting table.
2. Check if all seals are intact. |
3. Open Result section and check if the green paper seals on the Result button are
intact and show those seals to candidates / agents.
4. Open the rear compartment seal and switch ‘ON’ the Control Unit. ;
5. Pierce the green paper seal on the ‘Result’ button and press the ‘Result’ button
and note down the results displayed sequentially.
(‘Print’ button is used for printing poll result by using special printer.)
6. Close the Result section and reseal it.
7. Switch ‘OFF’ the Control Unit and reseal the rear compartment. |
8. | Remove the power pack and reseal the Candidate Set section.
9. Put Control Unit in its carrying case.
```

- Repository notes: Section Title: C. DAY OF COUNTING (AT THE COUNTING PLACE); Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-164

- Evidence ID: `EV-MISC-02-164`
- Source ID: `MISC-02`
- Page Number: 56
- Exact extracted text:

```text
A Qa
H. RTC CALIBRATION
Time Initializer Unit
x 1. Procedure for setting the Date and Time for the Time Initializer Unit is as given below :
(a) Insert the new Battery Pack in the battery compartment of the Time Initializer Unit.
(b) Power on the Time Initializer Unit holding the HOUR and DAY keys simultaneously.
(c) The unit displays date and time. |
(d) Change the date and time values by pressing appropriate keys. |
° Use SECOND key to set seconds.
° Similarly, use MINUTE, HOUR keys to set Minutes and Hour.
e Day, Month and Year can be set by using the keys marked DAY, MONTH and i|
YEAR. i
| (e) After setting the required time, press SET key to initialize the RTC.
‘SET TIME SUCCESS’ message is displayed if the RTC was successfully set.
```

- Repository notes: Section Title: . check whether the control unit is in the KESULT state or not. Time can be set :; Topic: Hardware Description; Manufacturing / Firmware; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-165

- Evidence ID: `EV-MISC-02-165`
- Source ID: `MISC-02`
- Page Number: 56
- Exact extracted text:

```text
(f) Switch OFF the unit.
2. Procedure for setting the Date and Time of the Control Unit is as given below :
The Control Unit has to be in the RESULT mode for setting the RTC.
(a) Connect the CU to the Time Initializer Unit as shown below : |
. ions JS JS
Time Initializer Control Unit
Unit :
‘ (b) Switch ‘ON’ the Time Initializer Unit.
(c) Press the ‘MONTH’ key to display date and time on the Time Initializer Unit.
Check that Date and time is OK. If it is Not OK, follow the procedure given in
Para | of Appendix H to set the RTC of the Time Initializer Unit.
(d) Switch ON the Control Unit and check for the ‘EVM IS ON ECF’ message. {
(e) While the ‘EVM IS ON ECI message is being displayed, press and hold the
RESULT and PRINT keys until the control unit displays ‘SET TIME’ (If it doesn’t,
```

- Repository notes: Section Title: . check whether the control unit is in the KESULT state or not. Time can be set :; Topic: Hardware Description; Vote Recording / Counting; Communication; Manufacturing / Firmware; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-011

- Evidence ID: `EV-MISC-03-011`
- Source ID: `MISC-03`
- Page Number: 9
- Exact extracted text:

```text
ae
Special Features of the EVM - Multi Post
7. - Unique Serial Number : Each Control Unit (CU) has a unique Serial Number,
which matches with the metal strip number and Bar Code on the rear side of the CU.
- Keal Time Clock (RTC) : The real time clock is used to display the current time and
date. The current date and time is displayed with ‘POWER ON’ and on pressing the
‘Total’ button. Any malfunction of the RTC shall be displayed by ‘CLOCK ERROR’.
- Status of Battery Power : Battery Power status is displayed. If change of battery is
required, it also displays ‘CHANGE BATTERY’.
- Authentication : Every Ballot Unit that is connected for voting is authenticated
before use.
| - Diagnostics : Unit is used for self diagnostics that ensures proper working.
| - Power save mode : The unit goes into power save mode when it is idle, thus
enhancing the life of the battery pack.
```

- Repository notes: Section Title: - Print : The result of poll data can be printed, if required.; Topic: Hardware Description; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-034

- Evidence ID: `EV-MISC-03-034`
- Source ID: `MISC-03`
- Page Number: 18
- Exact extracted text:

```text
FIG. 13 - View of Display Section
DISPLAY PANEL
35. Display panel displays the data on two rows each having [2 characters. ;
Various type of messages which appear on this display panel and their meanings are
given below :
(I) POWER-ON DISPLAY FORMAT (ON EVERY POWER-ON) :
The CU checks the self- diagnostics of Power ON LED, Buzzer, BUSY LED, Display. If error
during diagnostics, the CU flashes the corresponding messages.
EWwM IS ON
SEC HARY ANA
CU POWER ON LED diagnostics :
If the CU POWER ON LED self-diagnostics is not OK then the CU displays the following
message.
POWER ON LED
```

- Repository notes: Section Title: Page 18; Topic: Manufacturing / Firmware; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-035

- Evidence ID: `EV-MISC-03-035`
- Source ID: `MISC-03`
- Page Number: 19
- Exact extracted text:

```text
. |
2 TR
CU BUZZER diagnostics :
Ifthe CU BUZZER self-diagnostics is not OK then the CU displays the following message.
BUZZER
NOT OK
Busy LED diagnostics :
if the CU Busy LED self-diagnostics is not OK then the CU displays the following message.
BUSY LED
NOT OK
Display diagnostics :
If tre CU display self-diagnostics is not OK then the CU displays the following message.
HiGitT B82
NOT OK
```

- Repository notes: Section Title: Page 19; Topic: Official Technical / Procedural Claim; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-036

- Evidence ID: `EV-MISC-03-036`
- Source ID: `MISC-03`
- Page Number: 19
- Exact extracted text:

```text
CU Battery diagnostics :
If the CU battery is not within the thresholds set (above 5.5 V or impedance is below .
7 ohms or AH measured <= 10%) then the CU flashes the following
message.
CHANGE
BAT TERY
BU Self-diagnostics :
When self-diagnostics is not OK, the BU sends the following information to CU. If the
Candidate key is not OK, the BU sends the following message to CU. The CU flashes it
on its display. E.g., BU Ol Key 06 Not OK,
BU
KEY 85 NOT OK
```

- Repository notes: Section Title: Page 19; Topic: Hardware Description; Manufacturing / Firmware; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-038

- Evidence ID: `EV-MISC-03-038`
- Source ID: `MISC-03`
- Page Number: 20
- Exact extracted text:

```text
if the battery is not OK then the BU sends the following message to CU, the CU flashes
it on its display.
BU Bi
CHANGE BATRY
The CU flashes the following message after Self-diagnostics :
SELF CHEEK
iN PROGRESS
Current date & time of the system is displayed as follows :
DTE G4-41 -1G
TME $8-8! -36
} Serial Number of the system is displayed as follows :
Si NUM
CIEE
```

- Repository notes: Section Title: Page 20; Topic: Hardware Description; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-048

- Evidence ID: `EV-MISC-03-048`
- Source ID: `MISC-03`
- Page Number: 26
- Exact extracted text:

```text
_—=
-19-
POSTS CANS
Ss
(II) CLEAR OPERATION DISPLAY FORMAT :
When the Clear operation is initiated by pressing the ‘Clear’ key on the CU, the following
message is displayed while the clearing of previously stored data is in progress.
) TELETING
POLLED VOTES
After clearing is complete, the following messages are displayed sequentially, to show
that votes have been reset to zero. Each message is displayed for about 4 seconds beep
for about 2 seconds between the messages.
Number of Posts :
TOTAL POSTS
```

- Repository notes: Section Title: Page 26; Topic: Vote Recording / Counting; Memory / Storage; Related Findings: MEM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-052

- Evidence ID: `EV-MISC-03-052`
- Source ID: `MISC-03`
- Page Number: 28
- Exact extracted text:

```text
If we try to vote after the election time (5 days) is over then the following message is
displayed.
ELECTION
EXCEEDED
If we try to vote after the memory of CU is full (2000 voters) the following message is
displayed.
(IV) CLOSE DISPLAY FORMAT :
The following messages are displayed sequentially, on close operation.
CLOSING
```

- Repository notes: Section Title: Page 28; Topic: Vote Recording / Counting; Memory / Storage; Related Findings: MEM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-053

- Evidence ID: `EV-MISC-03-053`
- Source ID: `MISC-03`
- Page Number: 29
- Exact extracted text:

```text
2) 2
-22-
| Current Date & time of the system is displayed as follows:
BTE @Y-Bi-i4
Serial Number of the system is displayed as follows:
SL NUM
WARD NUM :
TOTAL POSTS
POST: CANDS
POSTS CANIS
| TOTAL VOTERS
POLL
PADU NOT
```

- Repository notes: Section Title: Page 29; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-054

- Evidence ID: `EV-MISC-03-054`
- Source ID: `MISC-03`
- Page Number: 30
- Exact extracted text:

```text
Gg |< |
-23-
(V) RESULT DISPLAY FORMAT :
On press of RESULT key, the following message is displayed. Before flashing the following
message, the CU will verify the hash of the voting:
COMPUTING
RESULT
/ One day poll:
| POLL RESULT
PDT B4-B1 -14
Poll start time and end time is displayed as follows :
PST 1B -i -14
| PET (6 -Bi -i4
Multiple day polls :
```

- Repository notes: Section Title: POLL RESULT; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-055

- Evidence ID: `EV-MISC-03-055`
- Source ID: `MISC-03`
- Page Number: 30
- Exact extracted text:

```text
POLL RESULT
BAYS OF POLL
| For each day poll date and total are displayed as follows : "
POT 'S-ie-iG4
TOTAL - S63
Serial Number of the system is displayed as follows :
StL NUM
. BCUHRGEBE |
* WARD NUM |
POLL STN !
TOTAL POSTS
Po
|
```

- Repository notes: Section Title: POLL RESULT; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-059

- Evidence ID: `EV-MISC-03-059`
- Source ID: `MISC-03`
- Page Number: 33
- Exact extracted text:

```text
-26-
If the battery status is marginal, the CU displays the following message :
BATRY MARG
if the battery status is below marginal, the CU displays the following message :
CHANGE
Current Date & time of the system is displayed as follows:
DTE Gy -@i -i4
TOTRL POSTS
POST! CANIS
POSTS CANTS
TOTAL VOTERS
```

- Repository notes: Section Title: Page 33; Topic: Hardware Description; Vote Recording / Counting; Manufacturing / Firmware; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-069

- Evidence ID: `EV-MISC-03-069`
- Source ID: `MISC-03`
- Page Number: 37
- Exact extracted text:

```text
i _——n
- 30 -
Ballot Button (Fig. 11)
6. ‘Ballot’ button is pressed for enabling a voter to record his / her vote. When this ‘Ballot’
button is pressed, the ‘Busy’ lamp in the Control Unit and the ‘Ready’ lamp in the Ballot
Unit will start glowing upto the time the voter presses the Candidate button on the Ballot
Unit of all posts. The button will again become operational for the next voter only when
the earlier voter has recorded his / her vote.
Total Button (Fig. 11)
7. When the ‘Total’ button is pressed, the Display Panel of the Control Unit shows the
Battery status, Current Date and Time, the number of posts, post wise number of candidates
and the total number of voters recorded till then (this button may be pressed at any time
after a voter has recorded his / her vote or before the ‘Ballot’ button is pressed to enable
him / her to record his / her vote, but not when the ‘Busy’ lamp is ON).
```

- Repository notes: Section Title: Page 37; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-070

- Evidence ID: `EV-MISC-03-070`
- Source ID: `MISC-03`
- Page Number: 37
- Exact extracted text:

```text
| Close Button (Fig. 9)
8. Once the ‘Close’ button is pressed, no further voting is possible. This button is to be
| pressed at the close of the poll. When this button is pressed, machine displays ‘Closing’,
Current Date and Time, Serial number of the Control Unit, ward number, polling station
| number, total posts, post wise number of candidates and total voters. Finally, the display
| terminates with ‘POLL CLOSED’ message.
|
| Result Button (Fig. 10)
| 9. When the ‘Result’ button is pressed, the Display Panel of the Control Unit shows the
result of the poll for which it is used in the following sequence :
| . Computing result
° Poll result with date
° Poll Start Time (PST) and Poll End Time (PET)
* Serial number of the Controi Unit
```

- Repository notes: Section Title: Page 37; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-076

- Evidence ID: `EV-MISC-03-076`
- Source ID: `MISC-03`
- Page Number: 39
- Exact extracted text:

```text
1. Before supplying the EVMs to the Presiding Officers for use at polling stations, the machines
are prepared by the Returning Officer for such use. The Retuming Officer prepares the
machine in the presence of the candidates/ agents at such place or places and during
such hours on such dates prior to the date of poll as he / she may fix, having regard to
the number of machines which have to be so prepared, the time required for transporting
such machines to the polling stations and other relevant factors. The Returning Officer at
least one week before the date of poll or, as the case may be, fix the dates on which the
preparation of EVMs is to be taken up by him / her, give notice of the same in writing to
each candidate or his / her election agent, intimating him / her the place or places where
the machines will be so prepared and the date and time at which such preparation will
commence. He / she shall also intimate the candidate / his / her election agent, the
number of representatives that every candidate will be permitted to bring with him / her
at the aforesaid place or places, depending on the number of machines to be prepared
for use.
```

- Repository notes: Section Title: 1. Before supplying the EVMs to the Presiding Officers for use at polling stations, the machines; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-094

- Evidence ID: `EV-MISC-03-094`
- Source ID: `MISC-03`
- Page Number: 45
- Exact extracted text:

```text
EVM ISON
SEC HARY ANA
| The CU flashes the following message after Self-diagnostics :
SELF CHECK
IN PROGRESS
Current Date & time of the system is displayed as follows :
BTE BY -B! -14
TME ('@ -'& -36
Serial Number of the system is displayed as follows :
Si NUM
BOCUHREEBE |
Ward Number and Poll Station :
WARD NUM :
POLL STN ;:
```

- Repository notes: Section Title: Control Unit as explained in Para 30 of Chapter-i, and proceed as follows for setting the; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-113

- Evidence ID: `EV-MISC-03-113`
- Source ID: `MISC-03`
- Page Number: 53
- Exact extracted text:

```text
After clearing is complete, the following messages are displayed sequentially, to show
that votes have been reset to zero. Each message is displayed for aboul 4 seconds beep
| for about 2 seconds between Lhe messages.
Number of Posts :
TOTAL POSTS
a
Number of Voters :
TOTAL VOTERS
| 4
| Total polled votes :
TOTAL VOTES
a]
|
| Details of Post] :
```

- Repository notes: Section Title: Page 53; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-119

- Evidence ID: `EV-MISC-03-119`
- Source ID: `MISC-03`
- Page Number: 56
- Exact extracted text:

```text
-49-
(e) Repeat the process explained in the preceding Paras 9 (a), (b) and (c) for recording
one or more votes for each of the remaining candidates. Keep a careful account of
the votes recorded, in respect of each candidate.
(f) When the votes are being so recorded, press the ‘Total’ button on the Ballot
section to verify at any time that the votes recorded in the machine tally with the
number of votes which have been polled upto that stage.
NOTE : ‘Total’ button should be pressed only after the vole has been
recorded for any candidate and the ‘Busy’ lamp in the Display
section is OFF. |
(g) At the end of the mock poll, press the ‘Close’ button in the Result section. On the
‘Close’ button being so pressed, the pane} in the Display section will show the ]
following information sequentially :
The following messages are displayed sequentially, on close operation.
```

- Repository notes: Section Title: Page 56; Topic: Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-120

- Evidence ID: `EV-MISC-03-120`
- Source ID: `MISC-03`
- Page Number: 56
- Exact extracted text:

```text
:
CLOSING
Current Date & time of the system is displayed as follows: |
I
DrE GY 14
|
TME 1(8-(@-36
Serial number of the system is displayed as follows:
Si NUM
BCUHR ABE |
WART NLM |
POLL STN :
TOTAL POSTS
POST? CANDS
```

- Repository notes: Section Title: Page 56; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-122

- Evidence ID: `EV-MISC-03-122`
- Source ID: `MISC-03`
- Page Number: 57
- Exact extracted text:

```text
On press of RESULT key, the following message shall be displayed. Before flashing
the following message, the CU shall verify the hash of the voting.
COMPUTING
| | RESULT
After the resuit computation, the following messages are displayed sequentially.
Each message is displayed for about 4 seconds with a gap and with a beep for
Ht about 2 seconds between the messages.
One day poll:
| POLL RESULT
| PUT B4-B) -i4
| Poll start time and end time is displayed as follows :
PST 88-20-08
l
| PET | 7-88-38
```

- Repository notes: Section Title: On press of RESULT key, the following message shall be displayed. Before flashing; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-123

- Evidence ID: `EV-MISC-03-123`
- Source ID: `MISC-03`
- Page Number: 58
- Exact extracted text:

```text
-51-
Multiple day polis :
DAYS OF POLL
For each day poll date and total are displayed as follows :
PDT @S-@:-i4 |
Serial Number of the system is displayed as follows :
GL NUM |
WARD NUM |
TOTAL POSTS
TOTAL VOTERS
POST! CANDS |
:
POST! vwOTES
```

- Repository notes: Section Title: Page 58; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-126

- Evidence ID: `EV-MISC-03-126`
- Source ID: `MISC-03`
- Page Number: 60
- Exact extracted text:

```text
the serial number of the seal.
It shall also be got signed by such of the candidates / polling agents as are
present and desire to put their signatures. Note down the serial
numbers of the paper seal used and also allow the candidates / polling agents
present to note down those numbers.
|
|
```

- Repository notes: Section Title: (a) Fixing of green paper seal and closing of inner compartment :; Topic: Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-131

- Evidence ID: `EV-MISC-03-131`
- Source ID: `MISC-03`
- Page Number: 62
- Exact extracted text:

```text
only one voter goes inside the voting compartment to vote. Special care should be
taken to ensure that a voter goes in that compartment in the same order in which ’
his / her name has been entered in the ‘Register of Voters’. Also ensure that the
‘Ballot’ button is pressed only when the earlier voter has come out of the voting
compartment. At any time, if the total number of voters polled has to be ascertained
‘Total’ button should be pressed. The Display Panel will then show the total
number of voters polled by that time with other data like, Battery status, Current
Date and Time and number of contesting candidates. Please remember that the
‘Total’ button is to be pressed only when the ‘Busy’ lamp is OFF.
CAUTION : Do not open ‘Close button flap’ during poll.
Total display format
On press of the ‘Total’ key the following information is displayed. Each message is
displayed for about 7 seconds, with a gap, with beep for about 2 seconds between the
messages.
```

- Repository notes: Section Title: Page 62; Topic: Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-132

- Evidence ID: `EV-MISC-03-132`
- Source ID: `MISC-03`
- Page Number: 62
- Exact extracted text:

```text
Battery status of the system
If the battery status is high, the CU displays the following message.
BATRY HIGH
8S PERCENT
Current date & time of the system is displayed as follows:
BIE BY — 4
TME '8-86-35
```

- Repository notes: Section Title: Page 62; Topic: Hardware Description; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-134

- Evidence ID: `EV-MISC-03-134`
- Source ID: `MISC-03`
- Page Number: 63
- Exact extracted text:

```text
{b) Remove the interconnecting cable in the manner explained in Para 13 (g) of
Chapter-3.
(c) Remove the black cap attached with the Result section over the ‘Close’ button and
press the ‘Close’ button.
{d) When this button is pressed, the display panel will show the following information
sequentially :
The following messages are displayed sequentially, on close operation.
ELOSING
```

- Repository notes: Section Title: Page 63; Topic: Hardware Description; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-135

- Evidence ID: `EV-MISC-03-135`
- Source ID: `MISC-03`
- Page Number: 64
- Exact extracted text:

```text
“87-<
Current Date & time of the system is displayed as follows:
UTE 4-692 -14
TME ($8-'8-36
Seria! Number of the system is displayed as follows :
SL NUM
BCUHREG8S
WAR TT NUM 7
PLLA. STN }
TOTAL POSTS
a
POST? CANS
iS
POSTS CANIS
```

- Repository notes: Section Title: Page 64; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-137

- Evidence ID: `EV-MISC-03-137`
- Source ID: `MISC-03`
- Page Number: 65
- Exact extracted text:

```text
;
. -59-
CHAPTER -5
PROCEDURE AT THE COUNTING PLACE
|
PRELIMINARY ;
1. Thecounting of votes recorded in the EVMs shall be done in the presence of the candidates |
and / or their agents. The counting shall be done at such a place or places and shall be
commenced on such date and at such time as the Ketuming Officer may fix. The Returning
Officer shall, atleast one week before the date of poll, intimate each contesting candidate J
or his / her election agent in writing the place, date and time fixed for the counting of
votes. He / she shall also intimate the candidates / their election agents in writing about
the number of counting agents that each contesting candidate shall be eligible to appoint
for each place of counting, depending on the number of counting tables which the
```

- Repository notes: Section Title: | Returning Officer proposes to provide at each counting place.; Topic: Testing / Preparation; Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-143

- Evidence ID: `EV-MISC-03-143`
- Source ID: `MISC-03`
- Page Number: 66
- Exact extracted text:

```text
message the CU shall verify the hash of the voting data :
```

- Repository notes: Section Title: | before the commencement of poll, If the green paper seal is found not to be the same as; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-144

- Evidence ID: `EV-MISC-03-144`
- Source ID: `MISC-03`
- Page Number: 66
- Exact extracted text:

```text
COMPUTING
RESULT
After the result computation, the following messages are displayed sequentially. Each
message is displayed for about 4 seconds with a gap and a beep for about 2 seconds
between the messages.
One day poll:
POLL RESULT
PHOT B@4-B!-'4
Poll start time and end time is displayed as follows -
PST 88-00-88
. PET } 1-88-58
Multiple day polls :
POLL RESULT
DAYS OF POLL
```

- Repository notes: Section Title: | before the commencement of poll, If the green paper seal is found not to be the same as; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-145

- Evidence ID: `EV-MISC-03-145`
- Source ID: `MISC-03`
- Page Number: 67
- Exact extracted text:

```text
| -61-
For each day poll date and total are displayed as follows :
POT 65-87-84
TOTAL - 2688
| Serial Number of the system is displayed as follows :
Si NUM .
WARD NUM |
TOTAL POSTS
a
TOTAL. POTERS
e3H
TOTAL VOTES
Cu
POST? CANIS
```

- Repository notes: Section Title: Page 67; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-158

- Evidence ID: `EV-MISC-03-158`
- Source ID: `MISC-03`
- Page Number: 70
- Exact extracted text:

```text
Paper screen and seal it.
3. Maskthe candidates’ buttons not required to 3. Connect the Ballot Unit
be used.
4. Set the thumbwheel switch to position marked 4. Switch ‘ON’ the unit. Check that
O1, 02, 03 or 09 as may be appropriate. Set to the serial number displayed
‘Ol’ if only one Ballot Unit is used. matches with the metallic number
on the rear side of the Unit.
5. Seal the Ballot Unit with thread seal and paper 5. Clear the unit.
seal.
```

- Repository notes: Section Title: 2. Insert the ballot paper properly under Ballot 2. Install new Battery (power pack).; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Communication; Related Findings: HWA-001, COM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-166

- Evidence ID: `EV-MISC-03-166`
- Source ID: `MISC-03`
- Page Number: 72
- Exact extracted text:

```text
| intact and show the seal to the candidates / agents.
| 4, Open the rear compartment seal and switch ‘ON’ the Control Unit.
| 5. Pierce the green paper seal on the ‘Result’ button and press the ‘Resull’ button and
| note down the results displayed sequentially.
(‘Print’? button is used for printing poll result by using special printer and PADU unit)
| 6. Close the Result section and reseal it.
7. Switch ‘OFF’ the Control Unit and close the rear compartment.
8. Kemove the battery (power pack) and reseal the Batlery (power pack) section.
9. Reseal the Result section.
10. Put Control Unit in its carrying case.
D. DEFECTS AND REMEDIES
Sl, Nature of Defect Reasons Remedy
No.
1. ON lamp does not glow Battery (power pack) is not Insert the battery (power pack)
```

- Repository notes: Section Title: | intact and show the seal to the candidates / agents.; Topic: VVPAT; Hardware Description; Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

## Source Inventory

### ECI-01

- Source ID: `ECI-01`
- Repository filename: `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Reference identifier: `ECI-01`
- Reference row: | ECI-01 | Manual on Electronic Voting Machine and VVPAT | `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf` | ECI, inferred from filename | TODO | TODO | Metadata not yet verified. |

### MISC-01

- Source ID: `MISC-01`
- Repository filename: `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Reference identifier: `MISC-01`
- Reference row: | MISC-01 | Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail | `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

### MISC-02

- Source ID: `MISC-02`
- Repository filename: `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf`
- Reference identifier: `MISC-02`
- Reference row: | MISC-02 | Electronic Voting Machine Mk IV Instruction Manual | `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

### MISC-03

- Source ID: `MISC-03`
- Repository filename: `sources/official/EVM Multipost.pdf`
- Reference identifier: `MISC-03`
- Reference row: | MISC-03 | EVM Multipost | `sources/official/EVM Multipost.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

## Relevant Source Extracts

- Official evidence excerpts already present in the repository are included above under `Official Evidence`.
- No separate repository source-excerpt file was identified for this claim.
- Original source reference: `ECI-01` -> `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Original source reference: `MISC-01` -> `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Original source reference: `MISC-02` -> `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf`
- Original source reference: `MISC-03` -> `sources/official/EVM Multipost.pdf`

## Cross References

Related claims:

- None explicitly identified in repository metadata.

Related findings:

- `COM-001`
- `HWA-001`
- `MEM-001`
- `VVPAT-001`

Related trust assumptions:

- None explicitly identified in repository metadata.

Related appendices:

- None explicitly identified in repository metadata.

Related report sections:

- Volume III: Hardware Architecture Assessment (line 739)
- Volume V: Digital Vote Recording Architecture (line 1378)

## Repository Validation

Missing evidence:

- None.

Missing source IDs:

- None.

Missing report sections:

- None.

Placeholder references:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

OCR verification flags:

- `EV-MISC-02-013`
- `EV-MISC-02-048`
- `EV-MISC-02-049`
- `EV-MISC-02-065`
- `EV-MISC-02-069`
- `EV-MISC-02-085`
- `EV-MISC-02-102`
- `EV-MISC-02-109`
- `EV-MISC-02-110`
- `EV-MISC-02-115`
- `EV-MISC-02-119`
- `EV-MISC-02-125`
- `EV-MISC-02-140`
- `EV-MISC-02-150`
- `EV-MISC-02-164`
- `EV-MISC-02-165`
- `EV-MISC-03-011`
- `EV-MISC-03-034`
- `EV-MISC-03-035`
- `EV-MISC-03-036`
- `EV-MISC-03-038`
- `EV-MISC-03-048`
- `EV-MISC-03-052`
- `EV-MISC-03-053`
- `EV-MISC-03-054`
- `EV-MISC-03-055`
- `EV-MISC-03-059`
- `EV-MISC-03-069`
- `EV-MISC-03-070`
- `EV-MISC-03-076`
- `EV-MISC-03-094`
- `EV-MISC-03-113`
- `EV-MISC-03-119`
- `EV-MISC-03-120`
- `EV-MISC-03-122`
- `EV-MISC-03-123`
- `EV-MISC-03-126`
- `EV-MISC-03-131`
- `EV-MISC-03-132`
- `EV-MISC-03-134`
- `EV-MISC-03-135`
- `EV-MISC-03-137`
- `EV-MISC-03-143`
- `EV-MISC-03-144`
- `EV-MISC-03-145`
- `EV-MISC-03-158`
- `EV-MISC-03-166`

TODO markers:

- `ECI-01`
- `EV-MISC-02-125`
- `EV-MISC-03-035`
- `EV-MISC-03-053`
- `EV-MISC-03-054`
- `EV-MISC-03-055`
- `EV-MISC-03-094`
- `EV-MISC-03-113`
- `EV-MISC-03-120`
- `EV-MISC-03-122`
- `EV-MISC-03-123`
- `EV-MISC-03-135`
- `EV-MISC-03-137`
- `EV-MISC-03-143`
- `EV-MISC-03-144`
- `EV-MISC-03-145`
- `MISC-01`
- `MISC-02`
- `MISC-03`

## Reviewer Workspace

### Official Evidence Summary

The linked official evidence entries document the claim recorded for `CLM-030`.

- Official claim: Official manuals describe self-check, diagnostic, battery, date/time, serial-number, display-message, or hash-verification behavior.
- Evidence IDs: `EV-ECI-01-013`, `EV-ECI-01-025`, `EV-ECI-01-066`, `EV-ECI-01-067`, `EV-ECI-01-140`, `EV-ECI-01-141`, `EV-ECI-01-170`, `EV-ECI-01-172`, `EV-ECI-01-184`, `EV-ECI-01-187`, `EV-ECI-01-199`, `EV-ECI-01-200`, `EV-ECI-01-266`, `EV-ECI-01-267`, `EV-ECI-01-275`, `EV-ECI-01-288`, `EV-ECI-01-289`, `EV-ECI-01-290`, `EV-ECI-01-302`, `EV-ECI-01-364`, `EV-ECI-01-365`, `EV-ECI-01-394`, `EV-ECI-01-398`, `EV-MISC-01-115`, `EV-MISC-02-013`, `EV-MISC-02-048`, `EV-MISC-02-049`, `EV-MISC-02-065`, `EV-MISC-02-069`, `EV-MISC-02-085`, `EV-MISC-02-102`, `EV-MISC-02-109`, `EV-MISC-02-110`, `EV-MISC-02-115`, `EV-MISC-02-119`, `EV-MISC-02-125`, `EV-MISC-02-140`, `EV-MISC-02-150`, `EV-MISC-02-164`, `EV-MISC-02-165`, `EV-MISC-03-011`, `EV-MISC-03-034`, `EV-MISC-03-035`, `EV-MISC-03-036`, `EV-MISC-03-038`, `EV-MISC-03-048`, `EV-MISC-03-052`, `EV-MISC-03-053`, `EV-MISC-03-054`, `EV-MISC-03-055`, `EV-MISC-03-059`, `EV-MISC-03-069`, `EV-MISC-03-070`, `EV-MISC-03-076`, `EV-MISC-03-094`, `EV-MISC-03-113`, `EV-MISC-03-119`, `EV-MISC-03-120`, `EV-MISC-03-122`, `EV-MISC-03-123`, `EV-MISC-03-126`, `EV-MISC-03-131`, `EV-MISC-03-132`, `EV-MISC-03-134`, `EV-MISC-03-135`, `EV-MISC-03-137`, `EV-MISC-03-143`, `EV-MISC-03-144`, `EV-MISC-03-145`, `EV-MISC-03-158`, `EV-MISC-03-166`
- Source IDs: `ECI-01`, `MISC-01`, `MISC-02`, `MISC-03`
- Volumes referenced: Volume III, Volume V

### Independent Technical Evidence

No independent technical evidence is integrated in this compact reviewer section for this claim. The evaluation is limited to the cited repository evidence and the completed reviewer finding supplied for integration.

### Technical Analysis

No additional technical analysis is added in this integration pass. The claim is treated within the descriptive or procedural scope stated in the claim traceability matrix.

### Assurance Assessment

Supported within the stated claim scope. The assurance distinction remains limited: the repository records official documentation and procedural descriptions, but this integration does not independently verify implementation effectiveness, deployment completeness, operational compliance, or resistance to all tampering scenarios.

### Evidence Gaps

No claim-specific evidence gaps were supplied for this compact evaluation beyond the repository validation flags already present in this package, including placeholder references, OCR verification flags, and TODO markers where listed.

### Auditor Questions

No claim-specific auditor questions were supplied for this compact evaluation.

### Preliminary Finding

**Status: Supported**

**Rationale:** The repository evidence package contains official-document evidence for the claim as worded in the claim traceability matrix. This finding supports the presence and traceability of the official claim within the cited source material. It does not convert documented procedure into demonstrated implementation, official assertion into independent verification, architecture into deployment assurance, OTP firmware into firmware authenticity, or procedural controls into proof that tampering is impossible.

### References

Repository references used by this review package:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

Supporting evidence entries:

- `EV-ECI-01-013`
- `EV-ECI-01-025`
- `EV-ECI-01-066`
- `EV-ECI-01-067`
- `EV-ECI-01-140`
- `EV-ECI-01-141`
- `EV-ECI-01-170`
- `EV-ECI-01-172`
- `EV-ECI-01-184`
- `EV-ECI-01-187`
- `EV-ECI-01-199`
- `EV-ECI-01-200`
- `EV-ECI-01-266`
- `EV-ECI-01-267`
- `EV-ECI-01-275`
- `EV-ECI-01-288`
- `EV-ECI-01-289`
- `EV-ECI-01-290`
- `EV-ECI-01-302`
- `EV-ECI-01-364`
- `EV-ECI-01-365`
- `EV-ECI-01-394`
- `EV-ECI-01-398`
- `EV-MISC-01-115`
- `EV-MISC-02-013`
- `EV-MISC-02-048`
- `EV-MISC-02-049`
- `EV-MISC-02-065`
- `EV-MISC-02-069`
- `EV-MISC-02-085`
- `EV-MISC-02-102`
- `EV-MISC-02-109`
- `EV-MISC-02-110`
- `EV-MISC-02-115`
- `EV-MISC-02-119`
- `EV-MISC-02-125`
- `EV-MISC-02-140`
- `EV-MISC-02-150`
- `EV-MISC-02-164`
- `EV-MISC-02-165`
- `EV-MISC-03-011`
- `EV-MISC-03-034`
- `EV-MISC-03-035`
- `EV-MISC-03-036`
- `EV-MISC-03-038`
- `EV-MISC-03-048`
- `EV-MISC-03-052`
- `EV-MISC-03-053`
- `EV-MISC-03-054`
- `EV-MISC-03-055`
- `EV-MISC-03-059`
- `EV-MISC-03-069`
- `EV-MISC-03-070`
- `EV-MISC-03-076`
- `EV-MISC-03-094`
- `EV-MISC-03-113`
- `EV-MISC-03-119`
- `EV-MISC-03-120`
- `EV-MISC-03-122`
- `EV-MISC-03-123`
- `EV-MISC-03-126`
- `EV-MISC-03-131`
- `EV-MISC-03-132`
- `EV-MISC-03-134`
- `EV-MISC-03-135`
- `EV-MISC-03-137`
- `EV-MISC-03-143`
- `EV-MISC-03-144`
- `EV-MISC-03-145`
- `EV-MISC-03-158`
- `EV-MISC-03-166`

Related report volumes: Volume III, Volume V

Related findings recorded in repository metadata: `COM-001`, `HWA-001`, `MEM-001`, `VVPAT-001`

Related trust assumptions recorded in repository metadata: None identified in repository metadata.

### Editorial Notes

Compact reviewer integration form used for this descriptive or procedural claim. No technical reassessment, claim split, or evidence reinterpretation was performed in this integration pass.

---

# CLM-031 Review Package

## Claim Information

Claim ID: CLM-031

Claim Title: Official training material identifies examples of EVM/VVPAT protocol or guideline violations.

Official Claim: Official training material identifies examples of EVM/VVPAT protocol or guideline violations.

Current CTM Status: Not Yet Evaluated

Volumes Referenced: Volume IV

## Traceability

Evidence IDs:

- `EV-MISC-01-004`
- `EV-MISC-01-047`
- `EV-MISC-01-048`
- `EV-MISC-01-050`
- `EV-MISC-01-051`

Source IDs:

- `MISC-01`

Related Findings:

- `HWA-001`
- `VVPAT-001`

Related Trust Assumptions:

- None explicitly identified in repository metadata.

## Official Evidence

### EV-MISC-01-004

- Evidence ID: `EV-MISC-01-004`
- Source ID: `MISC-01`
- Page Number: 5
- Exact extracted text:

```text
3. Examples of Violation of EVM-VVPAT Protocol
and Guidelines
```

- Repository notes: Section Title: 3. Examples of Violation of EVM-VVPAT Protocol; Topic: VVPAT; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-047

- Evidence ID: `EV-MISC-01-047`
- Source ID: `MISC-01`
- Page Number: 35
- Exact extracted text:

```text
Examples of Violation of EVM-VVPAT
Protocol & Guidelines
1. EVM Found in Sector Officer’s
House in Guna AC, Madhya Pradesh
in violation of ECI Protocol. Enquiry
was ordered by ECI
```

- Repository notes: Section Title: Examples of Violation of EVM-VVPAT; Topic: VVPAT; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-048

- Evidence ID: `EV-MISC-01-048`
- Source ID: `MISC-01`
- Page Number: 35
- Exact extracted text:

```text
2. Tamil Nadu Elections 2021- A duo
carrying two EVMs and a VVPAT
machine on a two-wheeler were
caught by motorists and passers-by in
Velachery after polling ended. Action
was initiated against the concerned
for not following ECI guidelines
```

- Repository notes: Section Title: Examples of Violation of EVM-VVPAT; Topic: VVPAT; Hardware Description; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-050

- Evidence ID: `EV-MISC-01-050`
- Source ID: `MISC-01`
- Page Number: 37
- Exact extracted text:

```text
Examples of Violation of Protocol
4. During the UP Elections held in 2022,in Varanasi, the machines were transported in an open lorry
without following the ECI guidelines. EC has ordered action against Varanasi ADM for violating the
rules.
5. In Bareilly, ballot boxes and other election items were found inside a garbage collection bin of the
local municipality in the Baheri area. The officials were replaced on the direction of the Election
Commission. The Additional Election Officer VK Singh was removed from the election process
6. In Sonbhadra district, ballot slips were recovered from a box inside the vehicle of the additional
district magistrate, who was suspended from duty
7. CCTVs outside the EVM strong room in MP didn't work for over an hour as electricity supply was
cut off and no alternate power supply was available. Candidates and Agents who had camped there
took objection and the issue was resolved after ECI intervened.
8. In Sagar constituency of MP there were complaints over the transport of EVMs in four vehicles of
which one had no number plate. Alternate vehicle as per ECI guidelines was arranged and EVMs
```

- Repository notes: Section Title: Page 37; Topic: Hardware Description; Procedural Safeguard / Chain of Custody; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-051

- Evidence ID: `EV-MISC-01-051`
- Source ID: `MISC-01`
- Page Number: 37
- Exact extracted text:

```text
were transported
9. In Pandhana constituency, six officers were served show-cause notices after reports arose of polling
staff failing to deposit EVMs on time and keeping them in a police station.
10. EVM was found abandoned on a highway off Shahbad areas in Kishnaganj assembly constituency,
after it fell off the vehicle transporting the set. It was being transported in an open vehicle without
following the ECI guidelines.
```

- Repository notes: Section Title: Page 37; Topic: Procedural Safeguard / Chain of Custody; Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

## Source Inventory

### MISC-01

- Source ID: `MISC-01`
- Repository filename: `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Reference identifier: `MISC-01`
- Reference row: | MISC-01 | Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail | `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

## Relevant Source Extracts

- Official evidence excerpts already present in the repository are included above under `Official Evidence`.
- No separate repository source-excerpt file was identified for this claim.
- Original source reference: `MISC-01` -> `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`

## Cross References

Related claims:

- None explicitly identified in repository metadata.

Related findings:

- `HWA-001`
- `VVPAT-001`

Related trust assumptions:

- None explicitly identified in repository metadata.

Related appendices:

- None explicitly identified in repository metadata.

Related report sections:

- Volume IV: Trust Model and Security Assumptions (line 1044)

## Repository Validation

Missing evidence:

- None.

Missing source IDs:

- None.

Missing report sections:

- None.

Placeholder references:

- `MISC-01`

OCR verification flags:

- None.

TODO markers:

- `EV-MISC-01-051`
- `MISC-01`

## Reviewer Workspace

### Official Evidence Summary

The linked official evidence entries document the claim recorded for `CLM-031`.

- Official claim: Official training material identifies examples of EVM/VVPAT protocol or guideline violations.
- Evidence IDs: `EV-MISC-01-004`, `EV-MISC-01-047`, `EV-MISC-01-048`, `EV-MISC-01-050`, `EV-MISC-01-051`
- Source IDs: `MISC-01`
- Volumes referenced: Volume IV

### Independent Technical Evidence

No independent technical evidence is integrated in this compact reviewer section for this claim. The evaluation is limited to the cited repository evidence and the completed reviewer finding supplied for integration.

### Technical Analysis

No additional technical analysis is added in this integration pass. The claim is treated within the descriptive or procedural scope stated in the claim traceability matrix.

### Assurance Assessment

Supported within the stated claim scope. The assurance distinction remains limited: the repository records official documentation and procedural descriptions, but this integration does not independently verify implementation effectiveness, deployment completeness, operational compliance, or resistance to all tampering scenarios.

### Evidence Gaps

No claim-specific evidence gaps were supplied for this compact evaluation beyond the repository validation flags already present in this package, including placeholder references, OCR verification flags, and TODO markers where listed.

### Auditor Questions

No claim-specific auditor questions were supplied for this compact evaluation.

### Preliminary Finding

**Status: Supported**

**Rationale:** The repository evidence package contains official-document evidence for the claim as worded in the claim traceability matrix. This finding supports the presence and traceability of the official claim within the cited source material. It does not convert documented procedure into demonstrated implementation, official assertion into independent verification, architecture into deployment assurance, OTP firmware into firmware authenticity, or procedural controls into proof that tampering is impossible.

### References

Repository references used by this review package:

- `MISC-01`

Supporting evidence entries:

- `EV-MISC-01-004`
- `EV-MISC-01-047`
- `EV-MISC-01-048`
- `EV-MISC-01-050`
- `EV-MISC-01-051`

Related report volumes: Volume IV

Related findings recorded in repository metadata: `HWA-001`, `VVPAT-001`

Related trust assumptions recorded in repository metadata: None identified in repository metadata.

### Editorial Notes

Compact reviewer integration form used for this descriptive or procedural claim. No technical reassessment, claim split, or evidence reinterpretation was performed in this integration pass.

---

# CLM-032 Review Package

## Claim Information

Claim ID: CLM-032

Claim Title: Official material specifies forms, certificates, annexures, registers, reports, or documented records connected with EVM/VVPAT procedures.

Official Claim: Official material specifies forms, certificates, annexures, registers, reports, or documented records connected with EVM/VVPAT procedures.

Current CTM Status: Not Yet Evaluated

Volumes Referenced: Volume I, Volume IV

## Traceability

Evidence IDs:

- `EV-ECI-01-220`
- `EV-ECI-01-221`
- `EV-ECI-01-371`
- `EV-ECI-01-372`
- `EV-ECI-01-374`
- `EV-MISC-02-082`

Source IDs:

- `ECI-01`
- `MISC-02`

Related Findings:

- `HWA-001`
- `VVPAT-001`

Related Trust Assumptions:

- None explicitly identified in repository metadata.

## Official Evidence

### EV-ECI-01-220

- Evidence ID: `EV-ECI-01-220`
- Source ID: `ECI-01`
- Page Number: 65
- Exact extracted text:

```text
sized container with lid, of dimensions 14 inch X 10 inch X 5 inch (length x breadth x
height), to easily accommodate around 1400 Printed Paper Slips, to be kept on the table of
VCB. This Container should be made of sturdy transparent material like plastic etc. Sample
images of the Container are available in Annexure-30.
b) For keeping VVPAT paper slips of the respective candidates, a Pigeonhole Framework
should be prepared in advance according to the number of candidates including NOTA,
with one additional pigeonhole for keeping self-test slips of the VVPAT, and to be kept
on the table of VCB.
i. The minimum number of Pigeonholes in the Framework must be equal to the
number of candidates plus 2 (two).
ii. The size of each compartment (Pigeonhole) must be atleast 6 inch X 4 inch X 4
inch (length x breadth x height).
iii. The pigeonhole structure should be made of sturdy transparent material like plastic
etc, having a fixed base, to prevent any VVPAT paper slip from slipping underneath.
```

- Repository notes: Section Title: iv. The symbol of each contesting candidate as per the Ballot Paper should be affixed; Topic: VVPAT; Related Findings: VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-221

- Evidence ID: `EV-ECI-01-221`
- Source ID: `ECI-01`
- Page Number: 65
- Exact extracted text:

```text
iv. The symbol of each contesting candidate as per the Ballot Paper should be affixed
on the wall of the pigeonhole allotted to the particular candidates. The symbol
should be printed in black and white on a plain paper of minimum size 4inch X
3 inch. Sample images of the Pigeonhole Framework are placed in Annexure-30.
c) At least 100 Rubber bands for making bundles of 25 VVPAT paper slips.
Step-2
a) Bring the VVPAT unit(s) of the respective polling station(s) to the VCB one by one.
b) In case a VVPAT unit was replaced during poll at that polling station, bring all the VVPAT
units used at that polling station to the VCB.
Step-3
a) Take out the printed paper slips from VVPAT used at the polling station, before beginning
the counting of VVPAT paper slips for that polling station. In case more than one VVPAT
were used, count slips of each VVPATs separately, one by one and enter the result of each
VVPAT in the Annexure-31 (separate for each VVPAT). Thereafter, prepare the Final
```

- Repository notes: Section Title: iv. The symbol of each contesting candidate as per the Ballot Paper should be affixed; Topic: VVPAT; Hardware Description; Testing / Preparation; Vote Recording / Counting; Related Findings: HWA-001, VVPAT-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-371

- Evidence ID: `EV-ECI-01-371`
- Source ID: `ECI-01`
- Page Number: 140
- Exact extracted text:

```text
No. of votes polled No. of votes
Polling
Unique ID No. displayed by Control polled in the
Sl.No. Station
of Control Unit Unit on pressing Control Unit as Remarks
No.
TOTAL button per Form 17C
```

- Repository notes: Section Title: (Report on discrepancy in total votes shown in the Control Unit whose; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-372

- Evidence ID: `EV-ECI-01-372`
- Source ID: `ECI-01`
- Page Number: 140
- Exact extracted text:

```text
As the margin of votes between the candidate having highest votes and the runner up is more
than the votes polled mentioned in the Form17 C relating to the Control Unit(s) mentioned
above, the matter is being referred to the Commission for permission to set aside the votes polled
in the said Control Units (s) and to declare the result.
```

- Repository notes: Section Title: (Report on discrepancy in total votes shown in the Control Unit whose; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-374

- Evidence ID: `EV-ECI-01-374`
- Source ID: `ECI-01`
- Page Number: 141
- Exact extracted text:

```text
As the margin of votes between the candidate having highest votes and the runner up is less than
the votes polled mentioned in the Form 17C relating to the Control Unit(s) mentioned above, the
matter is being referred to the Commission for appropriate orders.
Statement showing votes polled by the candidates having highest voters and runner up
```

- Repository notes: Section Title: (Report on discrepancy in total votes shown in the Control Unit whose; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-02-082

- Evidence ID: `EV-MISC-02-082`
- Source ID: `MISC-02`
- Page Number: 30
- Exact extracted text:

```text
-23-
Change Battery
“Change Battery’ is displayed when the battery strength is lower than the lower end
of low. The battery strength is monitored for each ballot operation. When the voltage
goes below the lower end of low, the message ‘CHANGE BATTERY’ is displayed
after every vote is registered in the machine. It is recommended that the power
pack be changed at the earliest.
| |
¥ Electioh Commission of india |
PLUG 3
| BOTTOM SURFACE
j OF POWER PACK
FIG. 20 Installing the power pack
NOTE : It is advisable always to use new battery at the start of polling.
```

- Repository notes: Section Title: SETTING THE NUMBER OF CONTESTING CANDIDATES; Topic: Hardware Description; Vote Recording / Counting; Manufacturing / Firmware; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

## Source Inventory

### ECI-01

- Source ID: `ECI-01`
- Repository filename: `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Reference identifier: `ECI-01`
- Reference row: | ECI-01 | Manual on Electronic Voting Machine and VVPAT | `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf` | ECI, inferred from filename | TODO | TODO | Metadata not yet verified. |

### MISC-02

- Source ID: `MISC-02`
- Repository filename: `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf`
- Reference identifier: `MISC-02`
- Reference row: | MISC-02 | Electronic Voting Machine Mk IV Instruction Manual | `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

## Relevant Source Extracts

- Official evidence excerpts already present in the repository are included above under `Official Evidence`.
- No separate repository source-excerpt file was identified for this claim.
- Original source reference: `ECI-01` -> `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Original source reference: `MISC-02` -> `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf`

## Cross References

Related claims:

- None explicitly identified in repository metadata.

Related findings:

- `HWA-001`
- `VVPAT-001`

Related trust assumptions:

- None explicitly identified in repository metadata.

Related appendices:

- None explicitly identified in repository metadata.

Related report sections:

- Volume I: Assessment Basis (line 129)
- Volume IV: Trust Model and Security Assumptions (line 1044)

## Repository Validation

Missing evidence:

- None.

Missing source IDs:

- None.

Missing report sections:

- None.

Placeholder references:

- `ECI-01`
- `MISC-02`

OCR verification flags:

- `EV-MISC-02-082`

TODO markers:

- `ECI-01`
- `MISC-02`

## Reviewer Workspace

### Official Evidence Summary

The linked official evidence entries document the claim recorded for `CLM-032`.

- Official claim: Official material specifies forms, certificates, annexures, registers, reports, or documented records connected with EVM/VVPAT procedures.
- Evidence IDs: `EV-ECI-01-220`, `EV-ECI-01-221`, `EV-ECI-01-371`, `EV-ECI-01-372`, `EV-ECI-01-374`, `EV-MISC-02-082`
- Source IDs: `ECI-01`, `MISC-02`
- Volumes referenced: Volume I, Volume IV

### Independent Technical Evidence

No independent technical evidence is integrated in this compact reviewer section for this claim. The evaluation is limited to the cited repository evidence and the completed reviewer finding supplied for integration.

### Technical Analysis

No additional technical analysis is added in this integration pass. The claim is treated within the descriptive or procedural scope stated in the claim traceability matrix.

### Assurance Assessment

Supported within the stated claim scope. The assurance distinction remains limited: the repository records official documentation and procedural descriptions, but this integration does not independently verify implementation effectiveness, deployment completeness, operational compliance, or resistance to all tampering scenarios.

### Evidence Gaps

No claim-specific evidence gaps were supplied for this compact evaluation beyond the repository validation flags already present in this package, including placeholder references, OCR verification flags, and TODO markers where listed.

### Auditor Questions

No claim-specific auditor questions were supplied for this compact evaluation.

### Preliminary Finding

**Status: Supported**

**Rationale:** The repository evidence package contains official-document evidence for the claim as worded in the claim traceability matrix. This finding supports the presence and traceability of the official claim within the cited source material. It does not convert documented procedure into demonstrated implementation, official assertion into independent verification, architecture into deployment assurance, OTP firmware into firmware authenticity, or procedural controls into proof that tampering is impossible.

### References

Repository references used by this review package:

- `ECI-01`
- `MISC-02`

Supporting evidence entries:

- `EV-ECI-01-220`
- `EV-ECI-01-221`
- `EV-ECI-01-371`
- `EV-ECI-01-372`
- `EV-ECI-01-374`
- `EV-MISC-02-082`

Related report volumes: Volume I, Volume IV

Related findings recorded in repository metadata: `HWA-001`, `VVPAT-001`

Related trust assumptions recorded in repository metadata: None identified in repository metadata.

### Editorial Notes

Compact reviewer integration form used for this descriptive or procedural claim. No technical reassessment, claim split, or evidence reinterpretation was performed in this integration pass.

---

# CLM-033 Review Package

## Claim Information

Claim ID: CLM-033

Claim Title: Official material contains other procedural, introductory, or contextual EVM/VVPAT statements not consolidated under a more specific claim.

Official Claim: Official material contains other procedural, introductory, or contextual EVM/VVPAT statements not consolidated under a more specific claim.

Current CTM Status: Not Yet Evaluated

Volumes Referenced: Volume I, Volume II

## Traceability

Evidence IDs:

- `EV-ECI-01-130`
- `EV-ECI-01-131`
- `EV-ECI-01-256`
- `EV-ECI-01-383`
- `EV-MISC-01-011`
- `EV-MISC-01-012`
- `EV-MISC-01-054`
- `EV-MISC-01-056`
- `EV-MISC-01-143`
- `EV-MISC-02-001`
- `EV-MISC-02-002`
- `EV-MISC-02-016`
- `EV-MISC-02-038`
- `EV-MISC-02-043`
- `EV-MISC-02-044`
- `EV-MISC-02-045`
- `EV-MISC-02-046`
- `EV-MISC-02-047`
- `EV-MISC-02-056`
- `EV-MISC-02-059`
- `EV-MISC-02-060`
- `EV-MISC-02-062`
- `EV-MISC-02-073`
- `EV-MISC-02-081`
- `EV-MISC-02-103`
- `EV-MISC-02-104`
- `EV-MISC-02-108`
- `EV-MISC-02-132`
- `EV-MISC-02-133`
- `EV-MISC-02-144`
- `EV-MISC-02-146`
- `EV-MISC-02-147`
- `EV-MISC-02-148`
- `EV-MISC-02-152`
- `EV-MISC-02-154`
- `EV-MISC-02-163`
- `EV-MISC-02-168`
- `EV-MISC-03-001`
- `EV-MISC-03-013`
- `EV-MISC-03-040`
- `EV-MISC-03-041`
- `EV-MISC-03-042`
- `EV-MISC-03-043`
- `EV-MISC-03-058`
- `EV-MISC-03-064`
- `EV-MISC-03-065`
- `EV-MISC-03-082`
- `EV-MISC-03-096`
- `EV-MISC-03-150`
- `EV-MISC-03-157`
- `EV-MISC-03-159`
- `EV-MISC-03-164`
- `EV-MISC-03-168`
- `EV-MISC-03-169`
- `EV-MISC-03-170`
- `EV-MISC-03-172`
- `EV-MISC-03-178`
- `EV-MISC-03-179`
- `EV-MISC-03-187`

Source IDs:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

Related Findings:

- `HWA-001`
- `MEM-001`

Related Trust Assumptions:

- None explicitly identified in repository metadata.

## Official Evidence

### EV-ECI-01-130

- Evidence ID: `EV-ECI-01-130`
- Source ID: `ECI-01`
- Page Number: 36
- Exact extracted text:

```text
Detailed instructions of the tasks performed during preparation of BU and CU of EVMs are
available in the Handbook for RO. Execute the following additional tasks:
```

- Repository notes: Section Title: c. Allow authorized engineers/technical staff of BEL and ECIL only to enter the preparation; Topic: Testing / Preparation; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-131

- Evidence ID: `EV-ECI-01-131`
- Source ID: `ECI-01`
- Page Number: 36
- Exact extracted text:

```text
b. Separately issue detailed instructions for checking of BU by BEL and ECIL for their respective
machines and the list of equipments to carry within the preparation hall.
```

- Repository notes: Section Title: c. Allow authorized engineers/technical staff of BEL and ECIL only to enter the preparation; Topic: Hardware Description; Testing / Preparation; Manufacturing / Firmware; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-256

- Evidence ID: `EV-ECI-01-256`
- Source ID: `ECI-01`
- Page Number: 80
- Exact extracted text:

```text
“61A. Voting machines at elections.—Notwithstanding anything contained in this Act or the rules made there
under, the giving and recording of votes by voting machines in such manner as may be prescribed, may be adopted
in such constituency or constituencies as the Election Commission may, having regard to the circumstances of each
case, specify.”
Explanation.—For the purpose of this section, “voting machine” means any machine or apparatus whether
operated electronically or otherwise used for giving or recording of votes and any reference to a ballot box or ballot
paper in this Act or the rules made there under shall, save as otherwise provided, be construed as including a
reference to such voting machine wherever such voting machine is used at any election.
The Supreme Court upheld the validity of the above provision in All India Anna Dravida
Munnetra Kazhagam v/s. Chief Election Commissioner and others [2002(UJ)(1)387]
[NOTE: In case of any discrepancy kindly refer Manual of Election Laws] THE
REPRESENTATION OF THE PEOPLE ACT, 1951 – 58 Fresh poll in the case of
destruction, etc., of ballot boxes.—
1) If at any election,—
```

- Repository notes: Section Title: a) any ballot box used at a polling station or at a place fixed for the poll is unlawfully taken; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-ECI-01-383

- Evidence ID: `EV-ECI-01-383`
- Source ID: `ECI-01`
- Page Number: 146
- Exact extracted text:

```text
(a) total number of test votes to be deducted: Total No. Sl.No.(s) of elector(s) in Form17A
……… …………...............……….
(b) Candidate(s) for whom test vote(s)cast: Sl.No. Name of candidate No .of
votes
```

- Repository notes: Section Title: Page 146; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-011

- Evidence ID: `EV-MISC-01-011`
- Source ID: `MISC-01`
- Page Number: 8
- Exact extracted text:

```text
FLOW CHART (EVM PROCESS AT A GLANCE)
Concept and Designing of Electronic Voting Machines (EVMs)
ELECTION COMMISSION OF INDIA (ECI)
(Convey requirement of facilities required in EVM)
```

- Repository notes: Section Title: FLOW CHART (EVM PROCESS AT A GLANCE); Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-012

- Evidence ID: `EV-MISC-01-012`
- Source ID: `MISC-01`
- Page Number: 9
- Exact extracted text:

```text
Procurement of EVMs
ELECTION COMMISSION OF INDIA (ECI)
{Place a Purchase Order to Manufacturers (BEL &
ECIL) on 50:50 basis & allocate consignee
(States/UTs) to whom supply is given}
```

- Repository notes: Section Title: Procurement of EVMs; Topic: Manufacturing / Firmware; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-054

- Evidence ID: `EV-MISC-01-054`
- Source ID: `MISC-01`
- Page Number: 39
- Exact extracted text:

```text
2. SECURE DEVELOPMENT &
MANUFACTURING
 Manufactured by Premium PSUs- BEL & ECIL: Both deal with manufacturing
of sensitive equipment critical to the safety and security of the Nation and have
strong security protocols.
```

- Repository notes: Section Title:  Secure Manufacturing: 3-level Physical/Process access Control, Regular; Topic: Procedural Safeguard / Chain of Custody; Manufacturing / Firmware; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-056

- Evidence ID: `EV-MISC-01-056`
- Source ID: `MISC-01`
- Page Number: 39
- Exact extracted text:

```text
 Third Party Testing by Standardisation Testing and Quality Certification (STQC)
as per Standards & Quality Process set by TEC. Software is also tested &
checked by STQC for authentication.
```

- Repository notes: Section Title:  Secure Manufacturing: 3-level Physical/Process access Control, Regular; Topic: Testing / Preparation; Related Findings: TODO; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-01-143

- Evidence ID: `EV-MISC-01-143`
- Source ID: `MISC-01`
- Page Number: 97
- Exact extracted text:

```text
1. Delhi High Court (Viplav Sharma Vs Union of India and Ors CWP No. 5521 of
2004; Kunwar GS Chahan Vs Union of India CPW No. 5906 of 2004)
In these cases, it was contended that the Election Commission could use electronic voting
machines under Section 61A only in selected constituencies having regard to the circumstances of
each case, and not routinely in all the assembly constituencies in a state. The above petitions were
dismissed by the Delhi High Court on 23.5.2005.
```

- Repository notes: Section Title: Page 97; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: High; Notes: Extracted from PDF text layer.

### EV-MISC-02-001

- Evidence ID: `EV-MISC-02-001`
- Source ID: `MISC-02`
- Page Number: 1
- Exact extracted text:

```text
Electronic Voting Machine Mk IV
Instruction Manual
\ er : ee ‘
/
ELECTION COMMISSION OF INDIA
```

- Repository notes: Section Title: Page 1; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-002

- Evidence ID: `EV-MISC-02-002`
- Source ID: `MISC-02`
- Page Number: 3
- Exact extracted text:

```text
FOR OFFICIAL USE ONLY
ELECTRONIC VOTING MACHINE Mk IV
INSTRUCTION MANUAL
. PREPARED AND PUBLISHED BY
BHARAT ELECTRONICS LTD.
Jalahalli P.O., Bangalore-560 013.
Under the Authority of
ELECTION COMMISSION OF INDIA
é
```

- Repository notes: Section Title: Page 3; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-016

- Evidence ID: `EV-MISC-02-016`
- Source ID: `MISC-02`
- Page Number: 9
- Exact extracted text:

```text
| FIG. 1 BU, CU carrying cases (Closed condition)
{|
```

- Repository notes: Section Title: Page 9; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-038

- Evidence ID: `EV-MISC-02-038`
- Source ID: `MISC-02`
- Page Number: 17
- Exact extracted text:

```text
‘ON’ Lamp .
| 25. The ‘ON’ lamp is located at the top left corner of the display section. When the
power switch is pushed upwards to the ‘ON’ position, the lamp glows GREEN to
indicate that the EVM is ready for use (Fig. 13). If no button is operated for
10 minutes, the CU goes to power save mode indicated by flickering of green ‘ON’
lamp. The system comes out of this mode with the activation of any button on the
, CU. The unit does not go into power save mode in case of Real Time Clock (RTC) .
failure.
|
|
```

- Repository notes: Section Title: Page 17; Topic: Hardware Description; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-043

- Evidence ID: `EV-MISC-02-043`
- Source ID: `MISC-02`
- Page Number: 19
- Exact extracted text:

```text
(h) END Indicates the end of display sequence
ivi after pressing of ‘Clear’ or ‘Result’ button
| (i) Indicates that the maximum number of
```

- Repository notes: Section Title: Page 19; Topic: Hardware Description; Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-044

- Evidence ID: `EV-MISC-02-044`
- Source ID: `MISC-02`
- Page Number: 19
- Exact extracted text:

```text
' votes (2000) for which the machine is
```

- Repository notes: Section Title: Page 19; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-045

- Evidence ID: `EV-MISC-02-045`
- Source ID: `MISC-02`
- Page Number: 19
- Exact extracted text:

```text
machine is designed to store 2000 votes
in its memory.
```

- Repository notes: Section Title: Page 19; Topic: Hardware Description; Vote Recording / Counting; Memory / Storage; Related Findings: HWA-001, MEM-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-046

- Evidence ID: `EV-MISC-02-046`
- Source ID: `MISC-02`
- Page Number: 19
- Exact extracted text:

```text
(j) LANZTITSBATES Indicates that the machine is set for XX
wae candidates. XX can vary from 02 to 64.
aN “SN
```

- Repository notes: Section Title: Page 19; Topic: Hardware Description; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-047

- Evidence ID: `EV-MISC-02-047`
- Source ID: `MISC-02`
- Page Number: 19
- Exact extracted text:

```text
(k) Indicates that total number of votes polled ;
TOTAL POLLED ic taaz P
POTES {4671
) ANID DATE -£36) indicates that the Candidate No. 6 has polled
255 votes
VOTES 235
(m) Indicates that the Power pack is weak
|
‘
```

- Repository notes: Section Title: Page 19; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-056

- Evidence ID: `EV-MISC-02-056`
- Source ID: `MISC-02`
- Page Number: 22
- Exact extracted text:

```text
! RED. This is a visual indication to the voter that his / her vote has been
```

- Repository notes: Section Title: i. Against each candidate’s name and symbol, there is a blue button, the access; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-059

- Evidence ID: `EV-MISC-02-059`
- Source ID: `MISC-02`
- Page Number: 22
- Exact extracted text:

```text
3. To switch on the EVM, the ‘Power’ switch is to be pushed upwards to the
position marked ‘ON’.
```

- Repository notes: Section Title: i. Against each candidate’s name and symbol, there is a blue button, the access; Topic: Official Technical / Procedural Claim; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-060

- Evidence ID: `EV-MISC-02-060`
- Source ID: `MISC-02`
- Page Number: 22
- Exact extracted text:

```text
4. The ‘Cand. Set’ button is used for setting the EVM for the number of candidates
```

- Repository notes: Section Title: i. Against each candidate’s name and symbol, there is a blue button, the access; Topic: Hardware Description; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-062

- Evidence ID: `EV-MISC-02-062`
- Source ID: `MISC-02`
- Page Number: 22
- Exact extracted text:

```text
| 6. ‘Ballot’ button has to be pressed for enabling a voter to record his / her vote. |
```

- Repository notes: Section Title: i. Against each candidate’s name and symbol, there is a blue button, the access; Topic: Hardware Description; Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-073

- Evidence ID: `EV-MISC-02-073`
- Source ID: `MISC-02`
- Page Number: 27
- Exact extracted text:

```text
| 5. Place the ballot paper in the space provided for the purpose on the upper side of the
top cover. Align the ballot paper properly so that each candidate’s name and his /
her symbol are in line with the corresponding candidate’s lamp and button. After
ensuring this alignment, close and press fit the ballot paper screen to secure the
ballot paper firmly underneath that screen (Fig. 17).
```

- Repository notes: Section Title: | FIXING OF BALLOT PAPER :; Topic: Hardware Description; Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-081

- Evidence ID: `EV-MISC-02-081`
- Source ID: `MISC-02`
- Page Number: 29
- Exact extracted text:

```text
pressing the ‘Total’ button. The display sequence shows HIGH / MEDIUM / LOW
state of the battery.
```

- Repository notes: Section Title: (b) Setting the number of contesting candidates,; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-103

- Evidence ID: `EV-MISC-02-103`
- Source ID: `MISC-02`
- Page Number: 37
- Exact extracted text:

```text
VWOTES - SY
CANDIDATE -&@!
VOTES -&
```

- Repository notes: Section Title: Page 37; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-104

- Evidence ID: `EV-MISC-02-104`
- Source ID: `MISC-02`
- Page Number: 38
- Exact extracted text:

```text
CANDIDATE -a2
FOTES-6
CANDIDATE -8S
POTES ~b
|
CANDIDATE-84
|
PUTES -& .
CANTIDATE -S
VOTES -&
CANDIDATE -6
FOTES -&
CANDIDATE -a 7
VOTES -&
```

- Repository notes: Section Title: CANDIDATE -a2; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-108

- Evidence ID: `EV-MISC-02-108`
- Source ID: `MISC-02`
- Page Number: 39
- Exact extracted text:

```text
| the door of the inner compartment. In order that the seal is firmly
```

- Repository notes: Section Title: (i) This seal has been printed specially by the Election Commission of; Topic: Procedural Safeguard / Chain of Custody; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-132

- Evidence ID: `EV-MISC-02-132`
- Source ID: `MISC-02`
- Page Number: 46
- Exact extracted text:

```text
TOTAL SB .
: Cathy carcass rat
PLY GAa-al—-a i Indicates the number of
Trareco [ra votes polled on the date dis-
oo AL 57 played
St. NO-HaEIS
CANILIDATES
|
```

- Repository notes: Section Title: Page 46; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-133

- Evidence ID: `EV-MISC-02-133`
- Source ID: `MISC-02`
- Page Number: 47
- Exact extracted text:

```text
| - 40 -
TOTAL POLLED
VOTES —- 2H
CANDIDATE -:
VOTES — 13
CANDIDATE -ag
VOTES —- 19
| END
|
(This is only an example)
NOTE : ‘Print’ button is to be used for ascertaining the result of the poll by
printing
7. If required, ‘Result’ button can be pressed any number of times to enable the Returning
Officer, the candidates and / or their agents to note down the above result. On pressing
```

- Repository notes: Section Title: the ‘Result’ button for the first time the display sequence starts with ‘COMPUTING; Topic: Hardware Description; Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-144

- Evidence ID: `EV-MISC-02-144`
- Source ID: `MISC-02`
- Page Number: 49
- Exact extracted text:

```text
1. Press the ‘Total’ button and ensure that the total number of votes polled is zero.
```

- Repository notes: Section Title: 1. Press the ‘Total’ button and ensure that the total number of votes polled is zero.; Topic: Hardware Description; Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-146

- Evidence ID: `EV-MISC-02-146`
- Source ID: `MISC-02`
- Page Number: 49
- Exact extracted text:

```text
5. Allow the voter concerned for recording his / her vote. Wait for the red ‘Busy’
lamp and the ‘beep’ sound to go OFF. Confirm the recording of the voter’s poll
by pressing the ‘Total’ button after completion of first or second voter’s casting
of vote.
```

- Repository notes: Section Title: 1. Press the ‘Total’ button and ensure that the total number of votes polled is zero.; Topic: Hardware Description; Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-147

- Evidence ID: `EV-MISC-02-147`
- Source ID: `MISC-02`
- Page Number: 49
- Exact extracted text:

```text
4. Repeat step no. 2 for second voter and so on until end of poll. Ensure that at
intervals the total number of votes polled is tallying with actual voters allowed to
record their votes.
```

- Repository notes: Section Title: 1. Press the ‘Total’ button and ensure that the total number of votes polled is zero.; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-148

- Evidence ID: `EV-MISC-02-148`
- Source ID: `MISC-02`
- Page Number: 49
- Exact extracted text:

```text
| 5. Do not open ‘Close’ button flap during polling.
‘
```

- Repository notes: Section Title: 1. Press the ‘Total’ button and ensure that the total number of votes polled is zero.; Topic: Hardware Description; Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-152

- Evidence ID: `EV-MISC-02-152`
- Source ID: `MISC-02`
- Page Number: 51
- Exact extracted text:

```text
H
j oii
j
| eee
Sl. Nature of Defect Reasons Remedy
| Nos.
| Sh
| 5. Display showing ‘INVALID’ The button pressed is Press the button in proper
and a beep sound is not in proper sequence sequence only.
heard. of operation.
a) When ‘Cand. Set’ ‘Ballot’ or ‘Close’ button EVM accepts ‘Cand. Set’ button
button is pressed. was already pressed. only when it is cleared. Hence,
| press clear the EVM before
pressing “Cand. Set’ button.
```

- Repository notes: Section Title: | b) When ‘Clear’ button is Result of the previous EVM accepts ‘Clear’ button; Topic: Hardware Description; Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-154

- Evidence ID: `EV-MISC-02-154`
- Source ID: `MISC-02`
- Page Number: 51
- Exact extracted text:

```text
Ds Display is flashing ‘SET The EVM is waiting for Press the last unmasked candi-
```

- Repository notes: Section Title: | b) When ‘Clear’ button is Result of the previous EVM accepts ‘Clear’ button; Topic: Official Technical / Procedural Claim; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-163

- Evidence ID: `EV-MISC-02-163`
- Source ID: `MISC-02`
- Page Number: 54
- Exact extracted text:

```text
me ee
(b) The individual cells of the batteries should be disposed with regular trash
after removing from the plastic box. Large quantities of batteries should
be disposed off at a secure landfill in accordance with State and Local
: regulations. The plastic box can be scrapped and recycled for other
purposes.
2m im EMERGENCY EXIT 2m
(Typ.)
E fos eel
N
a) ee et fd Co
— 5
a
| | 2
```

- Repository notes: Section Title: Page 54; Topic: Official Technical / Procedural Claim; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-02-168

- Evidence ID: `EV-MISC-02-168`
- Source ID: `MISC-02`
- Page Number: 58
- Exact extracted text:

```text
P ;
; i
"g
:
eS ee | |
: yor < »: & SS a nica HW
- \ , & eo? aes Z oe > |
| ‘, ' : ~~ So \o & a
| , % i . - yo? Mane . ee — > “i j
a oe
| . a << ee \e Fe |
| bu i oe ae Se ee a ss
| a SN Oe * 3° Se aN q
| we oo? x. GP te “4 ae
```

- Repository notes: Section Title: Page 58; Topic: Official Technical / Procedural Claim; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-001

- Evidence ID: `EV-MISC-03-001`
- Source ID: `MISC-03`
- Page Number: 1
- Exact extracted text:

```text
_
l By ¥ Meresseiss | : ty iiss Is
i i Stes RA 1 UA alba ea) 5 HH Hh ‘ i
te ee : oe
ELECTRONIC VO mesa
MACHINE (EVM)
He ee SO pe Sa eae is oi wee SS <-> piesa piesaeet tai Eee Sue ELEM peepee seuaue
ae . @ LEAN pasa ae cS eS ee
(Gaara Ai Laas: Bits Ete Rpe pes iets BETESHEL EH] i= ay
Pi aie war Heep ee, Ve > een Foe
Wi ssieysscraedietesy se Hiteron, SeeRHh, * SRE Huge Et es er yespesety
```

- Repository notes: Section Title: Page 1; Topic: Hardware Description; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-013

- Evidence ID: `EV-MISC-03-013`
- Source ID: `MISC-03`
- Page Number: 9
- Exact extracted text:

```text
Fld. 1 - BU and CU carying cases (Closed condition)
```

- Repository notes: Section Title: - Print : The result of poll data can be printed, if required.; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-040

- Evidence ID: `EV-MISC-03-040`
- Source ID: `MISC-03`
- Page Number: 21
- Exact extracted text:

```text
| If the Battery status is low, the following message is displayed.
BATRY LOW
|
```

- Repository notes: Section Title: Page 21; Topic: Hardware Description; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-041

- Evidence ID: `EV-MISC-03-041`
- Source ID: `MISC-03`
- Page Number: 22
- Exact extracted text:

```text
-15-
If the battery status is marginal, the following message is displayed.
AATRY MARS
26 PERCENT
If the battery status is below marginal, then the following message is displayed.
CHANGE
BAT TERY
On unit discovery, the CU flashes the following message.
JISCOVERING
UNTTS
After discovering units, the CU displays the following message :
JISCOVERED
AU! BUG
```

- Repository notes: Section Title: Page 22; Topic: Hardware Description; Manufacturing / Firmware; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-042

- Evidence ID: `EV-MISC-03-042`
- Source ID: `MISC-03`
- Page Number: 22
- Exact extracted text:

```text
TESTING
On authentication of BU, the CU displays the following message :
| BUG! GN! |
OK
```

- Repository notes: Section Title: Page 22; Topic: Testing / Preparation; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-043

- Evidence ID: `EV-MISC-03-043`
- Source ID: `MISC-03`
- Page Number: 22
- Exact extracted text:

```text
If authentication failed, then the following message is displayed (BLINK MESSAGE on
any key press on CU same message is flashed) :
```

- Repository notes: Section Title: Page 22; Topic: Official Technical / Procedural Claim; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-058

- Evidence ID: `EV-MISC-03-058`
- Source ID: `MISC-03`
- Page Number: 32
- Exact extracted text:

```text
Battery status of the system :
If the battery status is high, the CU displays the following message :
BATRY HIGH
8S PERCENT
if the battery status is medium, the CU displays the following message :
BATRY MEDIUM
Ta PERCENT
If the battery status is low, the CU displays the following message :
HFATRY LOW
YS PERCENT
```

- Repository notes: Section Title: Page 32; Topic: Hardware Description; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-064

- Evidence ID: `EV-MISC-03-064`
- Source ID: `MISC-03`
- Page Number: 35
- Exact extracted text:

```text
(d) A ‘beep’ of 4 seconds when a button is pressed out of sequence. ;
```

- Repository notes: Section Title: Page 35; Topic: Hardware Description; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-065

- Evidence ID: `EV-MISC-03-065`
- Source ID: `MISC-03`
- Page Number: 35
- Exact extracted text:

```text
(e) A ‘beep’ of 14 seconds when the voting data is being cleared.
```

- Repository notes: Section Title: Page 35; Topic: Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-082

- Evidence ID: `EV-MISC-03-082`
- Source ID: `MISC-03`
- Page Number: 40
- Exact extracted text:

```text
5. ‘Place the ballot paper in the space provided for the purpose on the upper side of the top
cover. Align the ballot paper properly so that each candidate’s name and his / her
symbol are in line with the corresponding candidate's lamp and button. After ensuring
this alignment, close and press fit the ballot paper screen to secure the ballot paper
firmly underneath that screen (Fig. 17).
```

- Repository notes: Section Title: 5. ‘Place the ballot paper in the space provided for the purpose on the upper side of the top; Topic: Hardware Description; Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-096

- Evidence ID: `EV-MISC-03-096`
- Source ID: `MISC-03`
- Page Number: 46
- Exact extracted text:

```text
DISCOVERING
UNZTTS
After discovering units, the CU displays the following message.
JLISCOVERETD
BUG
During authentication with the BU, the CU flashes the following message.
BUG! GN:
| TESTING :
|
```

- Repository notes: Section Title: Page 46; Topic: Hardware Description; Testing / Preparation; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-150

- Evidence ID: `EV-MISC-03-150`
- Source ID: `MISC-03`
- Page Number: 69
- Exact extracted text:

```text
8. Switch OFF the unit by pushing the power switch in the bottom compartment to ‘OFF’
position. Close the compartment,
```

- Repository notes: Section Title: After result operation, if CLOSE key or BALLOT key or PRINT + KESULT key or PRINT +; Topic: Hardware Description; Vote Recording / Counting; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-157

- Evidence ID: `EV-MISC-03-157`
- Source ID: `MISC-03`
- Page Number: 70
- Exact extracted text:

```text
l. Take out the BU from its carrying case. 1. Take out the CU from its carrying
case.
```

- Repository notes: Section Title: 2. Insert the ballot paper properly under Ballot 2. Install new Battery (power pack).; Topic: Official Technical / Procedural Claim; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-159

- Evidence ID: `EV-MISC-03-159`
- Source ID: `MISC-03`
- Page Number: 70
- Exact extracted text:

```text
7. Putthe BU in carrying case. 7. Press the ‘Total’ button and check
if the time and date are displayed
correctly. The ‘CLOCK ERROR
indicates failure of the Real Time
Clock (RTC).
```

- Repository notes: Section Title: 2. Insert the ballot paper properly under Ballot 2. Install new Battery (power pack).; Topic: Hardware Description; Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-164

- Evidence ID: `EV-MISC-03-164`
- Source ID: `MISC-03`
- Page Number: 71
- Exact extracted text:

```text
5. Allow the voter concerned for recording his / her vote. Wait for the red ‘Busy’ lamp
and the ‘beep’ sound to go OFF. Confirm the recording of the voter’s poll by
pressing the ‘Total’ button after completion of first or second voter's casting of
vote.
4. Repeat step no. 2 for second voter and so on until end of poll. Ensure that at
intervals the total number of votes polled is tallying with actual voters allowed to
record their votes.
5. Denot open ‘Close’ button flap during polling.
```

- Repository notes: Section Title: Page 71; Topic: Hardware Description; Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-168

- Evidence ID: `EV-MISC-03-168`
- Source ID: `MISC-03`
- Page Number: 73
- Exact extracted text:

```text
3; Display shows ‘IN!’AL TIP The button pressed is Press the button in proper
and a beep sound is notin proper sequence sequence only.
heard. of operation.
```

- Repository notes: Section Title: a) When ‘Cand. Set’ ‘Ballot’ or ‘Close’ button EVM accepts ‘Cand. Set’ button; Topic: Hardware Description; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-169

- Evidence ID: `EV-MISC-03-169`
- Source ID: `MISC-03`
- Page Number: 73
- Exact extracted text:

```text
a) When ‘Cand. Set’ ‘Ballot’ or ‘Close’ button EVM accepts ‘Cand. Set’ button
button is pressed. was already pressed. only when it is cleared. Hence,
press clear the EVM before
pressing ‘Cand. Set’ button. ;
b) When ‘Clear’ buttonis Result of the previous EVM accepts ‘Clear’ button
pressed. poll is not seen. only when the result of the
previous poll is seen, at least
once. Hence, press the ‘Result’
button.
c) When ‘Ballot’ buttonis ‘Close’ buttonis pressed This button will become
pressed. to close the poll and effective only when the
hence no further polling previous result is seen and
is possible. the EVM is cleared.
d) When ‘Resuit’ button The polling is not closed Close the poll by pressing the
```

- Repository notes: Section Title: a) When ‘Cand. Set’ ‘Ballot’ or ‘Close’ button EVM accepts ‘Cand. Set’ button; Topic: Hardware Description; Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-170

- Evidence ID: `EV-MISC-03-170`
- Source ID: `MISC-03`
- Page Number: 73
- Exact extracted text:

```text
is pressed. by pressing the ‘Close’ ‘Close’ button before pressing
button. ‘Result’, |
```

- Repository notes: Section Title: a) When ‘Cand. Set’ ‘Ballot’ or ‘Close’ button EVM accepts ‘Cand. Set’ button; Topic: Hardware Description; Vote Recording / Counting; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-172

- Evidence ID: `EV-MISC-03-172`
- Source ID: `MISC-03`
- Page Number: 73
- Exact extracted text:

```text
5. Display is flashing ‘SE 7 The EVM is waiting for Press the last unmasked
CANIIDATE- - -? the candidate’s button candidate’s button on the
```

- Repository notes: Section Title: a) When ‘Cand. Set’ ‘Ballot’ or ‘Close’ button EVM accepts ‘Cand. Set’ button; Topic: Hardware Description; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-178

- Evidence ID: `EV-MISC-03-178`
- Source ID: `MISC-03`
- Page Number: 74
- Exact extracted text:

```text
E. DOS AND DON’TS
Dos
1. Read the manual carefully before operating the EVM.
```

- Repository notes: Section Title: the ‘Ballot’ Button.; Topic: Official Technical / Procedural Claim; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-179

- Evidence ID: `EV-MISC-03-179`
- Source ID: `MISC-03`
- Page Number: 74
- Exact extracted text:

```text
4, Use the battery (power pack) specially supplied by Election Commission of India
(ECI).
```

- Repository notes: Section Title: the ‘Ballot’ Button.; Topic: Hardware Description; Related Findings: HWA-001; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

### EV-MISC-03-187

- Evidence ID: `EV-MISC-03-187`
- Source ID: `MISC-03`
- Page Number: 76
- Exact extracted text:

```text
(b) The individual cells of the batteries must be disposed with regular trash after removing
from the plastic box. Large quantities of batteries should be disposed off ata
secure landfill in accordance with State and Local regulations. The plastic box can
be scrapped and recycled for other purposes.
```

- Repository notes: Section Title: (a) After useful life, EVM must be handed over to disposal agencies {approved by the; Topic: Official Technical / Procedural Claim; Related Findings: TODO; Confidence: Medium; Notes: OCR-derived from scanned PDF page; verify visually before final quotation use.

## Source Inventory

### ECI-01

- Source ID: `ECI-01`
- Repository filename: `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Reference identifier: `ECI-01`
- Reference row: | ECI-01 | Manual on Electronic Voting Machine and VVPAT | `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf` | ECI, inferred from filename | TODO | TODO | Metadata not yet verified. |

### MISC-01

- Source ID: `MISC-01`
- Repository filename: `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Reference identifier: `MISC-01`
- Reference row: | MISC-01 | Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail | `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

### MISC-02

- Source ID: `MISC-02`
- Repository filename: `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf`
- Reference identifier: `MISC-02`
- Reference row: | MISC-02 | Electronic Voting Machine Mk IV Instruction Manual | `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

### MISC-03

- Source ID: `MISC-03`
- Repository filename: `sources/official/EVM Multipost.pdf`
- Reference identifier: `MISC-03`
- Reference row: | MISC-03 | EVM Multipost | `sources/official/EVM Multipost.pdf` | TODO | TODO | TODO | Official-source folder, but issuing body is not inferred from filename alone. |

## Relevant Source Extracts

- Official evidence excerpts already present in the repository are included above under `Official Evidence`.
- No separate repository source-excerpt file was identified for this claim.
- Original source reference: `ECI-01` -> `sources/official/Manual on Electronic Voting Machine and VVPAT - ECI.pdf`
- Original source reference: `MISC-01` -> `sources/official/Election Electronic Voting Machine and Voter Verifiable Paper Audit Trail.pdf`
- Original source reference: `MISC-02` -> `sources/official/Electronic Voting Machine Mk IV Instruction Manual.pdf`
- Original source reference: `MISC-03` -> `sources/official/EVM Multipost.pdf`

## Cross References

Related claims:

- None explicitly identified in repository metadata.

Related findings:

- `HWA-001`
- `MEM-001`

Related trust assumptions:

- None explicitly identified in repository metadata.

Related appendices:

- None explicitly identified in repository metadata.

Related report sections:

- Volume I: Assessment Basis (line 129)
- Volume II: System Architecture and Trust Model (line 329)

## Repository Validation

Missing evidence:

- None.

Missing source IDs:

- None.

Missing report sections:

- None.

Placeholder references:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

OCR verification flags:

- `EV-MISC-02-001`
- `EV-MISC-02-002`
- `EV-MISC-02-016`
- `EV-MISC-02-038`
- `EV-MISC-02-043`
- `EV-MISC-02-044`
- `EV-MISC-02-045`
- `EV-MISC-02-046`
- `EV-MISC-02-047`
- `EV-MISC-02-056`
- `EV-MISC-02-059`
- `EV-MISC-02-060`
- `EV-MISC-02-062`
- `EV-MISC-02-073`
- `EV-MISC-02-081`
- `EV-MISC-02-103`
- `EV-MISC-02-104`
- `EV-MISC-02-108`
- `EV-MISC-02-132`
- `EV-MISC-02-133`
- `EV-MISC-02-144`
- `EV-MISC-02-146`
- `EV-MISC-02-147`
- `EV-MISC-02-148`
- `EV-MISC-02-152`
- `EV-MISC-02-154`
- `EV-MISC-02-163`
- `EV-MISC-02-168`
- `EV-MISC-03-001`
- `EV-MISC-03-013`
- `EV-MISC-03-040`
- `EV-MISC-03-041`
- `EV-MISC-03-042`
- `EV-MISC-03-043`
- `EV-MISC-03-058`
- `EV-MISC-03-064`
- `EV-MISC-03-065`
- `EV-MISC-03-082`
- `EV-MISC-03-096`
- `EV-MISC-03-150`
- `EV-MISC-03-157`
- `EV-MISC-03-159`
- `EV-MISC-03-164`
- `EV-MISC-03-168`
- `EV-MISC-03-169`
- `EV-MISC-03-170`
- `EV-MISC-03-172`
- `EV-MISC-03-178`
- `EV-MISC-03-179`
- `EV-MISC-03-187`

TODO markers:

- `ECI-01`
- `EV-ECI-01-130`
- `EV-ECI-01-383`
- `EV-MISC-01-056`
- `EV-MISC-02-016`
- `EV-MISC-02-043`
- `EV-MISC-02-056`
- `EV-MISC-02-059`
- `EV-MISC-02-060`
- `EV-MISC-02-062`
- `EV-MISC-02-073`
- `EV-MISC-02-103`
- `EV-MISC-02-104`
- `EV-MISC-02-132`
- `EV-MISC-02-133`
- `EV-MISC-02-144`
- `EV-MISC-02-146`
- `EV-MISC-02-147`
- `EV-MISC-02-148`
- `EV-MISC-02-152`
- `EV-MISC-02-154`
- `EV-MISC-02-163`
- `EV-MISC-02-168`
- `EV-MISC-03-013`
- `EV-MISC-03-042`
- `EV-MISC-03-043`
- `EV-MISC-03-064`
- `EV-MISC-03-065`
- `EV-MISC-03-082`
- `EV-MISC-03-157`
- `EV-MISC-03-159`
- `EV-MISC-03-164`
- `EV-MISC-03-168`
- `EV-MISC-03-169`
- `EV-MISC-03-170`
- `EV-MISC-03-172`
- `EV-MISC-03-178`
- `EV-MISC-03-187`
- `MISC-01`
- `MISC-02`
- `MISC-03`

## Reviewer Workspace

### Official Evidence Summary

The linked official evidence entries document the claim recorded for `CLM-033`.

- Official claim: Official material contains other procedural, introductory, or contextual EVM/VVPAT statements not consolidated under a more specific claim.
- Evidence IDs: `EV-ECI-01-130`, `EV-ECI-01-131`, `EV-ECI-01-256`, `EV-ECI-01-383`, `EV-MISC-01-011`, `EV-MISC-01-012`, `EV-MISC-01-054`, `EV-MISC-01-056`, `EV-MISC-01-143`, `EV-MISC-02-001`, `EV-MISC-02-002`, `EV-MISC-02-016`, `EV-MISC-02-038`, `EV-MISC-02-043`, `EV-MISC-02-044`, `EV-MISC-02-045`, `EV-MISC-02-046`, `EV-MISC-02-047`, `EV-MISC-02-056`, `EV-MISC-02-059`, `EV-MISC-02-060`, `EV-MISC-02-062`, `EV-MISC-02-073`, `EV-MISC-02-081`, `EV-MISC-02-103`, `EV-MISC-02-104`, `EV-MISC-02-108`, `EV-MISC-02-132`, `EV-MISC-02-133`, `EV-MISC-02-144`, `EV-MISC-02-146`, `EV-MISC-02-147`, `EV-MISC-02-148`, `EV-MISC-02-152`, `EV-MISC-02-154`, `EV-MISC-02-163`, `EV-MISC-02-168`, `EV-MISC-03-001`, `EV-MISC-03-013`, `EV-MISC-03-040`, `EV-MISC-03-041`, `EV-MISC-03-042`, `EV-MISC-03-043`, `EV-MISC-03-058`, `EV-MISC-03-064`, `EV-MISC-03-065`, `EV-MISC-03-082`, `EV-MISC-03-096`, `EV-MISC-03-150`, `EV-MISC-03-157`, `EV-MISC-03-159`, `EV-MISC-03-164`, `EV-MISC-03-168`, `EV-MISC-03-169`, `EV-MISC-03-170`, `EV-MISC-03-172`, `EV-MISC-03-178`, `EV-MISC-03-179`, `EV-MISC-03-187`
- Source IDs: `ECI-01`, `MISC-01`, `MISC-02`, `MISC-03`
- Volumes referenced: Volume I, Volume II

### Independent Technical Evidence

No independent technical evidence is integrated in this compact reviewer section for this claim. The evaluation is limited to the cited repository evidence and the completed reviewer finding supplied for integration.

### Technical Analysis

The claim is treated as an evidence-inventory and repository-coverage statement, not as a single substantive technical proposition.

### Assurance Assessment

Supported as an evidence-inventory statement with editorial restructuring recommended, within the stated claim scope. The assurance distinction remains limited: the repository records official documentation and procedural descriptions, but this integration does not independently verify implementation effectiveness, deployment completeness, operational compliance, or resistance to all tampering scenarios.

### Evidence Gaps

No claim-specific evidence gaps were supplied for this compact evaluation beyond the repository validation flags already present in this package, including placeholder references, OCR verification flags, and TODO markers where listed.

### Auditor Questions

No claim-specific auditor questions were supplied for this compact evaluation.

### Preliminary Finding

**Status: Supported as an evidence-inventory statement with editorial restructuring recommended.**

**Rationale:** The cited official evidence supports the repository function of this claim as a residual evidence-inventory grouping for procedural, introductory, or contextual EVM/VVPAT statements not yet consolidated under more specific claims. This finding does not evaluate the technical correctness of each underlying statement and should not be read as a substantive assurance conclusion about the EVM system.

### References

Repository references used by this review package:

- `ECI-01`
- `MISC-01`
- `MISC-02`
- `MISC-03`

Supporting evidence entries:

- `EV-ECI-01-130`
- `EV-ECI-01-131`
- `EV-ECI-01-256`
- `EV-ECI-01-383`
- `EV-MISC-01-011`
- `EV-MISC-01-012`
- `EV-MISC-01-054`
- `EV-MISC-01-056`
- `EV-MISC-01-143`
- `EV-MISC-02-001`
- `EV-MISC-02-002`
- `EV-MISC-02-016`
- `EV-MISC-02-038`
- `EV-MISC-02-043`
- `EV-MISC-02-044`
- `EV-MISC-02-045`
- `EV-MISC-02-046`
- `EV-MISC-02-047`
- `EV-MISC-02-056`
- `EV-MISC-02-059`
- `EV-MISC-02-060`
- `EV-MISC-02-062`
- `EV-MISC-02-073`
- `EV-MISC-02-081`
- `EV-MISC-02-103`
- `EV-MISC-02-104`
- `EV-MISC-02-108`
- `EV-MISC-02-132`
- `EV-MISC-02-133`
- `EV-MISC-02-144`
- `EV-MISC-02-146`
- `EV-MISC-02-147`
- `EV-MISC-02-148`
- `EV-MISC-02-152`
- `EV-MISC-02-154`
- `EV-MISC-02-163`
- `EV-MISC-02-168`
- `EV-MISC-03-001`
- `EV-MISC-03-013`
- `EV-MISC-03-040`
- `EV-MISC-03-041`
- `EV-MISC-03-042`
- `EV-MISC-03-043`
- `EV-MISC-03-058`
- `EV-MISC-03-064`
- `EV-MISC-03-065`
- `EV-MISC-03-082`
- `EV-MISC-03-096`
- `EV-MISC-03-150`
- `EV-MISC-03-157`
- `EV-MISC-03-159`
- `EV-MISC-03-164`
- `EV-MISC-03-168`
- `EV-MISC-03-169`
- `EV-MISC-03-170`
- `EV-MISC-03-172`
- `EV-MISC-03-178`
- `EV-MISC-03-179`
- `EV-MISC-03-187`

Related report volumes: Volume I, Volume II

Related findings recorded in repository metadata: `HWA-001`, `MEM-001`

Related trust assumptions recorded in repository metadata: None identified in repository metadata.

### Editorial Notes

CLM-033 is preserved as requested. Future editorial restructuring should split this residual evidence-inventory claim into more specific claims where the repository needs substantive technical evaluation. No restructuring was performed in this integration pass.
