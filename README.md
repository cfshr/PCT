# Decentralised Tenure: Designing Programmable Cadastral Institutions for Informal Settlements

**Charlie Fisher** | PhD Candidate, Oxford Brookes University | Fellow, International Center for Community Land Trusts (ICCLT)

**Supervisor:** Prof. Susan Brownill, Emeritus Professor of Urban Planning, Oxford Brookes University

**Partner Organisation:** International Center for Community Land Trusts Inc (ICCLT), Madison, WI

**Fellowship:** Ethereum Foundation PhD Fellowship Program 2026 (RFP: Programmable Institutional Design and Verifiable Governance, RFPE2)

---

## The Problem

Approximately one billion people live in informal settlements where community land tenure exists in practice but lacks legal recognition. The state institutions empowered to record land rights are absent, hostile, or structurally incompatible with communal ownership forms. Two decades of participatory mapping tool development have produced technically mature platforms — the Social Tenure Domain Model (STDM), Cadasta, OpenStreetMap — but none bridges the gap between community-collected data and legal recognition. Data produced is treated as advocacy material, not legal evidence.

Blockchain land registry pilots from Georgia to Ghana have attempted to solve this with immutable ledgers, but systematic reviews find that only 3 of 13 reported real-life implementations, and the oracle problem — how on-chain records connect to off-chain physical reality — remains fundamentally unsolved. Every failed pilot shares a common design flaw: state-centric architecture that gives communities no control over their own data.

The singular exception is the **Cano Martin Pena Community Land Trust** in Puerto Rico, whose community-generated cadastre achieved full legal standing under Act 489 of 2004 through 700+ participatory planning meetings and a governance structure in which residents hold six of eleven board seats. This precedent has no technical successor. No existing research asks what programmable infrastructure would need to look like to make that outcome reproducible in other jurisdictions without requiring bespoke legislation each time.

---

## The Research

This project develops a theory of **programmable cadastral institutions**: land registries in which the rules governing what is immutable, what is adjustable, and who has authority to challenge a record are encoded directly into verifiable infrastructure, rather than delegated to discretionary state administration.

The core argument, grounded in credible commitment theory (Williamson, 1985), Ostrom's commons governance principles (1990), and legal pluralism, is that programmability makes three classes of constraint newly feasible:

- **Immutable:** attestation provenance — the fact that a community assembly attested to an occupancy claim on a given date cannot be retroactively altered
- **Adjustable:** community verification thresholds — the number of attestations required for a boundary to be recognised can be tuned across contexts without administrator intervention
- **Discretionary:** dispute resolution — contested claims must remain under community control and cannot be fully automated without risking injustice

This taxonomy directly addresses the institutional design challenges the RFP identifies: predictability versus flexibility, control versus neutrality, and credible commitment versus governance drift.

---

## Research Objectives

1. Develop a formal institutional design taxonomy distinguishing immutable, adjustable, and discretionary parameters in community-controlled cadastral systems, with economic and legal justification for each parameter choice

2. Identify the minimum viable trust primitives required for community-generated land evidence to achieve legal recognition, drawing on the Cano Martin Pena CLT precedent and two comparative cases

3. Design and specify a persistent state registry architecture using **W3C Verifiable Credentials applied to land governance for the first time**, filling two significant unexplored gaps in the literature: the application of verifiable credentials to cadastral data, and the connection between Self-Sovereign Identity credentials and the LADM/STDM domain model

4. Produce a comparative analysis across three cases to identify which institutional design parameters transfer across legal contexts and which require jurisdiction-specific adaptation

---

## Case Studies

### Puerto Rico: The Singular Precedent
The Cano Martin Pena CLT (Act 489 of 2004) is the only documented case where a community-generated cadastre achieved full legal recognition. Analysed here as a desk-based historical case to identify the trust primitives — data standards, participation thresholds, verification methods — that made the community-generated record legally defensible. The CLT's institutional resilience was tested when Puerto Rico Law 32 (2009) retroactively revoked land protections; the CLT successfully challenged this in federal court (*Fideicomiso De La Tierra Del Cano Martin Pena v. Fortuno*, 604 F.3d 7, 1st Cir. 2010).

### South Africa: The Primary Field Site
The Development Action Group (DAG) is the lead implementer for the ICCLT programme *Advancing Collective Ownership for Informal Settlement Upgrading in South Africa*, funded by the Lincoln Institute of Land Policy. DAG has confirmed access for co-design workshops. The South African SDI Alliance has profiled approximately 1,500 informal settlements with community enumerators, but this data has no formal legal admissibility. The **Electronic Deeds Registration Systems Act (EDRSA, Act 19 of 2019)**, which came into full operation on 1 April 2025, establishes electronic deeds as valid records but requires authorised conveyancers. Whether community-generated digital records can serve as evidence in South African land proceedings is explicitly unresolved in the literature (Nel, 2016). A specialist legal opinion on EDRSA compatibility is a core research deliverable.

### India: Scale Reference Case
The Odisha JAGA Mission (Odisha Land Rights to Slum Dwellers Act, 2017) used drone surveys across all 2,919 slums in 114 cities, granting over 125,000 inheritable and mortgageable land rights certificates. As the World Habitat Award winner (2022) and the first programme globally to use drones at this scale for tenure, JAGA tests whether the trust primitives identified in Puerto Rico hold in a non-CLT context at dramatically larger scale.

---

## Technical Architecture

The specification implements the **LADM/STDM domain model** — the leading international standard for informal tenure data — onto a **W3C Verifiable Credentials architecture**:

