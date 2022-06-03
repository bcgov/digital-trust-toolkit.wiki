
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
* Equip the Provisional Governing Entity a Minimum Viable Governance Framework that will iteratively mature as the service gains more adoption and that allows for agile responses to maturing standards within the Self-Sovereign Identity and Verifiable Credential communities and evolving business requirements.
* Establish technical and organizational measures that ensure trust and operational integrity between British Columbia provincial ministries and the operators of BC Traction.
* Make transparent to the public the governance that enables the secure and private operation of the BC Tenant service.
* Formalize the relationships and responsibilities between the Provisional Governing Entity, the Tenant Service Development team, and the Tenant Service Operators in the design, build, release, and operation of the Tenant Service and Provisional Governance Framework.
* Support initial prioritized implementations of BC Traction and assess the viability and relevancy of the framework with real-world use-cases. 

## Guiding Principles

The Provisional Governing Entity adheres to the [Digital Principles](https://digital.gov.bc.ca/resources/digital-principles) promoted by British Columbia's Digital Government branch.

## Scope
The GF covers the following components:

### Governed Roles
The governed roles in the BC Traction ecosystem are as follows:
* **Provisional Governing Entity:** - Organization Should this be removed?
* **BC Tenant Board** Delegated board responsible for defining, administrating, and operating the Provisional BC Gov Tenant Service entity and Provisional Governance Framework. Ideally, the responsible board will be an existing council within BC Government.
* **Tenants:** - BC Government entities that use the service to issue, hold, and verify verifiable credentials.
* **Tenant Developer:** - Team responsible for the design, build, and maintenance of the service. 
* **Tenant Service Operator:** - Team responsible for the hosting, operation, and support services for the production release of the BC Tenant Service. 
* **Traction Innkeepers:** - Role within the Traction services that supports tenant integrations and service onboarding. 

### Other Relevant Stakeholders
The following are other relevant stakeholders of the trust community:
- // todo

### Technical Standards
Item | Details
----- | ----------
Technical Protocol | The open-source technical protocols and standards that BC Traction is built are as follows: <br/>• Aries Cloud Agent Python (ACAPY) 0.7X <br/>• W3C DIDCore V1.0
Supported DID Method | The supported DID Methods are as follows: <br/>• DID:BCSovrin <br/>• DID:Sovrin *(current)* <br/>• DID:INDY:CANDY: *(Roadmap)* <br/>• DID:INDY: *(Roadmap)*
Credential Formats | The supported Credential Formats are as follows: <br/>• Hyperledger Indy AnonCreds V1.0 <br/>• W3C JSON-LD *(Roadmap)*
Envelope Protocols | The Envelope Protocols that BC Traction supports are as follows: <br/>• DIDComm V1
Transport Protocols | The Transport Protocols that BC Traction supports are as follows: <br/>• HTTPS
Interoperability Profiles | The Interoperability Profiles that BC Traction supports are as follows: <br/>• DIDComm V1 <br/>• Aries Interop Profile 1.0 <br/>• Aries Interop Profile 2.0

### Out of Scope
The following roles, solutions, and entities are out of scope from this governance framework:
* The BC Mobile Edge Wallet solution
* The Business Partner Agent solution
* Participation in open-source communities
* Registering credential schemas, credential definitions, or decentralized identifiers on other solutions
* Qualifying and registering Issuers
* Endorsement of transactions on any ledger or solution
* Governing multiple instances of the BC Tenant Service

## Member Management and Voting Policies

### Member Hierarchy
The following is a *draft* overview of the member hierarchy for the Provisional Governing Entity

![Member Hierarchy Overview for the BC Traction Provisional Governing Entity](https://github.com/bcgov/bc-vcpedia/blob/wiki-assets/images/Member%20Hierarchy%20Overview%20for%20the%20BC%20Traction%20Provisional%20Governing%20Entity.png?raw=true)

### Member Management Policies: Governing Entity
Should we cut this section as it's an org / entity? not a role? 


### Member Management Policies: Governing Board
The BC Gov Tenant Service Governing Board is comprised of members from the British Columbia Digital Trust team who administrate and manage the provisional governing entity, framework, and application services.

***Pending Questions:***
Topic | Question
--- | -------
General Requirements & Policies | • Who comprises the governing entity? - British Columbia Digital Trust​ <br/> • Is there an Administrating Governing Authority on behalf of the Traction Governing Entity? <br/> • What is the scope of the Governing Entity? <br/> • Can the Governing Entity Change for Traction? <br/> • Can the Governing Entity expand its membership ?
Onboarding Policies | • How do we agree or vote on adding a new entity (province)?​ <br/> • Are there different levels of membership within the Governing Entity (founder vs. non-founder)​ <br/> • Are there costs to be a member of the BC Traction Governing Entity?​ <br/> • Are there minimum requirements to be a member of the BC Traction Governing Entity?​ <br/> • What rights do Governing Entity members have within the network?
Maintenance Policies | • Are there ongoing policies that members need to adhere to? Is this done a yearly basis? <br/> • Are the maintenance commitments that must be met ongoing to remain a Governing Entity Member?​ <br/> • Are there ongoing costs to remain a member of the Governing entity?
Offboarding Policies | • How do we agree or vote on removing an entity from Governing Entity? <br/> • What is required to offboard a member?

### Member Management Policies: Tenant Users
**General Requirements**

Tenant Users are any British Columbia Government entity or employed that have been onboarded to a Tenant on the service. Tenancies can only be created for British Columbia Government entities. The solution  is not intended for use by private individuals, it is built for government, enterprise use.

At this time, the BC Gov Tenant Service is made available free of charge to Tenants, as the operational model for the solution matures, the commercial models may be reevaluated. 

**Responsibilities**

* Tenants are responsible for securely storing and managing their Public / Private key pairs, secrets, and any other confidential information.
* Tenants that act as Issuers should only issue truthful and accurate information to validated credential recipients.
* Tenants that act as Issuers are responsible for the status management of any credentials they issue.
* Tenants should work to resolve any disputes about the accuracy of credentials within an appropriate time frame.

**Onboarding Policies**
* BC Government Entities interested in having a Tenant should discuss the opportunity and requirements with the Governing Board.
* The Tenant will be created by the Innkeeper.

**Maintenance Policies**


**Offboarding Policies**
* If a Tenant makes the decision to no longer use the BC Gov Tenant Service, they will be offboarded by the Innkeeper.
* In the scenario that the Tenant wishes to export their data from the BC Gov Tenant Service, they will coordinate this activity with the Innkeeper.


***Pending Questions:***
Topic | Question
--- | -------
General Requirements & Policies |

Onboarding Policies | • What entities can be a Wallet User?​ <br/> • What are the minimum requirements and qualifications to be a Wallet User?​ <br/> • Are there costs to become a Wallet User? (assume no) (would fall under shared / common services - OCIO) (currently funded through MDT)​ <br/> • Are there requirements to be a Wallet User? ​<br/> • What rights do Wallet Users have within the network?​ <br/> • Who do they engage with to become Tenant Users?
Maintenance Policies | • Are there ongoing policies that Wallet Users need to adhere to? If so, on what frequency?​ ​<br/> • Are there maintenance commitments that must be met ongoing to be a Wallet User?​ ​<br/> • Are there ongoing costs to be a Wallet User? ​​<br/> • What are the acceptable terms of use to be a Wallet User?
Offboarding Policies | • How do we agree or vote on removing a Wallet User from the network (assume this is not actually possible as ledger is public.)?​​ ​<br/> • What is required to offboard a Wallet User?

### Member Management Policies: Tenant Service Operator
**General Requirements**
The BC Gov Tenant Service is currently operated by the BC Digital Identity and Trust program. The BC Tenant Service Operator acts as a managed service provider for all Tenant Users. 

The responsibilities of the Tenant Service Operator are as follows:
* Maintain and operate production instance of the Tenant Service in accordance with the Tenant Service Operator Policies.
* Maintain and analyze the security of the product instance of the Tenant Service.
* Coordinate with the Common Components shared support services for L1.5 reporting and triaging of bugs and incidents.

**Onboarding Requirements**

**Maintenance Requirements**

**Offboarding Requirements**

***Pending Questions:***
Topic | Question
--- | -------
General Requirements & Policies | • Who can operate a Traction Wallet? What types of entities? ​<br/> • How can an entity operate a Traction Wallet? (as a managed SaaS? , as a self-managed solution?)​ ​<br/> • Are there technical requirements for operating a Traction Wallet? If so, specify in technical protocols​ ​<br/> • What are the acceptable uses of the Traction Wallet Agency Provider Service? ​
Onboarding Policies | • What are the qualifications and requirements to be a Traction Wallet Agency / Hosting Provider? ​<br/> • How do we agree or vote on adding a new Agency Provider? ​<br/> • Are there minimum technical requirements to be a Traction Wallet Agency / Hosting Provider? ​<br/> • What rights do Traction Wallet Agency / Hosting Providers have within the Traction ecosystem? ​<br/> • What SLAs or contractual requirements do Wallet Providers need to meet to provide a Wallet Instance. ​<br/> • What are the operational and technical requirements to establish a new wallet instance?​
Maintenance Policies | • Are there ongoing governance, technical, or operational policies that Wallet Providers need to adhere to? Is this done on an annual basis? ​<br/> • Is there auditing of Wallet Providers?​ ​<br/> • Are there ongoing costs to be a Wallet Provider? Who bears these costs? ​<br/> • What are the data, security, and privacy risks and mitigations, policies that Wallet Providers should be aware of and adhere to?​ ​<br/> • Under what circumstances might a Traction? Wallet Provider no longer be maintained​
Offboarding Policies | • Are there policies for decommissioning a wallet? ​<br/> • Under what conditions can a Wallet Provider be removed from the network (i.e., can you get kicked out)?​ ​<br/> • How do we agree or vote on removing a Wallet Provider from the network? ​<br/> • What are the requirements to offboard a Wallet Provider?

### Member Management Policies: BC Tenant Service Developer Wallet Developer
** General Requirements**
* The BC Tenant Service and its underlying technology is being architected and developed by the BC Digital Trust development team. 

**Onboarding Requirements**

**Maintenance Requirements**

**Offboarding Requirements**


***Pending Questions:***
Topic | Question
--- | -------
General Requirements & Policies | 
Onboarding Policies | • What types of Wallet Developers can be onboarded ? ​<br/> • What are the requirements and qualifications to be a Traction Wallet Developer? ​<br/> • What is the process to agree or vote on adding a new Traction Wallet Developer? ​<br/> • Who can onboard a Wallet Developer? (Only the governing authority?) ​<br/> • Are there identity verification policies that are required before onboarding a Wallet Developer? ​<br/> • Are there costs to the Wallet Developer to be registered? ​<br/> • What rights do Wallet Developers have? ​
Maintenance Policies | • What are the ongoing policies that Traction Wallet Providers need to adhere to? ​ ​<br/> • Are there ongoing costs to remain as a Traction Wallet Developer?​
Offboarding Policies | • In what scenarios might a Traction Wallet Provider be offboarded from the ecosystem? ​ ​<br/> • How do we agree or vote on removing a Wallet Provider?​ ​<br/> • What is required to offboard a Wallet Provider?

### Member Management Policies: Innkeeper

**General Requirements**
Innkeepers are user-based role within Traction that can onboard and permission new entities to the BC Tenant Service. Innkeepers are members of the Tenant Service Operations team. 

The responsibilities of Innkeepers are as follows:
* Onboarding and configuration of new entities to the Tenant Service
* Administration of entities on the Tenant Service
* Offboarding of entities from the Tenant Service and the export of any requested data.

**Onboarding Requirements**

**Maintenance Requirements**

**Offboarding Requirements**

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


