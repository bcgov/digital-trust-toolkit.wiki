
# Document Information
## Authors
- John Kirby, IBM, [@JohnKirbyIBM](https://github.com/JohnKirbyIBM)
- Andrei Saikouski, IBM [@andreisaikouski](https://github.com/andreisaikouski)
- David Stirling, IBM [@dstirling01](https://github.com/dstirling01)

## Contributors
- Kyle Robinson [@krobinsonca](https://github.com/krobinsonca) (British Columbia)
- John Ouilette, IBM
- Charles Macpherson (British Columbia)
- Nancy Norris (British Columbia)
- Oliver Jones (British Columbia)
- John Jordan (British Columbia)
- Wade Barnes (British Columbia)
- Donato Coladipietra (Ontario)
- Aisosa Ebomoyi (Ontario)
- Marco-Olivier Deschenes-Rompré (Quebec)
- Peter John Grant Gignac (Quebec)
- Stéphanie Laplante (Quebec)
- Philippe Bourque (Quebec)
- Sylvain Martel (Quebec)
- Philippe Foucault (Quebec)

## Revision History
Version | Date | Revisions | Author
--- | ---- | --------- | ----
0.1 | May 24, 2022 | Initial page creation and set up | Andrei Saikouski, IBM
0.2 | May 30, 2022 | Draft Update | Andrei Saikouski and John Kirby, IBM

# Primary Document
## Introduction
This governance framework document has been developed in accordance with the [Trust Over IP's Governance Metamodel Specification](https://trustoverip.org/permalink/ToIP-Governance-Metamodel-Specification-V1.0-2021-12-21.pdf).
This framework has been developed by select representatives from the Member entities of British Columbia, Ontario, and Quebec in collaboration with IBM Consulting and others as an example Layer 1 governance framework for the CANdy Verifiable Credential Utility.

## Purpose
The purpose of the CANdy Provisional Governance Framework is to set in place the principles, scope, roles, and policies that enable the governance, operation, and use of Canada's public sector digital trust and identity network, CANdy, which will support Verifiable Credentials that can create trust in online digital interactions and the digital economy in Canada.

## Objectives

The objectives of the CANdy Provisional Governance Framework are as follows:
* Define a model for the July 26th initialization, that Members from Quebec, Ontario, and BC can support towards the 2022 production launch of CANdy.
* Enable the creation of the CANdy Board of Trustees and its administration over CANdy and its governed roles.
* Demonstrate the applicability of this governance framework to real-world use-cases following initialization of CANdy.
* Provide a network governance model that enables CANdy to reliably provide trusted, identifying information about Canadian credential issuers and the credentials they issue.
* Elevate trust in the network by publicly exposing who endorsed specific transactions and what those transactions contained
* Define a model that maintains each Member’s sovereignty, within their existing authorities, and supports the shared, collective operation and governance of the CANdy network. 
* Define the foundational rules & policies for the operation of the CANdy network and its nodes.
* Identify unique role-types which operate or use the CANdy network and define governing policies for those roles which will enable trust and security in its use and operation.
* Encourage an increase in the number of participating Jurisdictions, node operators, and registered entities on the CANdy network. 

## Guiding Principles

The following principles guide the development of policies in the CANdy Governance framework:

### Shared Governance Model
The CANdy Network recognizes that the governance, operation, and use of a distributed ledger for Canadian government entities requires a shared governance model between Members. The CANdy Board of Trustees shall act in the collective best interest of all Members and Registered Entities.

### Member Sovereignty
While the CANdy Network has a shared governance model, the CANdy Network shall define policies that allows Members to have sovereign decision-making rights within their existing authorities as defined in this governance framework. 

### Openness & Interoperability 
CANdy shall use Open Standards and avoid mechanisms that would prevent users from having interoperability or portability of their data both within the CANdy network and with other networks and systems.

### Accountability
All CANdy governed roles and entities shall be accountable to each other for conformance to the purpose, principles, and policies of the CANdy Governance Frameworks. All governed roles shall be responsible for, and able to demonstrate compliance with any other requirements of applicable law.

## Scope

### Member Types

The governed member types in the CANdy trust community are as follows:
* [Member](#governed-member-type-policies-member)

* [Non-member](#governed-member-type-policies-non-members)

### Roles

The governed **Member roles**  in the CANdy trust community are as follows:

* [CANdy Board of Trustees](#governed-role-policies-candy-board-of-trustees)

* [Trustee](#governed-role-policies-trustee)

* [Steward](#governed-role-policies-steward)

* [Endorser](#governed-role-policies-endorser)

The governed **non-member roles** in the CANdy trust community are as follows:

* [Registered Entity](#governed-role-policies-registered-entity)

* [Non-Registered Leader Reader](#governed-role-policies-non-registered-ledger-reader)

### Other Relevant Stakeholders

The following are other relevant stakeholders of the trust community:
* **Technical Integrators** - Technology solution providers that integrate their solution with the CANdy ledger for purposes of credential issuance, information retrieval, or verification.

### Technical Summary

The CANdy Utility is built to conform to the following standards and protocols:

Item | Details
----- | ----------
Technical Protocol |  <br/>• HyperLedgerIndy v1.12.4 (or higher) <br/>• W3C DID Core v1.0
DID Method | `DID:INDY:CANdy:` v1.13.x (depends on release status on July 26, 2022)
Utility Supporters | Anyone using the published `DID:INDY:CANdy` universal resolver can resolve a `DID:INDY:CANdy` DIDDoc
Verifiable Credential Supporters | AnonCreds 1 *(Current State)* (JSON) <br/>W3C Verifiable Credentials JSON-LD *(future)*
Supported Revocation Protocol | INDY Revocation specification as per [documentation](https://hyperledger-indy.readthedocs.io/projects/hipe/en/latest/text/0011-cred-revocation/README.html)
Interoperability Profiles | • `DID:INDY:CANdy` DIF Universal Resolver <br/>• `DID:INDY`
Identity Primitives | • BLS-Signature <br>• X25519 <br/>• ED25519

### Out of Scope

The following topics are out of scope of this Governance Framework. 
* The policies that a Member defines for qualifying and endorsing a Registered Entity as an Issuer or Trusted Verifier.
* The policies that a Member defines for qualifying and endorsing schemas, credential definitions, and revocation registry definitions.
* The policies that a Member defines for qualifying delegating the role of Trustee or Endorser to an individual.
* The policies that an application, which is integrated with the CANdy ledger, sets within their existing authority.

## Governed Role Management and Voting Policies

### Governed Roles Overview Model
The following is a *draft* overview of the role hierarchy for CANdy. 

![Member Hierarchy Overview for CANdy](https://github.com/bcgov/bc-vcpedia/blob/wiki-assets/images/CANdy%20Member%20Model%20v3.png)

### Governed Member-type Policies: Member

**General**

A Member is an entity that participates in and is responsible for the governance and operation of the CANdy network and advocates for its use. Membership in CANdy can be held by any Canadian province, territory, federal government entity, or other public sector entity (i.e. education institution or non-profit) that has been voted in by the CANdy Board of Trustees. 

* CANdy shall maintain a public list of all current members. 
* A Member MUST participate in the CANdy Board of Trustees. 
* A Member MUST name three delegates from their entity to act as Trustees in the CANdy Board of Trustees. 
* A Member is responsible for any costs incurred by their Trustees, Endorsers, or Steward's or other costs for participating in the governance, operation, and use of the CANdy network.

Member entities can:
* Nominate individuals from their entity to act as Trustees and participate in the CANdy Board of Trustees.
* Delegate individuals from their entity to act as Endorsers.
* Nominate Stewards to run and operate CANdy network peers with approval from the CANdy Board of Trustees.

The current list of CANdy member entities are:
* Government of British Columbia
* Government of Ontario
* Government of Quebec

**On-boarding Requirements**

Membership in CANdy can be offered to additional entities with a majority vote from the Board of Trustees. 

**Maintenance Requirements**

A Member MUST maintain three Trustees. 

**Off-boarding Requirements**

A Member can elect to become a non-member. If a member elects to do this, they MUST present a plan to decommission or transfer their nodes in accordance with the Technical Policies and MUST demote the role of their Trustees, Stewards, and Endorsers. 

### Governed Member-type Policies: Non-members

**General**

A Non-member is any registered (i.e. has a DID:INDY:CANdy) or non-registered (i.e. does not have a DID:INDY:CANdy) entity or individual that use the CANdy network but does not participate in its operation or governance.

The CANdy Ledger is publicly available and can be queried and read by any individual or entity that wishes to do so. Ledger readers may be technical integrators that wish to resolve DIDs from the Ledger as well as retrieve credential schemas and credential definitions.

* A Non-member MUST comply with any applicable laws when utilizing CANdy.
* A Non-member MUST adhere to any acceptable terms of use defined for the CANdy network. 

Non-member entities can:
* Read the CANdy ledger
* Request endorsement for a DID:INDY:CANdy from a Member
* Integrate with the CANdy Ledger

The current list of CANdy member entities are:
* Government of British Columbia
* Government of Ontario
* Government of Quebec


### Governed Role Policies: CANdy Board of Trustees

The CANdy Board of Trustees is the Governing Authority for CANdy - this board is administrated by the Trustees from each Member. Each Member MUST delegate three Trustees that are responsible for participating in the governance of the Board of Trustees

Collectively, the Trustees administrate the governance and operation the CANdy Provisional Governance Framework and Network as the Board of Trustees. 

The CANdy Board of Trustees is required to have a unique DID:INDY:CANdy.

The CANdy Board of Trustees DID:INDY:CANdy is: DID:INDY:CANDY: XXX placeholder XXX

**The responsibilities of the CANdy Board of Trustees are as follows:**
* Publish and maintain the CANdy Governance Framework in accordance with its Purpose, Objectives, Guiding Principles, and Scope.
* Delegate authority and responsibility to entities and teams for the administration and operation of the CANdy network
* Provide oversight to delegated authorities to ensure to its stakeholders that the CANdy network is being operated and used in accordance with the CANdy Provisional Governing Framework.
* Establish a definition of which specific entities' transactions an Endorser may endorse

**If a Member elects to become a non-Member, then:**
* their delegated Trustees will be demoted to non-privileged DIDs.
* their delegated Endorsers will be demoted to non-privileged DIDs. 
* any nodes they operate MUST be decommissioned or transferred to another Member in accordance with the Node Operator technical policies.

**Initialization Policies:**

For the CANdy Board of Trustees to be initialized, the following requirements must be met: 
* An executive member from one of the authoring entities of this frameworks approves the first version of this governance framework 
* The Member initializes the CANdy network Has identified three Trustees to govern CANdy  
* Has in place stewards and endorsers that can operate CANdy  
* Following the inception of the Board of Trustees, the inaugural member must adhere to and operate the published version of the framework. 


**On-boarding Policies:**

All participating Members MUST participate in the Board of Trustees when they formally become Members.  

**Maintenance Policies:**

Members MUST adhere to this Governance Framework to maintain membership in the CANdy Board of Trustees.

**Off-boarding Policies:**

When a Member is offboarded from the CANdy Board of Trustees, the Member MUST adhere to all off-boarding policies in this Governance Framework. 

### Governed Role Policies: Trustee

**General**

A Trustee is an Indy role that can be assigned to a delegate's DID:INDY:CANdy. A Trustee participates as a voting member in the CANdy Board of Trustees and is responsible for the administration and operation of their entity's participation in CANdy. Each Member can nominate and delegate any individual to the role of Trustee so long as they meet the Trustee on-boarding requirements. A Trustee is required to have a DID:INDY:CANdy.

A Member is required to have three Trustees. 
Trustees are not required to act in the role of a Steward

Trustees act as administrators for their entity's operation of the CANdy network and can onboard and manage individuals with the role of Steward or Endorser from their entity.

**The responsibilities of Trustees are to:**
* Participate as a voting member of the CANdy Board of Trustees' decisions.
* Participate as a voting member in the onboarding of new Registered Entities to the CANdy network within their existing authority. 
* Permission node operators to act as Stewards.
* Permission individuals to act as Endorsers.
* Administrate overall CANdy network activities and coordinate with their entity's stewards, endorsers, and other teams.
* Inform the CANdy Board of Trustees about the on-boarding of new Stewards, Endorsers, Registered Entities, and changes to Trustees. 

**On-boarding Policies:**

The CANdy Provisional Governing Framework sets minimum requirements for Trustees that all jurisdictions shall adhere to. Each Member has the right to set their own additional policies and procedures for qualifying and nominating their Trustees to the CANdy Board of Trustees. 

Requirements set by the CANdy Provisional Governing Framework to be on-boarded as a Trustee are:
* The individual MUST be actively employed by or contracted with a participating Member.
* Trustees MUST have a unique DID:INDY:CANdy to which the role of Trustee will be assigned.

The process to elevate / promote the role of a DID:INDY:CANdy from Registered Entity to Trustee is:
* Existing Truestees must sign a transaction that adds trustee permission to the DID owned by the onboarding trustee (non-privileged to privileged)

**Maintenance Policies:**

Each Member has the right to set their own policies and procedures for any requirements to maintain the role of Trustee on the CANdy Board of Trustees.

To maintain the role of Trustee, the delegate MUST:
* Remain actively employed by or contracted with a participating Jurisdiction. 

**Off-boarding Policies:**

In the instance that a Trustee no longer meets the requirements to be a Trustee, the Member SHOULD demote the individual's DID so that they no longer have Trustee privileges assigned to their DID. Prior to a Trustee's off-boarding, Members SHOULD identify a new individual to act as Trustee as soon as possible.

Each Trustee has the right to set its own additional policies and procedures for when and how an individual may be off-boarded as Trustee from the CANdy Board of Trustees.

The process to demote the role of a DID:INDY:CANdy from a Trustee to a non-role holding Registered Entity is:
* Existing Truestees must sign a transaction that removes trustee permission from the DID owned by the offboarding trustee (privileged to non-privileged)

### Governed Role Policies: Steward

**General**

Steward is an Indy role given to entities that operate CANdy network peers. Any entity can act as a Steward so long as they have been voted in to be a Steward by the CANdy Board of Trustees and continually adhere to the policies for Stewards. A Steward is required to have a DID:INDY:CANdy.

**Stewards author and endorse the following transaction types on the CANdy ledger:**
* Node configuration writes affecting the node they own/operate.
* DID:INDY:CANdy writes for Network Monitors.

**On-boarding Policies:**

The addition and removal of Stewards from the CANdy network can affect the performance, resilience, and data integrity for all Members. 

If a Member wants to onboard an additional Steward or Node to the network, the Member MUST bring it to a vote. The addition of Stewards or Nodes to the network requires 66% of the CANdy Board of Trustees to vote in favor of the proposal.

**Maintenance Policies:**

* The Member that is responsible for the Steward is responsible for the cost of installing, operating, and maintaining any nodes, infrastructure, or technical teams.
* Stewards MUST adhere to the policies and requirements outlined in the Node Operator Technical Policies.

**Off-boarding Policies:**

The addition and removal of nodes from the CANdy network can affect the performance, resilience, and data integrity for all users and operators. 

If a Member wants to off-board a Steward or Node from the network that it is responsible for, the Member MUST bring it to a vote to the CANdy Board of Trustees. The removal of Stewards or Nodes to the network requires 66% of the CANdy Board of Trustees to vote in favor of the proposal.

When off-boarding a Node from the network, the Board of Trustees MUST confirm that the Steward or Node(s) are not the sole record(s) of the network's Genesis files. 

### Governed Role Policies: Endorser

**General Requirements**

An Endorser is a role that can be assigned to a named delegate's unique DID:INDY:CANdy. An Endorser is responsible for endorsing transactions authored by Registered Entities. Endorsement is the centralized decision-making process for what a Member allows to be written to the ledger.  Only once a transaction has been endorsed by an Endorser, the transaction author (i.e. Registered Entity) can write the transaction to the ledger. An Endorser is required to have a DID:INDY:CANdy.

A Member is required to have at least one endorser and every Member has the right set their own policies and criteria that MUST be met for their Endorser to endorse a transaction. Transactions require at least one endorsement before they can be written to the ledger.

An Endorser has the responsibility to enforce the definition of which specific entities' transactions the Endorser may endorse, as set out by the Board of Trustees.

Endorsers can endorse the following transaction types on the CANdy ledger:
* DID:INDY:CANdy writes for unprivileged Registered Entities only
* Schemas
* Credential Definitions
* Revocation Registry definitions
* Revocation Registry entries

**On-boarding Policies:**

A Member can set their own policies to promote an individual as an Endorser. The individuals that act as an Endorser for a Member MUST be actively employed or contracted with the Member. 

**Maintenance Policies:**

* Endorsers MUST adhere to the policies and requirements outlined in the Endorser Policies and any additional policies defined by their Member entity.

**Off-boarding Policies:**

A Member-entity can set their additional policies to demote an individual from the role of Endorser.

### Governed Role Policies: Registered Entity

**General**

A Registered Entity is any Canadian Entity that has been provisioned a public DID:INDY:CANdy. The CANdy network has been primarily designed for use by enterprises, governments, non-profits, and other public-sector entities. A DID:INDY:CANdy(s) can also be provided to a Member's Trustee(s), Endorser(s), Steward(s), and the Board of Trustees.

Registered Entities that do not have an elevated role of Trustee or Endorser are referred to as non-privileged DIDs. 

A Trustee is responsible for provisioning entities with a DID:INDY:CANdy. 

Any transaction that a Registered Entity authors MUST be endorsed by an Endorser before it can be written to the ledger. Currently, Registered Entities can write updates to their DID Document without endorsement from the Endorser. 

The issuance of credentials that reference a credential definition registered with their DID:INDY:CANdy does not require any endorsement from any governed role type. 

Registered Entities can author the following transactions to the CANdy Ledger:
* Credential schemas
* Credential definitions
* Revocation Registry definitions
* Revocation Registry entries

Each transaction requires at least one signature by an Endorser before a transaction they authored can be written to the ledger. 

**On-boarding Requirements**

Each Member can set additional policies, procedures, and requirements for provisioning an entity with a DID:INDY:CANdy so long as they meet these minimum requirements:

* DID:INDY:CANdy DIDs can only be provided to entities that are registered Canadian enterprises, non-profits, government, or public-sector entities.
* DID:INDY:CANdy DIDs can only be provided to individuals that have been delegated the role of Trustee, Steward, or Endorser by their Jurisdiction.  
* Trustees coordinate the provisioning a DID:INDY:CANdy to an entity. All three of a Member's Trustees MUST vote in favor of provisioning the entity with a DID.

**Maintenance Requirements**

* Once an entity has been provisioned with a DID:INDY:CANdy it is not possible to remove the DID from the ledger. Members can determine what credential definitions an entity can be associated with but once the association has been made it cannot (currently) be reversed. 

**Off-boarding Requirements**

* Once an entity has been provisioned with a DID:INDY:CANdy it is not possible to remove the DID from the ledger. Members can determine what credential definitions an entity can be associated with but once the association has been made it cannot currently be reversed. 

### Governed Role Policies: Non-registered Ledger Reader

The CANdy Ledger is publicly available and can be queried and read by any individual or entity that wishes to do so. Ledger readers may be technical integrators that wish to resolve DIDs from the Ledger as well as retrieve credential schemas and credential definitions. Ledger readers are not required to have a DID:INDY:CANdy.

Because the CANdy Ledger is publicly available there are not any on-boarding, maintenance, or off-boarding requirements that this role-type needs to adhere to.

## Voting Methodology:

The following decisions MUST be decided on by votes from all the Trustees that participate in CANdy Board of Trustees. Each Trustee is entitled to a single vote and jurisdictions have no more than three votes in total, their required number of Trustees. 

| **Topic** | **Threshold** |
| -------- | -------- |
| Expand Membership to the CANdy Board of Trustee member to an additional Entity | 66% of Board of Trustee votes |
| Publish revisions to the Provisional Governance Framework | 66% of Board of Trustee votes |
| Change the Governing Entity from one Entity to an another | 66% of Board of Trustee votes |
| Onboard or offboard an additional Steward (node operator) | 66% of Board of Trustee votes |
| Onboard or offboard an node / peer from the CANdy network | 66% of Board of Trustee votes |

The following decisions MUST be decided on by votes from Trustees. Each Trustee is entitled to a single vote.

| **Topic** | **Threshold** |
| -------- | -------- |
| Onboard a new entity within to CANdy as a registered entity | 3 Trustee votes within a Member |
| Delegating a replacement Trustee for their Member entity | Members have the right to set their own policies and requirements for qualifying and nominating new Trustees |
| Delegating a replacement Endorser for their Member entity | Members have the right to set their own policies and requirements for qualifying and nominating new Endorsers |

## Technical Policies

### CANdy Technical Policies

Due to the provisional nature of this document, CANdy technical policies will be deferred to following the Hyperledge Indy best practices except where explicitly specified otherwise, and to be additionally added on to by the Technical Team implementing this framework.

// TODO Wade to provide sources

### Node Operator Technical Policies

The CANdy Board of Trustees recognizes that, currently, the performance of Indy Nodes begins to degrade after 25 nodes have been established.

* The network requires a minimum of 4 nodes to be operational
* Maximum number of nodes is 25 nodes (as per above)
* The addition of nodes SHOULD be controlled at a network level as to satisfy minimum/maximum node instances
* maintain accurate, publically available, contact information

Due to the provisional nature of this document, Node Operator technical policies will be deferred to following the Hyperledge Indy and Sovrin Network best practices except where explicitly specified otherwise, and to be additionally added on to by the Technical Team implementing this framework.

### Endorser Technical Policies

Each member (e.g. province) will own and operate their own Endorser service and have sovereignty over it.

An Endorser has the responsibility of technically enforcing the definition of who's transactions it may endorse as per the Endorser's list of responsibilities.

Due to the provisional nature of this document, Endorser technical policies will be created by the Technical Team implementing this framework, and further expanded by the member to which it belongs as required.

## Localization

This section covers the policies governing languages and translations for the GF, denoted by the [IETF BCP 47](https://en.wikipedia.org/wiki/IETF_language_tag) language tag to identify languages

### Official languages

The standard language for this governing framework is American English. 

// TODO FR and links to other languages

### Production of Translations

// TODO how to produce / manage translations

## Governing & Administrating Authority

The CANdy Provisional Governing Authority consists of a Board of Trustees, from participating Canadian Jurisdictions, that is responsible for the development and maintenance of the CANdy Provisional Governing Framework. Currently, the Governing Authority also acts as the Administering Authority for the CANdy Provisional Governing Framework. (has a DID and DID is embedded with GF)

The contact for petitioners and relying parties of this GF is
* Name ___________
* Title ____________
* Organization ___________
* Email ___________

## Terminology and Notation

Many commonly used terms can be defined in the Trust Over IP documentation:

[Glossary - General Trust over IP Terms](https://trustoverip.github.io/toip/glossary)

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119).