- Community land claims are stored in **cryptographic personal data stores** controlled by each household
- Boundary agreements between neighbours are structured as **verifiable credentials** conforming to LADM's Social Tenure Relationship model, linking parties, rights, and spatial units in a machine-readable format
- When neighbours attest to a shared boundary, that agreement is written into both parties' data stores — the map is built from the bottom up through mutual consent
- **Cryptographic hashing** provides an immutable audit trail preventing institutional tampering
- When a community seeks legal recognition, members can pool their sovereign data into a collective, verifiable record meeting the evidentiary standards identified through comparative case analysis

This directly fills two unexplored gaps identified in peer-reviewed literature: no published work applies verifiable credentials to cadastral governance, and no work connects SSI/VCs to the LADM/STDM domain model.

---

## Repository Contents

This repository will contain the following outputs as they are produced across the fellowship year (July 2026 to June 2027):

```
/framework
    immutable-adjustable-discretionary-taxonomy.md
    institutional-design-parameters.md
    comparison-with-traditional-cadastres.md

/case-studies
    puerto-rico-cano-martin-pena/
    south-africa-cape-town/
    india-odisha-jaga-mission/

/specification
    data-schemas/
    vc-identity-management/
    api-design/
    provenance-architecture/
    jurisdiction-adaptation-guide.md

/legal
    south-africa-edrsa-legal-opinion/ [to be added Q4 2026]

/outputs
    working-paper-institutional-design-framework.pdf
    comparative-case-paper-draft.pdf
    devcon8-presentation.pdf [November 2026]
    open-source-feasibility-report.pdf
    journal-article-submission.pdf
```

---

## Timeline

| Period | Milestone |
|---|---|
| July to September 2026 | Milestone 1: Institutional design framework and taxonomy |
| August 2026 to January 2027 | Milestone 2: Comparative case analysis across three jurisdictions |
| November 2026 | Devcon 8 presentation, Bangkok |
| October 2026 to March 2027 | Milestone 3: Technical specification and South African legal review |
| April to June 2027 | Milestone 4: Open-source publication and academic submission |
| 2027 | ICCLT/DAG Cape Town Phase 3 pilot implementation |

---

## Related Work and Prior Research

This project is the technical extension of two prior research programmes:

**Doctoral research:** *Citizen-Led Delivery Models: Marketisation and the Role of Citizens in the Delivery of Urban Affordable Housing in England* (Oxford Brookes University, supervised by Prof. Susan Brownill). The thesis applies assemblage theory (DeLanda, 2016; Li, 2007) to citizen-led housing delivery across Leeds, Bristol, Cambridge, and Birmingham, finding that land availability, tenure security, and the absence of appropriate digital infrastructure are the most binding structural constraints on CLT delivery.

**Civic Wealth Flows (Berlin, 2024 to 2025):** A year-long research project funded by JUST Open Source Stiftung, led with Livia Deschermayer and Jeff Emmet, developing a Signal-Exchange-Hold framework for community wealth mechanisms. A central finding was that community land trusts function as the foundational hold mechanism in any resilient community wealth system, and that existing CLT models lack the digital infrastructure to make community land governance legible to the institutions that need to recognise it. Paper: *Civic Wealth Flows: Design Pathways to Urban Neighbourhood Resilience in Berlin* (Fisher and Deschermayer, forthcoming).

---

## Key Literature

- Enemark, Bell, Lemmen, and McLaren (2014). *Fit-for-Purpose Land Administration*. FIG Publication No. 60
- Ostrom, E. (1990). *Governing the Commons*. Cambridge University Press
- Williamson, O. (1985). *The Economic Institutions of Capitalism*. Free Press
- North, D. (1990). *Institutions, Institutional Change and Economic Performance*. Cambridge University Press
- De Filippi and Wright (2018). *Blockchain and the Law*. Harvard University Press
- Rozas et al. (2021). When Ostrom Meets Blockchain. *SAGE Open*. DOI: 10.1177/21582440211002526
- Cleaver, F. (2012). *Development Through Bricolage*. Routledge
- Caldarelli, G. (2020). Understanding the Blockchain Oracle Problem. *Information*. DOI: 10.3390/info11110509
- Algoed and Hernandez Torrales (2019). The Fideicomiso de la Tierra del Cano Martin Pena. *Radical Housing Journal*. DOI: 10.54825/MOVK2096
- Nel, D. (2016). Informal Settlement Upgrading. *Urban Forum*. DOI: 10.1007/s12132-015-9265-5
- Panfil and Mellon (2019). *Blockchain and Land Administration*. New America
- Shuaib et al. (2022). Self-Sovereign Identity Solution for Blockchain Land Registry. *Mobile Information Systems*. DOI: 10.1155/2022/8930472

---

## Contact and Links

Charlie Fisher
**Website:** [charliefisher.xyz/academic](https://www.charliefisher.xyz/academic)
**ORCID:** [0000-0001-5149-3667](https://orcid.org/0000-0001-5149-3667)
**LinkedIn:** [linkedin.com/in/fishercharlie](https://www.linkedin.com/in/fishercharlie/)

**Supervisor:** Prof. Susan Brownill
**Google Scholar:** [Prof. Susan Brownill](https://scholar.google.com/citations?user=zhstl60AAAAJ&hl=en)
**LinkedIn:** [linkedin.com/in/sue-brownill-80686763](https://www.linkedin.com/in/sue-brownill-80686763/)

**Partner Organisation:** [International Center for Community Land Trusts](https://cltweb.org)

---

*This repository is open-source and licensed under Creative Commons Attribution 4.0 International (CC BY 4.0). All research outputs will be published open-access. The specification is designed for replication by CLT organisations in other jurisdictions, with an explicit jurisdiction-adaptation guide.*
