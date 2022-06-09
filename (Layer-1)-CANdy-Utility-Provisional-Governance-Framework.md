
# Document Information
## Authors
- John Kirby, IBM, [@JohnKirbyIBM](https://github.com/JohnKirbyIBM)
- Andrei Saikouski, IBM [@andreisaikouski](https://github.com/andreisaikouski)

## Contributors
- Kyle Robinson [@krobinsonca](https://github.com/krobinsonca) (British Columbia)
- David Stirling, IBM
- John Ouilette, IBM
- Philippe Foucault (Quebec)
- Aisosa Ebomoyi (Ontario)
- Charles Macpherson (British Columbia)
- Donato Coladipietra (Ontario)
- Marco Rompré (Quebec)
- Nancy Norris (British Columbia)
- Oliver Jones (British Columbia)
- Philippe Bourque (Quebec)
- Sylvain Martel (Quebec)
- Wade Barnes

## Revision History
Version | Date | Revisions | Author
--- | ---- | --------- | ----
0.1 | May 24, 2022 | Initial page creation and set up | Andrei Saikouski, IBM
0.2 | May 30, 2022 | Page updates and minor revisions | Andrei Saikouski, IBM
0.3 | May 31, 2022 | Addition of content to member management sections| John Kirby, IBM

# Primary Document
## Introduction
This governance framework document has been developed in accordance with the [Trust Over IP's Governance Metamodel Specification](https://trustoverip.org/permalink/ToIP-Governance-Metamodel-Specification-V1.0-2021-12-21.pdf).
This framework has been developed by select representatives from the jurisdictions of British Columbia, Ontario, and Quebec in collaboration with IBM Consulting and others as an example Layer 1 governance framework for the CANdy Verifiable Credential Utility.

## Purpose
The purpose of CANdy Provisional Governance Framework is to enable human and technical trust through the policies and procedures used to establish and operate the Governing Entity and the public CANdy DID utility. 

## Objectives

The objectives of this Provisional Governance Framework are as follows:
* Support the initialization activities for *July 26th, 2022* launch of CANdy.
* Define a provisional governing framework that will enable the creation of the provisional CANdy Governing Entity and Governing Authority.
* Reliably provide the information that is needed about the credential issuing service (government program) and the structure (definition) of credentials that are issued.
* Support pilots following initialization of the CANdy utility and demonstrate the applicability of this governance framework to real-world use-cases. 
* Maintain sovereignty over each Jurisdiction's administration, operation, and management of the CANdy ledger and Registered Entities in accordance with the governance framework.
* Define the foundational rules & policies for operation of the CANdy network and its nodes.
* Create and define member management policies that will encourage an increase in the number of participating Jurisdictions, node operators, and registered entities on the CANdy network. 

## Scope

### Governed Roles

The governed roles in the CANdy trust community are as follows:

* **Jurisdictions** – Canadian Provinces, Territories, and Federal government entities that participate in the Provisional CANdy Administrating Authority are referred to as Jurisdictions. Each participating Jurisdiction is entitled to three Trustees that can participate and vote in the governance of the CANdy Governing Entity and can provision entities that reside within their Jurisdiction with a DID:CANdy. Jurisdictions do not have a DID:CANdy.

* **CANdy Board of Trustees** – The CANdy Board of Trustees is the Provisional Governing Authority for CANdy. The CANdy Board of Trustees consists of Trustees (i.e.,individuals nominated from participating Canadian Jurisdictions), and is responsible for the development and maintenance of the CANdy Provisional Governing Framework. Currently, the Governing Authority also acts as the Administering Authority for the CANdy Provisional Governing Framework. The CANdy Board of Trustees has a DID:CANdy and its DID is embedded within the Governance Framework.

* **Trustee** – Trustees are individuals delegated by Jurisdictions that are responsible for the on-boarding and management of Stewards and Endorsers and operation of the network. Trustees also participate in the governance of the CANdy governing through the CANdy Board of Entity. Trustees have a DID:CANdy.

* **Steward** – Stewards are technical node operators for CANdy peers and are responsible for initializing and maintaining their CANdy peers and submitting transactions to the ledger. Stewards are not required to have a DID:CANdy. 

* **Endorsers** – Endorser is a role that is responsible for endorsing ledger transactions for DID documents, schemas, and credential definition transaction from registered entities. Endorsers are required to have a DID:CANdy. 

* **Registered Entity** – RRegistered entities are any entity that has a DID:CANdy. DID:CANdy has been primarily designed for use by enterprises, governments, and non-profits. Trustees and Endorsers can also have DID:CANdy’s, but individuals other than those participating in the operation and governance of CANdy cannot have a DID:CANdy.

* **Non-registered Ledger Readers** – The CANdy Ledger is publicly available and any individual or entity can query and read the ledger without authorization or additional privileges. Ledger readers are not required to have a DID:CANdy. 


### Other Relevant Stakeholders

The following are other relevant stakeholders of the trust community:
* **Technical Integrators** - Technology solution providers that integrate with the CANdy ledger into their own solution.
* **Governing Entity** - The organization that is responsible for the administration of the governance framework and governed roles. 

### Guiding Principles

- // todo

### Technical Summary

The CANdy Utility is built to conform to the following standards and protocols:

Item | Details
----- | ----------
Technical Protocol |  <br/>• HyperLedgerIndy v1.12.4 (or higher) <br/>• W3C DID Corev1.0
DID Method | `DID:INDY:CANdy:` v1.13.x (depends on release status on July 26, 2022)
Utility Supporters | Anyone using the published `DID:INDY:CANdy` universal resolver can resolve a `DID:INDY:CANdy` DIDDoc
Verifiable Credential Supporters | AnonCreds 1 *(Current State)* (JSON) <br/>W3V Verifiable Credentials JSON-LD *(future)*
Supported Revocation Protocol | INDY Revocation specification as per [documentation](https://hyperledger-indy.readthedocs.io/projects/hipe/en/latest/text/0011-cred-revocation/README.html)
Interoperability Profiles | • `DID:INDY:CANdy` DIF Universal Resolver <br/>• `DID:INDY`
Identity Primitives | • BLS-Signature <br>• X25519 <br/>• ED25519

### Out of Scope

- // todo

## Member Management and Voting Policies

### Member Hierarchy
The following is a *draft* overview of the member hierarchy for the Provisional Governing Entity

![Member Hierarchy Overview for the Provisional Governing Entity](https://github.com/bcgov/bc-vcpedia/blob/wiki-assets/images/Member%20Hierarchy%20Overview%20for%20the%20Provisional%20Governing%20Entity.png?raw=true)

### Member Management Policies: Jurisdictions

**General**

Canadian Provinces, Territories, and Federal government entities that participate in the Provisional CANdy Administrating Authority are referred to as Jurisdictions. Each participating Jurisdiction is entitled to three Trustees that can participate and vote in the governance of the CANdy Governing Entity and can provision entities that reside within their Jurisdiction with a DID:CANdy. Jurisdictions do not have a DID:CANdy.

Jurisdictions can:
* Nominate individuals from their Jurisdiction to participate in the CANdy Board of Trustees as Trustees
* Nominate individuals from their Jurisdiction to act as Endorsers
* Run and manage Stewards with approval from the Board of Trustees

**On-boarding Requirements**

CANdy Governing Board Membership can only be offered to an additional Jurisidction with a majority vote from the Board of Trustees. 

**Maintenance Requirements**

**Off-boarding Requirements**

Jurisdictions can elect to remove themselves from the Board of Trustees. If a Jurisdiction elects to do this, they must present a plan to decommission or transfer their nodes in accordance with the Technical Policies and must demote the role of their Trustees and Endorsers. 

### Member Management Policies: Board of Trustees

**General**

The CANdy Provisional Governing Entity (PGE) is the entity that is responsible for the governance and operation of the CANdy network. The PGE shall have a unique DID:CANdy DID and that DID shall be published in the CANdy Provisional Governing Framework (PGF).

The Provisional Governing Authority for the CANdy Provisional Governing Entity is the CANdy Board of Trustees - this board is chaired by the cumulative number of individuals that have been duly delegated as Trustees from their JJurisdictions. The Board of Trustees shall only consist of Trustees aligned to a participating Canadian Provincial, Territorial, or Federal Canadian government entity. Participating Jurisdictions are required to have three active Trustees.

Collectively, the Trustees make up the CANdy Board of Trustees which administrate the operation and evolution of the CANdy Provisional Governance Entity, Framework, and Network. Jurisdictions participating in the CANdy Governing Entity are responsible for any costs incurred through their participation.


**Responsibilities**

The responsibilities of the CANdy Governing Authority are to: 
* Publish and maintain the Governance Framework in accordance with its Purpose, Objectives, and Guiding Principles
* Delegate authority and responsibility to entities and teams for the administration and operation of the CANdy network
* Provide oversight to delegated authorities as to ensure to its stakeholders that the CANdy network is being operated and used in accordance with the CANdy Provisional Governing Framework. 
* Members of the CANdy Provisional Governing Entity are wholly responsible for any costs derived from hosting and operating nodes; and their participation as Trustees and in the CANdy network.

**On-boarding Policies:**

* The CANdy Board of Trustees can be expanded to additional Canadian Jurisdictions by a majority vote specified in the Voting Methodology section. 
* Once the Board of Trustee membership has been expanded to an additional Canadian Jurisdiction, the Trustees from that Jurisdiction shall be provided a DID:CANdy with the role of 'Trustee.'

**Maintenance Policies:**

* Jurisdictions must maintain three active Trustee delegates.

**Off-boarding Policies:**

* If a Jurisdiction elects to no longer participate in the CANdy Governing Entity, then their delegated Trustees will be demoted to non-privileged DIDs.

### Member Management Policies: Trustees

**General**

Trustee is a role that can be assigned to a named delegate's DID:INDY:CANdy. Trustees participates as voting members in the CANdy Board of Trustees and are responsible for the administration and operation of their Jurisdiction's participation in CANdy. Each Jurisdiction can nominate and delegate any individual to the role of Trustee so long as they meet the Trustee on-boarding requirements.

Participating Jurisdictions are required to have three Trustees at all times. Trustees can only onboard and administrate Registered Entities, Stewards, and other Trustees within their Jurisdiction.

In the instance that a Trustee no longer meets the requirements to be a Trustee, the Jurisdiction should demote the individual's DID so that it has no Trustee privileges assigned to it and begin to identity a new Trustee.

**Responsibilities**

The responsibilities of Trustees are to: 
* Participate as a voting member of the CANdy Board of Trustees
* Participate as a voting member in the addition and on-boarding of new Canadian government entities as Registered Entities on the CANdy network. 
* Facilitate the on-boarding of new Node Operators as Stewards to CANdy
* Permission individuals to act as Endorsers on CANdy
* Administrate overall CANdy network activities and coordinate with their Jurisdiction's teams
* Inform the CANdy Board of Trustees about the on-boarding of new Stewards and Registered Entities, and if any change of Trustees. 

**On-boarding Policies:**

Each Jurisdiction has the right to set their own policies and procedures for qualifying and nominating its Trustees to the CANdy Board of Trustees. The CANdy Provisional Governing Frameworks sets minimum requirements for Trustees that all jurisdictions shall adhere to.

Requirements to be on-boarded as a Trustee are:
* The individual must be actively employed or contracted with a participating Jurisdiction.
* Trustees must have a unique DID:INDY:CANdy to which the role of Trustee will be assigned.

The process to elevate / promote the role of a DID:CANdy from Registered Entity to Trustee is:
* placeholder
* placeholder

**Maintenance Policies:**

Each Jurisdiction has the right to set their own policies and procedures for any requirements to maintain the role of Trustee on the CANdy Board of Trustees.

To maintain status as a Trustee, the named delegate must:
* Remain actively employed or contracted with a participating Jurisdiction. 

**Off-boarding Policies:**

Each Jurisdiction has the right to set their own policies and procedures for when an individual may be off-boarded as Trustee from the CANdy Board of Trustees.

The process to demote the role of a DID:CANdy from a Trustee to a non-role holding Registered Entity is:
* placeholder
* placeholder

### Member Management Policies: Stewards 

**General**

Steward is a title given to entities that are CANdy Node Operators and are not required to have a DID:INDY:CANdy. Any Canadian entity can act as a Steward so long as they have been voted in to be a Node Operator by the CANdy Board of Trustees and continually adhere to the policies for Stewards. 

The CANdy Board of Trustees recognizes that, currently, the performance of Indy Nodes begins to degrade after 25 nodes have been established.

**On-boarding Policies:**

The addition and removal of Stewards and Nodes from the CANdy network can affect the performance, resilience, and data integrity for all members. 

If a Jurisdiction wants to onboard an additional Steward or Node to the network, the Jurisdiction must bring it to a vote. The addition of Stewards or Nodes to the network requires 66% of the CANdy Board of Trustees to vote in favor of the proposal.

**Maintenance Policies:**

* The Jurisdictions that is responsible for the Steward is responsible for the cost of installing, operating, and maintaining any nodes, infrastructure, or technical teams.
* Stewards must adhere to the policies and requirements outlined in the Node Operator Technical Policies.

**Off-boarding Policies:**

The addition and removal of Stewards and Nodes from the CANdy network can affect the performance, resilience, and data integrity for all members. 

If a Jurisdiction wants to off-board a  Steward or Node from the network that it is responsible for, the Jurisdiction must bring it to a vote to the CANdy Board of Trustees. The removal of Stewards or Nodes to the network requires 66% of the CANdy Board of Trustees to vote in favor of the proposal.

When off-boarding a Steward or Node from the network, the Board of Trustees should confirm that the Steward or Node(s) are not the sole record of the network's Genesis files. 

### Member Management Policies: Endorsers

**General Requirements**

Endorser is a role that can be assigned to a named delegate's unique DID:INDY:CANdy. Endorsers are responsible for endorsing transactions authored by Registered Entities. Only once a transaction has been endorsed by an Endorser, the transaction author (Registered Entity) can write the transaction the ledger. Endorsement is the centralized decision-making process for what a Jurisdiction allows to be written to the ledger. 

Jurisdictions are required to have at least one endorser and each Jurisdiction has the right set their own policies and criteria for when their Endorser will endorse a transaction. Transactions require at least one endorsement before they can be written to the ledger.

Endorsers can endorse the following transaction types on the CANdy ledger:
* DID:CANdy writes
* Schemas
* Credential Definitions
* Revocation registries and writes
* Trustee Promotion / Demotion

**On-boarding Policies:**

Jurisdictions can set their own policies to promote an individual as an Endorser.

**Maintenance Policies:**

* Jurisdictions are responsible for the cost of installing, operating, and maintaining CANdy nodes, infrastructure, and technical teams that they are responsible for..
* Endorsers must adhere to the policies and requirements outlined in the Endorser Policies and any policies defined by their Jurisdiction.

**Off-boarding Policies:**

A Jurisdiction's Trustees can set their own policies to demote an individual from the role of Endorser.

### Member Management Policies: Registered Entities

**General**

Registered Entities are any Canadian Entity that has been provisioned a DID:CANdy. Trustees are responsible for provisioning entities with a DID:CANdy. Registered Entities that do not have an elevated role of Trustee or Endorser are referred to as non-privileged DIDs.

DID:CANdy has been primarily designed for usage by enterprises, governments, non-profits, and other business-type entities. DID:CANdy DIDs can also be provided to a Jurisdiction's delegated Trustee or Endorser.

Any transaction that a non-privileged DID:CANdy entity authors must be endorsed by an Endorser before they can write the transaction to the ledger. Currently, Registered Entities can write updates to their DID Document with endorsement from the Endorser. 

The issuance of credentials that reference a credential definition registered with their DID:CANdy do not require any endorsement from any governed role type. 

Registered Entities can author the following transactions to the CANdy Ledger:
* Credential schemas
* Credential definitions
* Revocation index updates

Each transaction requires at least one signature by an Endorser before the transaction be written to the ledger. 

**On-boarding Requirements**

Each Jurisdiction has the right to set their own policies, procedures, and requirements for provisioning an entity with a DID:CANdy so long as they meet these minimum requirements:

* DID:CANdy DIDs can only be provided to entities that are registered Canadian enterprise or government entities.
* DID:CANdy DIDs can only be provided to individuals that have been delegated the role of Trustee or Endorser by their Jurisdiction.  
* Trustees coordinate the provisioning a DID:CANdy to an entity. All three Trustees within a jurisdiction must vote in favor of provisioning the entity with a DID.

**Maintenance Requirements**

* Once an entity has been provisioned with a DID:CANdy it is not possible to remove the DID from the ledger. Jurisdictions have the right to determine what credential definitions an entity can be associated with but once the association has been made it cannot (currently) be reversed. 

**Off-boarding Requirements**

* Once an entity has been provisioned with a DID:CANdy it is not possible to remove the DID from the ledger. Jurisdictions have the right to determine what credential definitions an entity can be associated with but once the association has been made it cannot currently be reversed. 

### Member Management Policies: Non-registered Ledger Readers

The CANdy Ledger is publicly available and can be queried and read by any individual or entity that wishes to do so. Ledger readers may be technical integrators that wish to resolve DIDs from the Ledger as well as retrieve credential schemas and credential definitions.

Because the CANdy Ledger is publicly available there are not any on-boarding, maintenance, or off-boarding requirements that this role-type needs to adhere to.

## Voting Methodology:

The following decisions must be decided on by votes from the all the Trustees that participate in CANdy Board of Trustees. Each Trustee is entitled to a single vote and jurisdictions have no more than three votes in total, their required number of Trustees. 

| **Topic** | **Threshold** |
| -------- | -------- |
| Expand CANdy Board of Trustee member to include an additional Jurisdiction | 66% of Board of Trustee votes |
| Publish revisions to the Provisional Governance Framework | 66% of Board of Trustee votes |
| Change the Governing Entity from on Entity to an another | 66% of Board of Trustee votes |
| Onboard or offboard an additional Steward (node operator) | 66% of Board of Trustee votes |
| Onboard or offboard an node / peer from the CANdy network | 66% of Board of Trustee votes |

The following decisions must be decided on by votes from Trustees. Each Trustee is entitled to a single vote.

| **Topic** | **Threshold** |
| -------- | -------- |
| Onboard a new entity within a Jurisdiction to CANdy as a registered entity | 3 Trustee votes within a Jurisdiction |
| Delegating a replacement Trustee for a Jurisdiction | Jurisdictions have the right to set their own policies and requirements for qualifying and nominating new Trustees |
| Delegating a replacement Endorser for a Jurisdiction | Jurisdictions have the right to set their own policies and requirements for qualifying and nominating new Endorsers |

## Technical Policies

### CANdy Technical Policies
***Pending Questions:***
| Question |
| -------- |
| • What are the policies and processes to support new versions of CANdy's underlying technology standards? |
| • What are the policies for maintaining alignment between different versions of CANdy or its underlying technology standards? | 
| • What are the policies and processes to support existing (historical) technology standards in place? |
| • What are the policies to sunset / deprecate legacy technology standards / versions of CANdy? |
|• What are the versioning requirements for Node Operators? Do operators need to support specific or range of versions? |

### Node Operator Technical Policies
***Pending Questions:***
| Question |
| -------- |
| • What SLAs or contractual requirements do Node Operators need to meet to provide a Node? |
| • What are the requirements to establish a new Node? |
| • What are the initialization requirements when establishing a new node? |
| • What are the Technical & Organizational Measures (TOMs) for implementing a node? |
| • What are the security requirements to implement and operate a node? |
| • What are the technical requirements for a CANdy node? |
| • What are the maintenance requirements for a CANdy node? |
| • What is the process to decommission a node? |
| • What are the versioning requirements for Node Operators? Do operators need to support specific or range of versions? |

### Endorser Technical Policies
***Pending Questions:***
| Question |
| -------- |
| • What SLAs or contractual requirements do Endorses need to meet? |
| • What are the requirements to establish a new Endorser? |
| • What are the initialization requirements when establishing a new Endorser? |
| • What are the Technical & Organizational Measures (TOMs) for implementing a Endorser? |
| • What are the security requirements to implement and operate a new Endorser? |
| • What are the technical requirements, if any, for a CANdy Endorser? |
| • What are the maintenance requirements for a CANdy node? |
| • What is the process to remove / decommission an Endorser? |

## Localization
- The standard language for this governing framework is American English. 

## Governing & Administrating Authority
The CANdy Provisional Governing Authority consists of a Board of Trustees, from participating Canadian Jurisdictions, that is responsible for the development and maintenance of the CANdy Provisional Governing Framework. Currently, the Governing Authority also acts as the Administering Authority for the CANdy Provisional Governing Framework. (has a DID and DID is embedded with GF)

The contact for petitioners and relying parties of this GF is
* Name ___________
* Title ____________
* Organization ___________
* Email ___________

## Terminology and Notation
[Glossary - General Trust over IP Terms](https://trustoverip.github.io/toip/glossary)

