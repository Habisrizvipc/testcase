# testcase
SECTION 1 — THE CLINICAL TRIAL PROTOCOL
Slides 1–5SLIDE 1 — What is a Clinical Trial Protocol?Context for the speaker:

A clinical trial protocol is the foundational document of any clinical trial. It exists before the trial starts and governs everything that happens throughout. The word "protocol" comes from the Greek word for the first sheet glued to a manuscript — the document that defines everything that follows. In clinical research, it carries exactly that meaning. Under ICH E6(R3), the protocol is not optional — it is a legally required document that must be submitted to and approved by regulators and an independent ethics committee before a single patient can be enrolled. Without it, a trial cannot begin.The protocol is also a controlled document. Every version is numbered and archived. Changes to it can only be made through a formal process called a protocol amendment, which itself requires regulatory approval. This version-control discipline exists because the protocol is the reference point against which the entire trial is judged at the end — by the sponsor, by regulators, and in court if needed.Put on the slide:
"A document that describes the objective(s), design, methodology, statistical considerations, and organisation of a trial."

— ICH E6(R3) Section 6

The protocol is the master governing document of a clinical trial — the single source of truth from first patient in to final submission
It is a mandatory regulatory requirement under ICH E6(R3) Good Clinical Practice — no trial can begin without an approved protocol
Submitted as part of the Investigational New Drug (IND) application, Clinical Trial Authorisation (CTA), and ultimately the NDA/BLA/MAA at submission
A controlled, versioned document — every change must go through a formal amendment process requiring regulatory and ethics committee approval
Governs all parties involved: the sponsor, investigators, site staff, ethics committees, and regulators
For the statistical programmer: the protocol is not written by you, but everything you build must trace back to it
SLIDE 2 — What Does a Protocol Contain?Context for the speaker:

The protocol is structured so that anyone who picks it up — a clinician at a trial site, a regulatory reviewer, or a statistical programmer — can find what they need. ICH E6(R3) Section 6 specifies what must be in a protocol, and while sponsors can organise the content slightly differently, the core elements are consistent across all trials. The protocol moves from context and justification, through the scientific design, to the operational details and analytical approach.Understanding what each section contains matters deeply to a programmer because almost every programming decision links back to a specific protocol section. A population flag comes from the eligibility criteria. A visit window comes from the schedule of assessments. An analysis model comes from the statistical methods section. Knowing which section to go back to when a question arises is a core skill.Put on the slide:The eight essential sections of a clinical trial protocol:
General Information — full study title, protocol number, trial phase (I/II/III/IV), sponsor name and address, coordinating investigator, and list of all participating sites and investigators
Background and Rationale — the disease or condition being studied, summary of existing preclinical and clinical data, unmet medical need, and the scientific justification for the trial design and dose selection
Objectives and Endpoints — the primary objective and primary endpoint; secondary objectives and endpoints; exploratory objectives; exact definition of each endpoint including what is measured, when, and on what scale
Trial Design — the type of study (parallel group, crossover, factorial), number of arms, use of randomisation, blinding (open, single-blind, double-blind), allocation ratio, and the nature of the comparator (placebo, active, dose-response)
Subject Population — full list of inclusion criteria; full list of exclusion criteria; the planned sample size and the statistical justification for it; subject withdrawal and discontinuation criteria
Treatment and Intervention — investigational product name, dose, formulation, route of administration, and dosing schedule; rules on dose modifications; handling of concomitant and prohibited medications; overdose and rescue procedures
Statistical Considerations — the statistical hypotheses (superiority, non-inferiority, or equivalence); the primary analysis model; the analysis populations and how subjects are assigned to each; the multiple testing strategy; a brief description of how missing data will be handled — detailed methods are in the SAP
Safety Monitoring — definitions of adverse events (AEs) and serious adverse events (SAEs) per ICH E6(R3); severity grading system (e.g., CTCAE version); causality assessment criteria; reporting timelines and responsibilities; Data Safety Monitoring Board (DSMB) or Data Monitoring Committee (DMC) charter reference; stopping rules
SLIDE 3 — Key Protocol Definitions Every Programmer Must KnowContext for the speaker:

