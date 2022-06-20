# Document Information

## Authors

- John Kirby, IBM, [@JohnKirbyIBM](https://github.com/JohnKirbyIBM)
- Andrei Saikouski, IBM [@andreisaikouski](https://github.com/andreisaikouski)
- David Stirling, IBM [@dstirling01](https://github.com/dstirling01)

## Contributors

- Kyle Robinson [@krobinsonca](https://github.com/krobinsonca)
- John Ouilette, IBM
- Damien Joly
- Peter Watkins
- Charles Macpherson
- Jason Syrotuck
- John Jordan
- Oliver Jones
- Lucas Oneil

## Revision History

Version | Date | Revisions | Author
--- | ---- | --------- | ----
0.1 | May 27, 2022 | Initial page creation and set up | John Kirby, IBM
0.2 | May 30, 2022 | Page updates and minor revisions | Andrei Saikouski, IBM
0.3 | June 15, 2022 | Document updates and feedback | Andrei Saikouski, IBM

# Primary Document

## Introduction

This governance framework document has been developed in accordance with the [Trust Over IP’s Governance Metamodel Specification](https://trustoverip.org/permalink/ToIP-Governance-Metamodel-Specification-V1.0-2021-12-21.pdf). This framework has been developed by the Mines Digital Trust team as an example Layer 2 governance framework for the Traction Showcase example (Alice/Faber/Acme).

## Purpose

The Purpose of the Provisional Governing Framework is to establish technology, interoperability, security, privacy, usability, accessibility, and data protection standards that establish trust in the governance, operation and use of the BC Gov Tenant Service.


## Objectives

The objectives of the Provisional Governance Framework for the BC Gov Tenant Service are as follows:
* Equip the BC Tenant Service Board with a Minimum Viable Governance Framework that will iteratively mature as the service gains more adoption and that allows for agile responses to maturing standards within the Self-Sovereign Identity and Verifiable Credential communities and evolving business requirements.
* Establish technical and organizational measures that ensure trust and operational integrity between British Columbia provincial ministries and the operators of BC Gov Tenant Service.
* Build trust between the service and stakeholders, by making transparent the governance that enables the secure and private operation of the Tenant Service.
* Formalize the relationships and responsibilities between the BC Tenant Service Board and the Tenant Service Operations Team in the design, build, governance, and operation of the Tenant Service and Provisional Governance Framework.
* Support initial prioritized implementations of BC Gov Tenant Service and assess the viability and relevancy of the framework with real-world use-cases.

## Guiding Principles

The BC Gov Tenant Service adheres to British Columbia's [Digital Principles](https://digital.gov.bc.ca/resources/digital-principles). These principles guide the day-to-day work of BC Public Servants and contractors who are designing, developing, and delivering digital services.

## Scope

The GF covers the following components:

### Governed Roles

The governed roles in the BC Gov Tenant Service ecosystem are as follows:
* [BC Gov Tenant Service Board](#member-management-policies-bc-gov-tenant-service-board)
* [Tenant User](#member-management-policies-tenant-user) ("Tenants")
* [Service Operations Team](#member-management-policies-tenant-service-operations-team)
* [Innkeeper](#member-management-policies-innkeeper) ("Innkeeper")

### Other Relevant Stakeholders

The following are other relevant stakeholders of the trust community:
- // todo

### Technical Standards

Item | Details
----- | ----------
Technical Protocol | The open-source technical protocols and standards that BC Gov Tenant Service is built are as follows: <br/>• Aries Cloud Agent Python (ACAPY) 0.7X <br/>• W3C DIDCore V1.0
Supported DID Method | The supported DID Methods are as follows: <br/>• DID:BCSovrin <br/>• DID:Sovrin *(current)* <br/>• DID:INDY:CANDY: *(Roadmap)* <br/>• DID:INDY: *(Roadmap)*
Credential Formats | The supported Credential Formats are as follows: <br/>• Hyperledger Indy AnonCreds V1.0 <br/>• W3C JSON-LD *(Roadmap)*
Envelope Protocols | The Envelope Protocols that BC Gov Tenant Service supports are as follows: <br/>• DIDComm V1
Transport Protocols | The Transport Protocols that BC Gov Tenant Service supports are as follows: <br/>• HTTPS
Interoperability Profiles | The Interoperability Profiles that BC Gov Tenant Service supports are as follows: <br/>• DIDComm V1 <br/>• Aries Interop Profile 1.0 <br/>• Aries Interop Profile 2.0

### Out of Scope

The following roles, solutions, and entities are out of scope from this governance framework:
* The BC Mobile Edge Wallet solution
* The Business Partner Agent solution
* Participation in open-source communities
* Registering credential schemas, credential definitions, or decentralized identifiers on other solutions
* Qualifying and registering Issuers
* Endorsement of transactions on any ledger or solution
* Governing multiple instances of the BC Gov Tenant Service

## Member Management and Voting Policies

### Member Hierarchy

The following is a *draft* overview of the member hierarchy for the BC Gov Tenant Service

<img src='https://github.com/bcgov/bc-vcpedia/blob/wiki-assets/images/BC%20Gov%20Tenant%20Service%20Member%20Hierarchy%20v2.png' height='700'>

### Member Management Policies: BC Gov Tenant Service Board

**Definition**

The BC Gov Tenant Service Board is a Delegated board responsible for defining, administrating, and governing the BC Gov Tenant Service and Provisional Governance Framework.

**General Requirements**

The BC Gov Tenant Service Board is comprised of members from the British Columbia Digital Trust team who administrate and manage the provisional governing entity, framework, and application services. 

The Board is responsible for:
* Approving revisions to the governance framework
* Confirming the identity and authority of entities prior to being on-boarded to the Tenant Service
* Approving new organizations that can be on-boarded to the Tenant Service
* Monitoring the authority of entities to issue credentials from the Tenant Service
* Approving the delegation of the Innkeeper role to individuals

**On-boarding Requirements**

This Governance Framework does not define on-boarding requirements for the Tenant Service Board. 

**Maintenance Requirements**

This Governance Framework does not define maintenance requirements for the Tenant Service Board.

**Off-boarding Requirements**

This Governance Framework does not define off-boarding requirements for the Tenant Service Board. 

### Member Management Policies: Tenant User

**Definition**

A Tenant User is a BC Government entity that use the service to issue, hold, and verify verifiable credentials.

**General Requirements**

Tenants are any British Columbia public-sector entity that has been approved by the Tenant Service Board and on-boarded to the BC Gov Tenant Service. Tenants can issue, hold and verify, verifiable credentials. The solution is not intended for use by private individuals, it is built for government and public-sector use. 

At this time, the BC Gov Tenant Service is made available free of charge to Tenants, as the operational model for the solution matures, the commercial models MAY be reevaluated.

**Responsibilities**

* Tenants are responsible for securely managing and rotating their Public / Private key pairs, secrets, and any other confidential information.
* Tenants that act as Issuers SHOULD only issue truthful and accurate information to validated credential recipients.
* Tenants that act as Issuers are responsible for the status management of any credentials they issue.
* Tenants SHOULD work to resolve any disputes about the accuracy of credentials within an appropriate time frame.
* If a Tenant plans to transmit or store personal information (PI), sensitive personal information (SPI), or business sensitive information (BSI), they SHOULD report this to the Innkeeper and Tenant Service Operations team who will determine the feasibility of transmitting or storing such data sets and any additional requirements. 

**On-boarding Policies**

* BC Entities interested in having a Tenant SHOULD discuss the opportunity and requirements with the Governing Board. To contact the BC Gov Tenant Service Board about interest in having a Tenant, send an email to: TBD
* Tenants are created by the Innkeeper with direction from the Tenant Service Board.
* The Innkeeper will issue the Tenant a Verifiable Credential that asserts their identity and any credential issuance authorities they have.

**Maintenance Policies**

* Tenants are REQUIRED to report any change in authority that affects the type of credentials they can issue or verify. The Innkeeper is responsible for maintaining any changes to the Tenant's account. 

**Off-boarding Policies**

* If a Tenant makes the decision to no longer use the BC Gov Tenant Service, they will be offboarded by the Innkeeper.
* In the scenario that the Tenant wishes to export their data from the BC Gov Tenant Service, they will coordinate this activity with the Innkeeper.

### Member Management Policies: Tenant Service Operations Team

**Definition**

The Tenant Service Operations Team is responsible for the building, hosting, operating, and supporting the BC Tenant Service.

**General Requirements**

The BC Gov Tenant Service is currently developed, operated, and maintained by the BC Digital Identity and Trust Program. The Service Operator acts as a managed service provider for all those with the Tenant User role.

Members of the Tenant Service Operations team are referred to as Operations Team Members, collectively referred to as the Service Operator

The responsibilities of the Tenant Service Operator are as follows:
* Architecture, development, security, privacy, compliance, and performance of Tenant Service
* Maintain and operate production instance of the Tenant Service in accordance with the Service Operator Policies and British Columbia government data security and compliance requirements.
* Maintain and analyze the security of the production instance of the Tenant Service.
* Management and resolution of L1. L1.5, L2, and L3 support incidents in accordance with SLAs.

**On-boarding Requirements**

* Operations Team Members MUST be actively employed or contracted with the British Columbia government
* Operations Team Members MUST have completed all the required training, machine security, and on-boarding tasks required by their employer’s existing on-boarding policies.

**Maintenance Requirements**

**Off-boarding Requirements**

The following policies MUST be adhered to when an Operations Team Member is off-boarded from the Tenant Service Operations team:
* The individual’s privileges and user accounts MUST be revoked from all systems used in the development and operation of the BC Tenant Service.
* The individual MUST confirm they have deleted all confidential information and code assets for the BC Tenant Service from their machine.

### Member Management Policies: Innkeeper

**Definition**

The Innkeeper Role within Traction Services that supports tenant integrations and service on-boarding.

**General Requirements**

Innkeepers are user-based roles within the Tenant Service that can onboard and permit new entities to the BC Gov Tenant Service. Innkeepers are members of the Tenant Service Operations team and manage the on-boarding and off-boarding processes for all Tenants.

The responsibilities of Innkeepers are as follows:
* On-boarding and configuration of new entities and users to the Tenant Service that has been approved by the Governing Board
* Administration of entities on the Tenant Service
* Off-boarding of entities from the Tenant Service and the export of any requested data.
* Providing authentication keys to Tenant
* Confirm the types of data a Tenant plans to transmit or store and if that information is considered personal information (PI), sensitive personal information (SPI), or business-sensitive information (BSI). 
* Issuing verifiable credentials to Tenants that assert their identity and authority to issue specific credential types.

**On-boarding Requirements**

The role of Innkeeper can be delegated to an individual by the Governing Board that is a member of the Tenant Service Operations team.

**Maintenance Requirements**
Innkeepers MUST remain actively staffed with the Tenant Service Operations team and in compliance with any on-boarding requirements set by their employer.

**Off-boarding Requirements**

The Governing Board maintains the right to demote Innkeepers at any time and Innkeepers MUST be off-boarded if they are no longer staffed on the BC Tenant Service Operations team.

### Voting Methodology

The following decisions MUST be decided on by votes from the Governing Board. The Governing Board will leverage its existing consensus mechanisms to decide on issues.

| Topic | Threshold |
| -------- | -------- |
| Approve the on-boarding of a new Tenant | Leverage existing consensus mechanism |
| Publish revisions to the Provisional Governance Framework | Leverage existing consensus mechanism |
| Approve the delegation of the Innkeeper role to an individual | Leverage existing consensus mechanism |

## Technical Policies

### Tenancy Service Operator Policies

* The BC Tenant Service SHOULD maintain data residency within Canada *subject to and in accordance with all applicable policies, laws, and regulations*.
* Integrations with the BC Tenant Service SHOULD undergo a Security Threat Risk Assessment prior to development.
* The BC Tenant Service SHOULD be on robust, enterprise-grade server hardware and SHOULD maintain high availability.
* All BC Tenant Service APIs MUST require authorization.
* All information in transit and at rest SHOULD be encrypted. 

The policies for permissioning an individual as an Innkeeper are:
* MUST have approval from Governing Board prior to role promotion

The policies for on-boarding a Tenant to the Service are:
* MUST have approval from Governing Board prior to onboarding
* The Innkeeper MUST confirm with the Tenant if the Service SHOULD store transaction data and what the data security and residency requirements are for that data set.

The policies for off-boarding a Tenant from the Service are:
* MUST validate if the tenant requires an export of their data
* MUST remove access to all users associated with the Tenant

The policies for decommissioning a Tenant are:
* MUST hard-delete all data associated with the Tenant after the data has been exported, if requested.

| Question |
| ------ |
| • What SLAs or contractual requirements do Traction Hosting / Wallet Agency Providers need to meet to provide a Node. |
| • What are the requirements to be a Traction Hosting / Wallet Agency Provider? |
| • What are the initialization requirements when establishing a new instance of the BC Gov Tenant Service wallet? |
| • What are the Technical & Organizational Measures (TOMs)? |
| • What are the security requirements? |
| • What are the technical requirements? |
| • What are the maintenance requirements? |
| • What is the process to decommission a Traction Hosting / Wallet Agency Provider? |

## Supporting Governance Frameworks

The BC Gov Tenant Service adheres to the following Governance Frameworks to ensure interoperability:
* Layer 1 - BCovrin Test (http://test.bcovrin.vonx.io/)

## Localization

This section covers the policies governing languages and translations for the GF, denoted by the [IETF BCP 47](https://en.wikipedia.org/wiki/IETF_language_tag) language tag to identify languages

### Official languages

The standard language for this governing framework is American English. 

// TODO FR and links to other languages

### Production of Translations

// TODO how to produce / manage translations

## Governing Authority

**Mines Digital Trust team** is the governing authority and party legally responsible for developing, maintaining and implementing the Governance Framework.
> Example: [The British Columbia Government OCIO](https://www2.gov.bc.ca/gov/content/governments/organizational-structure/ministries-organizations/central-government-agencies/office-of-the-chief-information-officer) is the governing authority and party legally responsible for developing, maintaining and implementing the Governance Framework.
The contact for petitioners and relying parties of this GF is
* Name ___________
* Title ____________
* Organization ___________
* Email minesdigitaltrust@gov.bc.ca

## Terminology and Notation

Many commonly used terms can be defined in the Trust Over IP documentation:

[Glossary - General Trust over IP Terms](https://trustoverip.github.io/toip/glossary)

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119).

