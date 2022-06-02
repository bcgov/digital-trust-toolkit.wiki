
# Document Information
## Authors
- John Kirby, IBM, [@JohnKirbyIBM](https://github.com/JohnKirbyIBM)
- Andrei Saikouski, IBM [@andreisaikouski](https://github.com/andreisaikouski)

## Contributors
- Kyle Robinson [@krobinsonca](https://github.com/krobinsonca)
- David Stirling, IBM
- John Ouilette, IBM

## Revision History
Version | Date | Revisions | Author
--- | ---- | --------- | ----
0.1 | May 27, 2022 | Initial page creation and set up | John Kirby, IBM
0.2 | May 30, 2022 | Page updates and minor revisions | Andrei Saikouski, IBM

# Primary Document
## Introduction
This governance framework document has been developed in accordance with the [Trust Over IP's Governance Metamodel Specification](https://trustoverip.org/permalink/ToIP-Governance-Metamodel-Specification-V1.0-2021-12-21.pdf).
This framework has been developed by the Mines Digital Trust team as an example Layer 2 governance framework for the Traction Showcase example (Alice/Faber/Acme).

## Purpose
This Provisional GF describes the BC Gov Traction agency used in the Traction Showcase (Alice/Faber/Acme). The agency is used for supporting BC Government applications with functionality for a wide range of interactions of issuing, holding and verifying credentials. This provisional governance framework will establish technology, interoperability, security, privacy, usability, accessibility, and data protection standards that establish trust in the development, operation, and use of the BC Traction Tenant Service. 

## Objectives
The objectives of BC Traction Provisional Governance Framework as follows:
* Equip BC Traction with a Governance Framework that will iteratively mature as the service gains more adoption and that allows for agile responses to maturing standards within the Self-Sovereign Identity and Verifiable Credential communities
* Establish technical and organizational measures that ensure trust and operational integrity between British Columbia provincial ministries and the operators of BC Traction.
* Make transparent to citizen and resident credential recipients the goverance the enables the secure and private operation of the service.
* Formalize the relationships and responsibilities between the Governing Entity, the Traction Development team, and the Traction Tenancy Operators in the design, build, release, and operation of the Traction Tenant Service. 
* Support initial prioritized implementations of BC Traction and assess the viability and relevancy of the framework with real-world use-cases. 
* Clarify the business and technical roles and responsibilities of the BC Traction Service and how it will interface with other technology providers within its digital trust ecosystem.

## Guiding Principles
The Provisional Governing Entity adheres to the [Digital Principles](https://digital.gov.bc.ca/resources/digital-principles) promoted by British Columbia's Digital Government branch: https:/

## Scope
The GF covers the following components:

### Governed Roles
The governed roles in the BC Traction ecosystem are as follows:
* **Governing Entity:** - Responsible for defining, administrating, and operating the CANdy entity. 
* **Tenants:** - Business entities that use the service to issue, hold, and verify verifiable credentials.
* **Tenant Developer:** - Team responsible for the design, build, and maintenance of the service. 
* **Wallet Service Operator:** - Team responsible for the hosting and operation of the production service. 
* **Traction Innkeepers:** - Administrative team that supports tenant integrations and onboarding to the service. 

### Other Relevant Stakeholders
The following are other relevant stakeholders of the trust community:
- // todo

### Technical Standards
Item | Details
----- | ----------
Technical Protocol | The technical protocols and standards that BC Traction is built are as follows: <br/>• Aries Cloud Agent Python (ACAPY) 0.7X <br/>• W3C DIDCore V1.0
Supported DID Method | The supported DID Methods are as follows: <br/>• DID:BCSovrin <br/>• DID:Sovrin *(current)* <br/>• DID:INDY:CANDY: *(Roadmap)* <br/>• DID:INDY: *(Roadmap)*
Credential Formats | The supported Credential Formats are as follows: <br/>• Hyperledger Indy AnonCreds V1.0 <br/>• W3C JSON-LD *(Roadmap)*
Envelope Protocols | The Envelope Protocols that BC Traction supports are as follows: <br/>• DIDComm V1
Transport Protocols | The Transport Protocols that BC Traction supports are as follows: <br/>• HTTPS
Interoperability Profiles | The Interoperability Profiles that BC Traction supports are as follows: <br/>• DIDComm V1 <br/>• Aries Interop Profile 1.0 <br/>• Aries Interop Profile 2.0

### Out of Scope
- 

## Member Management and Voting Policies

### Member Hierarchy
The following is a *draft* overview of the member hierarchy for the Provisional Governing Entity

![Member Hierarchy Overview for the BC Traction Provisional Governing Entity](https://github.com/bcgov/bc-vcpedia/blob/wiki-assets/images/Member%20Hierarchy%20Overview%20for%20the%20BC%20Traction%20Provisional%20Governing%20Entity.png?raw=true)

### Member Management Policies: Governing Entity
***Pending Questions:***
Topic | Question
--- | -------
General Requirements & Policies | • Who comprises the governing entity? - British Columbia Digital Trust​ <br/> • Is there an Administrating Governing Authority on behalf of the Traction Governing Entity? <br/> • What is the scope of the Governing Entity? <br/> • Can the Governing Entity Change for Traction? <br/> • Can the Governing Entity expand its membership ?
Onboarding Policies | • How do we agree or vote on adding a new entity (province)?​ <br/> • Are there different levels of membership within the Governing Entity (founder vs. non-founder)​ <br/> • Are there costs to be a member of the BC Traction Governing Entity?​ <br/> • Are there minimum requirements to be a member of the BC Traction Governing Entity?​ <br/> • What rights do Governing Entity members have within the network?
Maintenance Policies | • Are there ongoing policies that members need to adhere to? Is this done a yearly basis? <br/> • Are the maintenance commitments that must be met ongoing to remain a Governing Entity Member?​ <br/> • Are there ongoing costs to remain a member of the Governing entity?
Offboarding Policies | • How do we agree or vote on removing an entity from Governing Entity? <br/> • What is required to offboard a member?

### Member Management Policies: Traction Wallet Users
***Pending Questions:***
Topic | Question
--- | -------
General Requirements & Policies |
Onboarding Policies | • What entities can be a Wallet User?​ <br/> • What are the minimum requirements and qualifications to be a Wallet User?​ <br/> • Are there costs to become a Wallet User? (assume no) (would fall under shared / common services - OCIO) (currently funded through MDT)​ <br/> • Are there requirements to be a Wallet User? ​<br/> • What rights do Wallet Users have within the network?​ <br/> • Who do they engage with to become Tenant Users?
Maintenance Policies | • Are there ongoing policies that Wallet Users need to adhere to? If so, on what frequency?​ ​<br/> • Are there maintenance commitments that must be met ongoing to be a Wallet User?​ ​<br/> • Are there ongoing costs to be a Wallet User? ​​<br/> • What are the acceptable terms of use to be a Wallet User?
Offboarding Policies | • How do we agree or vote on removing a Wallet User from the network (assume this is not actually possible as ledger is public.)?​​ ​<br/> • What is required to offboard a Wallet User?

### Member Management Policies: Traction Tenancy Operator
***Pending Questions:***
Topic | Question
--- | -------
General Requirements & Policies | • Who can operate a Traction Wallet? What types of entities? ​<br/> • How can an entity operate a Traction Wallet? (as a managed SaaS? , as a self-managed solution?)​ ​<br/> • Are there technical requirements for operating a Traction Wallet? If so, specify in technical protocols​ ​<br/> • What are the acceptable uses of the Traction Wallet Agency Provider Service? ​
Onboarding Policies | • What are the qualifications and requirements to be a Traction Wallet Agency / Hosting Provider? ​<br/> • How do we agree or vote on adding a new Agency Provider? ​<br/> • Are there minimum technical requirements to be a Traction Wallet Agency / Hosting Provider? ​<br/> • What rights do Traction Wallet Agency / Hosting Providers have within the Traction ecosystem? ​<br/> • What SLAs or contractual requirements do Wallet Providers need to meet to provide a Wallet Instance. ​<br/> • What are the operational and technical requirements to establish a new wallet instance?​
Maintenance Policies | • Are there ongoing governance, technical, or operational policies that Wallet Providers need to adhere to? Is this done on an annual basis? ​<br/> • Is there auditing of Wallet Providers?​ ​<br/> • Are there ongoing costs to be a Wallet Provider? Who bears these costs? ​<br/> • What are the data, security, and privacy risks and mitigations, policies that Wallet Providers should be aware of and adhere to?​ ​<br/> • Under what circumstances might a Traction? Wallet Provider no longer be maintained​
Offboarding Policies | • Are there policies for decommissioning a wallet? ​<br/> • Under what conditions can a Wallet Provider be removed from the network (i.e., can you get kicked out)?​ ​<br/> • How do we agree or vote on removing a Wallet Provider from the network? ​<br/> • What are the requirements to offboard a Wallet Provider?

### Member Management Policies: Traction Wallet Developer
***Pending Questions:***
Topic | Question
--- | -------
General Requirements & Policies | 
Onboarding Policies | • What types of Wallet Developers can be onboarded ? ​<br/> • What are the requirements and qualifications to be a Traction Wallet Developer? ​<br/> • What is the process to agree or vote on adding a new Traction Wallet Developer? ​<br/> • Who can onboard a Wallet Developer? (Only the governing authority?) ​<br/> • Are there identity verification policies that are required before onboarding a Wallet Developer? ​<br/> • Are there costs to the Wallet Developer to be registered? ​<br/> • What rights do Wallet Developers have? ​
Maintenance Policies | • What are the ongoing policies that Traction Wallet Providers need to adhere to? ​ ​<br/> • Are there ongoing costs to remain as a Traction Wallet Developer?​
Offboarding Policies | • In what scenarios might a Traction Wallet Provider be offboarded from the ecosystem? ​ ​<br/> • How do we agree or vote on removing a Wallet Provider?​ ​<br/> • What is required to offboard a Wallet Provider?

### Member Management Policies: Innkeeper
***Pending Questions:***
Topic | Question
--- | -------
General Requirements & Policies | • What types of entities can be an Innkeeper?​ ​<br/> • What are the responsibilities of an Innkeeper?​ ​<br/> • How many innkeepers can there be?  ​<br/> • Who are the current innkeepers?​ ​<br/> • How do Innkeepers interface Layer 1 Utilities? (who do they talk to?)​
Onboarding Policies | • What are the requirements and qualifications to be an Innkeeper?​ ​<br/> • What is the process to agree or vote on adding a new Innkeeper? ​<br/> • Who onboards an Innkeeper?​
Maintenance Policies | • What are the ongoing policies that Innkeepers need to adhere to?​
Offboarding Policies | • In what scenarios might an Innkeeper be offboarded?​ ​<br/> • How do we agree or vote on removing a Innkeeper?​ ​<br/> • What is required to offboard a Wallet Provider?

### Voting Methodology
Rules to change the rules!
// TODO

## Technical Policies

### Traction Tenancy Operator
| Question |
| ------ |
| • What SLAs or contractual requirements do Traction Hosting / Wallet Agency Providers need to meet to provide a Node. | 
| • What are the requirements to be a Traction Hosting / Wallet Agency Provider?​ |
| • What are the initialization requirements when establishing a new instance of the BC traction wallet? |
| • What are the Technical & Organizational Measures (TOMs) ?​ |
| • What are the security requirements ?​ |
| • What are the technical requirements ?​ |
| • What are the maintenance requirements ?​ |
| • What is the process to decommission a Traction Hosting / Wallet Agency Provider? |

## Supporting Governance Frameworks
The BC Gov Traction Agency adheres to the following Governance Frameworks to ensure interoperability:
* Layer 1 - BCovrin Test (http://test.bcovrin.vonx.io/)

## Localization
The standard language for this governing framework is American English. 

## Governing Authority
**Mines Digital Trust team** is the governing authority and party legally responsible for developing, maintaining and implementing the Governance Framework.
> Example: [The British Columbia Government OCIO](https://www2.gov.bc.ca/gov/content/governments/organizational-structure/ministries-organizations/central-government-agencies/office-of-the-chief-information-officer) is the governing authority and party legally responsible for developing, maintaining and implementing the Governance Framework.
The contact for petitioners and relying parties of this GF is
* Name ___________
* Title ____________
* Organization ___________
* Email minesdigitaltrust@gov.bc.ca

## Terminology and Notation
[Glossary - General Trust over IP Terms](https://trustoverip.github.io/toip/glossary)