Before working with a protocol, a programmer needs to be fluent in the exact regulatory definitions of the terms it uses. These are not informal descriptions — they are legally precise, and using them differently from how the protocol defines them is a programming error. The definitions below come directly from ICH E6(R3) and are the same definitions used by regulators when they review your SDTM and ADaM datasets.Put on the slide:From ICH E6(R3) — definitions that directly drive programming decisions:
Adverse Event (AE): "Any untoward medical occurrence in a patient or clinical investigation subject administered a pharmaceutical product and which does not necessarily have a causal relationship with this treatment." — the word "any" means all events must be captured in the AE domain, regardless of whether the investigator thinks the drug caused it
Serious Adverse Event (SAE): An AE that results in death, is life-threatening, requires hospitalisation or prolongs existing hospitalisation, results in persistent or significant disability, is a congenital anomaly, or is otherwise medically important — the protocol's exact SAE criteria define which AE records get AESER = 'Y'
Protocol Deviation: "A departure from the procedures required by the protocol." — deviations that affect eligibility determine inclusion in the per-protocol population
Analysis Population: The defined group of subjects used for a specific analysis — the protocol specifies the populations (ITT, safety, per-protocol) and the SAP specifies the exact derivation rules
Informed Consent: The process by which a subject voluntarily confirms willingness to participate — the date of informed consent is the start of the subject's trial timeline and the anchor for the DM domain start date (RFSTDTC in context of screening)
Randomisation: The process of assigning trial subjects to treatment or control groups using an element of chance — the randomisation method, block size, and stratification factors in the protocol directly define the randomisation dataset and the stratification variables in the subject-level dataset
Blinding / Masking: "A procedure in which one or more parties to the trial are kept unaware of the treatment assignment(s)." — the blinding method determines how unblinding events are captured in the dataset and flagged as protocol deviations
SLIDE 4 — Who Creates the Protocol and What Is the Programmer's Role?Context for the speaker:

The protocol is a collaborative document, but it has a clear owner. Under ICH E6(R3), the sponsor is ultimately accountable for the protocol — for its scientific content, its regulatory compliance, and its implementation at every trial site. In practice, authoring is shared across a multidisciplinary team. Each contributor brings a different expertise, and the programmer's job is to understand the contributions of all of them, because every contributor's section feeds into the programmer's work in some way.A statistical programmer is conspicuously absent from the list of protocol authors — and intentionally so. The programmer's role begins after the protocol is approved. But the quality of the programmer's understanding of the protocol is a major determinant of the quality of the outputs. A programmer who has not read the protocol carefully will make assumptions; assumptions become errors; errors become regulatory findings.Put on the slide: RoleContribution to ProtocolICH ReferenceSponsor / CROOwns the protocol; accountable for design, compliance, and implementationICH E6(R3) Section 5 Medical / Clinical TeamDefines objectives, endpoints, eligibility criteria, dose selection, and safety monitoring planICH E6(R3) Section 6BiostatisticianAuthors the statistical considerations section — hypotheses, sample size, populations, multiplicity strategyICH E9Regulatory AffairsEnsures the protocol meets requirements for each regulatory jurisdiction (FDA, EMA, PMDA)ICH E6(R3)Principal InvestigatorReviews and signs the protocol; accountable for implementation at the siteICH E6(R3) Section 4.5IRB / IECIndependent review for subject protection; must approve before enrolment beginsICH E6(R3) Section 3Statistical ProgrammerNot an author — a critical downstream consumer. All programming must trace back to the protocol.—Key point for programmers:

Your accountability starts when the protocol is approved, not when it is written
Every gap you fill with an assumption that is not in the protocol is a potential audit finding
When a protocol section is ambiguous, the correct action is a formal clarification request — not a silent decision
SLIDE 5 — Protocol Amendments and Their ImpactContext for the speaker:

Protocols are rarely static. As a trial progresses, new information emerges — from safety monitoring, from interim analyses, from operational experience at sites, or from external sources such as newly published studies or new regulatory guidance. When this information changes what the trial needs to do, the protocol must be formally updated through an amendment.There are two types of amendments: substantial amendments, which change the scientific design, eligibility, or safety monitoring in a way that requires regulatory and ethics committee re-approval before implementation; and non-substantial amendments, which are minor clarifications or administrative updates that do not change the scientific or safety aspects of the trial. Both types must be documented. For the statistical programmer, even a non-substantial amendment may have downstream effects if it clarifies something that was previously ambiguous.Put on the slide:Definition — ICH E6(R3) Section 6.4:

"A written description of a change(s) to or formal clarification of a protocol."
Why amendments happen:

New safety signals identified during interim analysis or from external post-market data
Sample size re-estimation — blinded or unblinded, based on observed variability or event rates
Eligibility criteria change — widening to improve recruitment or narrowing based on safety findings
Endpoint modification or addition — primary or secondary endpoint changed or a new endpoint added
Dose adjustment — based on emerging pharmacokinetic or pharmacodynamic data
Operational reasons — recruitment challenges, site additions, supply chain issues
Types of amendments:

Substantial: Changes to scientific design, eligibility, safety, or statistical hypotheses — requires regulatory authority and IRB/IEC re-approval before implementation
Non-substantial: Administrative changes, typographical corrections, clarifications — documented but may not require re-approval before implementation
Downstream impact on the programmer:

Every amendment must be assessed for its impact on SDTM, ADaM, and TFL deliverables
Protocol v2.0 triggers SAP v2.0 — both must be updated before re-programming begins
Changed eligibility criteria → re-derive analysis population flags
New endpoint → new ADaM dataset or new parameter in existing dataset
Changed visit schedule → re-run visit windowing across all datasets
All changes must be documented in the Clinical Study Report (ICH E3 requirement)
Never overwrite previous versions — maintain a complete audit trail of all amendments and their programming impact
SECTION 2 — THE STATISTICAL ANALYSIS PLAN (SAP)
Slides 6–13SLIDE 6 — What is a SAP and Why Does It Exist?Context for the speaker:

The protocol describes the statistical approach in enough detail to satisfy regulators at the design stage — but deliberately not in enough detail to allow a programmer to build the analysis directly from it. The gap between what the protocol says and what a programmer needs to build the analysis is exactly what the Statistical Analysis Plan fills. The SAP is the technical specification that turns the protocol's statistical intentions into precise, implementable instructions.The SAP exists for a regulatory reason as well as a practical one. ICH E9 requires that analyses be pre-specified — that is, defined in detail before the data is looked at in an unblinded way. The SAP is the document that records that pre-specification. By finalising and signing it before unblinding, the sponsor puts on record exactly what they committed to analysing, making it impossible to legitimately change the analysis after seeing the results. This is the cornerstone of the confirmatory trial framework.Put on the slide:Definition — ICH E9:

"A document that contains a more technical and detailed elaboration of the principal features of the analysis described in the protocol, and includes detailed procedures for executing the statistical analysis of the primary and secondary variables and other data."
Why the SAP exists:

The protocol describes statistical intent at a high level; the SAP translates that intent into exact, implementable instructions
Pre-specification is a regulatory requirement — ICH E9 requires the SAP to be finalised before unblinding so that the analysis cannot be adjusted after seeing the data
It protects the integrity of confirmatory analyses by locking down every decision before results are seen
It creates a documented, reviewable record of exactly how the analysis was planned — regulators, auditors, and independent statisticians can all verify that the analysis matched the plan
How it relates to the other key documents:

Protocol says: "The primary endpoint will be analysed using an appropriate analysis of covariance model"
SAP says: "The primary endpoint will be analysed using ANCOVA with treatment group as a factor and baseline HbA1c, age, and randomisation stratum as covariates, using the Full Analysis Set, at a two-sided alpha of 0.05"
CSR says: "The ANCOVA was performed as planned. The adjusted mean difference was −0.82% (95% CI: −1.04, −0.60; p < 0.001)"
Timing rules — ICH E9:

SAP must be finalised and signed before the trial database is locked and unblinded
Any changes after database lock and before unblinding must be clearly documented as amendments
Any changes after unblinding must be clearly labelled as post-hoc and distinguished from pre-specified analyses in the CSR
SLIDE 7 — Key Components of a SAP — Part 1: Populations and EndpointsContext for the speaker:

The most fundamental things a SAP defines are who is in each analysis and what is being measured. These two things — the analysis population and the endpoint definition — determine almost everything else. Every table in the Clinical Study Report is produced for a specific population, and every efficacy result in that table comes from a specific endpoint definition. Getting either of these wrong propagates errors throughout the entire output package.Put on the slide:Analysis Populations — the SAP's most critical section for programmers:The SAP defines each analysis population with an exact algorithm. The protocol names the populations; the SAP defines them precisely. Common populations and what the SAP must specify for each:
Full Analysis Set (FAS) / Intent-to-Treat (ITT): All randomised subjects who received at least one dose of study treatment and have at least one post-baseline assessment — exact definition varies by trial; the SAP must state it unambiguously. Flags must cover every edge case: what if a subject received treatment but had no post-baseline data?
Per-Protocol Set (PPS): Subjects who completed the trial without major protocol deviations that would affect the primary endpoint — the SAP must list which deviation types lead to PPS exclusion; this list comes from the protocol's deviation definitions
Safety Set: All subjects who received at least one dose of study treatment — typically broader than FAS because it does not require post-baseline efficacy data
Pharmacokinetic Set: Subjects with at least one evaluable PK sample — defined by the PK analysis plan, which may be a separate document
Endpoint Definitions — what the SAP must specify for each endpoint:
The exact variable being measured and the measurement scale (e.g., HbA1c in %, BCVA in ETDRS letters, PFS in months)
The primary timepoint — the exact visit or time window at which the primary endpoint is assessed
How the baseline value is defined — last non-missing value before or on the date of first dose, or the value at a specific screening visit
The derived endpoint formula — for change from baseline: CHG = post-baseline value minus baseline value; for percentage change: PCHG = (CHG / baseline) × 100
What happens if the primary timepoint value is missing — this is covered in the missing data section but must be cross-referenced here
