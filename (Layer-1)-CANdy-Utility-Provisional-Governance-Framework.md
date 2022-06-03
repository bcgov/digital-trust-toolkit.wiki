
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
This framework has been developed by select representatives from the provinces of British Columbia, Ontario, and Quebec in collaboration with IBM Consulting and others as an example Layer 1 governance framework for the CANdy Verifiable Credential Utility.

## Purpose
The purpose of this GF is to enable human and technical trust through the policies and procedures used to establish and operate the Governing Entity and the public CANdy DID utility 

## Objectives
The objectives of this Provisional Governance Framework are as follows:
* Support the initialization activities for *July 26th, 2022* launch of CANdy.
* Define a provisional governing framework that will enable the creation of the provisional CANdy Governing Entity and Governing Authority.
* Reliably provide the information that is needed about the credential issuing service (government program) and the structure (definition) of credentials that are issued.
* Demonstrate draft governing framework in action through pilots following initialization of the CANdy utility
* Maintain provincial sovereignty over their jurisdictional administration, operation, and management of the CANdy ledger and Registered Entities in accordance with the governance framework.
* Define the foundational rules & policies for operation of the CANdy network, and of the nodes on the network.
* Create and define member management policies that will encourage an increase in the number of trustees, stewards and endorsers to the network.

## Scope

### Governed Roles
The governed roles in the trust community are as follows:

* **Governing Authority Board of Trustees** – The CANdy Provisional Governing Authority consists of a Board of Trustees, from participating Canadian Provinces and Territories, that is responsible for the development and maintenance of the CANdy Provisional Governing Framework. Currently, the Governing Authority also acts as the Administering Authority for the CANdy Provisional Governing Framework. (has a DID and DID is embedded with GF)

* **Trustee** – Delegated authority that is responsible for the onboarding and management of Stewards and Endorsers and operation of the network (update, auth roles, add / remove stewards & endorsers, manage network) (required to have a DID.

* **Steward** / Node Operators – Permissioned, technical operator of a CANdy peer that is responsible for initializing and maintain a CANdy peer and submitting transactions to the ledger. (is not required to have a DID)

* **Endorsers** – Type of node operator that is responsible for signing ledger transactions for DID document, schema, and credential definition events from known, trusted entities. (is not required to have a DID)

* **Registered Entity** – made up of entities with a DID:CANdy – the entity could issue, hold, and verify (required to have a DID)

* **Ledger Readers** – made up of unregistered entities that can read the DID:CANdy to resolve DID documents (is not required to have a DID)


### Other Relevant Stakeholders
The following are other relevant stakeholders of the trust community:
* **Technical Integrators** - Technology solution providers that integrate with the CANdy ledger into their own solution.
* **Governing Entity** - The organization that is responsible for the administration of the governance framework and governed roles. 

### Guiding Principles
- // todo

### Technical Summary
Item | Details
----- | ----------
Technical Protocol | The CANdy Utility is built to conform to the following standards and protocols: <br/>• HyperLedgerIndy v1.12.4 (or higher) <br/>• W3C DID Corev1.0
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

### Member Management Policies: Governing Entity

**General Requirements:**
The CANdy Provisional Governing Entity (PGE) shall only consist of Trustees from provincial, territorial, and federal Canadian government entities. The PGE shall have a unique DID:CANdy DID and that DID shall be published in the CANdy Provisional Governing Framework (PGF).

The Provisional Governing Authority for CANdy is the CANdy Board of Trustees - this board is chaired by the collective number of individuals that have been duly delegated as Trustees from their respective province. Participating provinces are required to have a minimum and maximum of three Trustees, the minimum number of approvals required to write a transaction to the ledger. 

Collectively, the Trustees make up the CANdy Board of Trustees which adminstrate the operation and evolution of the CANdy provisional governance entity, framework, and network.

**Responsibilities**
The responsibilities of the CANdy Governing Authority are to: 
* Publish and maintain the Governance Framework in accordance with its Purpose, Objectives, and Guiding Principles
* Delegate authority and responsibility to entities and teams for the administration and operation of the CANdy network
* Provide oversight to delegated authorities as to ensure to its stakeholders that the CANdy network is being operated and used in accordance with the CANdy Provisional Governing Framework. 
* Members of the CANdy Provisional Governing Entity are wholly responsible for any costs derived from hosting and operating nodes; and their participation as Trustees and in the CANdy network.

**Onboarding Policies:**
* How do we agree on adding a new entity (province) as a participant in the governing entity with Trustees

**Maintenance Policies:**

**Offboarding Policies:**
* How does a participating member elect to offboard themselves from CANdy?
* What is the process to off-board a province from the CANdy board of trustees and network as Trustees and possibly as Operators? 
* 

**Voting Policies**
Trustees can vote on the following:
* Writing (on-boarding) a DID:INDY:CANdy for a Registered Entity to the CANdy network. 
* Expansion of the CANdy Board of Trustees to another Canadian Provinces or Territory. 

Voting Methodology:
* Provinces are entitled to a minimum and maximum of 3 Trustees and Votes on the CANdy Board of Trustees. 


***Pending Questions:***
Topic | Question
--- | -------
Onboarding Policies | • How do we agree or vote on adding a new entity (province)? <br/>• Are there different levels of membership within the Governing Entity (founder vs. non-founder) <br/>• Are there costs to join the CANdy entity?•Are there minimum requirements to be a member of the CANdy governing entity <br/>• What rights do Governing Entity members have within the network?
Maintenance Policies | • Are there ongoing policies that members need to adhere to? Is this done a yearly basis? What are the audit policies? <br/>• Are the maintenance commitments that must be met ongoing to remain a Governing Entiy Member? <br/>• Are there ongoing costs to join the CANdy entity?
Offboarding Policies | • How do we agree or vote on removing an entity from CANdy? <br/>• What is required to offboard a member?

### Member Management Policies: Trustees

**General Requirements:**
Trustee is a role that can be assigned to a named delegate's DID:INDY:CANdy. Trustees participates as voting members in the CANdy Board of Trustees and are responsible for the administration and operation of their province's participation in CANdy. 

Participating provinces are required to have a minimum and maximum of three Trustees, the minimum number of approvals required to write a transaction to the ledger. Trustees can only onboard and administrate Registered Entities, Stewards, and other Trustees within their jurisdiction.

**Responsibilities**
The responsibilities of Trustees are to: 
* Participate as a voting member of the CANdy Board of Trustees
* Participate as a voting member in the addition and on-boarding of new Canadian government entities as Registered Entities on the CANdy network. 
* Facilitate the on-boarding of new Node Operators as Stewards to CANdy
* Permission individuals to act as Endorsers on CANdy
* Administrate overall CANdy network activities and coordinate with their Provincial teams
* Inform the CANdy Board of Trustees about the onboarding of new Stewards and Registered Entities, and change of Trustees. 

**Onboarding Policies:**
Requirements to be on-boarded as a Trustee are:
* The individual must be actively employed or contracted with a participating province or territory
* Trustees must have a unique DID:INDY:CANdy to which the role of Trustee will be assigned.

The process to elevate / promote the role of a DID:CANdy from Registered Entity to Trustee is:
* placeholder
* placeholder

**Maintenance Policies:**
To maintain status as a Trustee, the named delegate must:
* Remain actively employed or contracted with a participating Province or Territory. 

**Offboarding Policies:**
* Participating Provinces have the right to identify and delegate the role of Trustee from individual to another as they determine best as long as they consistently maintain the required number of 3 Trustees for their Province. 

The process to demote the role of a DID:CANdy from a Trustee to a non-role holding Registered Entity is:
* placeholder
* placeholder

**Voting Policies**
Trustees can vote on the following:
* Writing (on-boarding) a DID:INDY:CANdy for a Registered Entity to the CANdy network. 
* Expansion of the CANdy Board of Trustees to another Canadian Provinces or Territory. 

Voting Methodology:
* Provinces are entitled to a minimum and maximum of 3 Trustees and Votes.
* Three votes are required to onboard Stewards and Endorsers to CANdy.

***Pending Questions:***
Topic | Question
--- | -------
Onboarding Policies | • Provincial and Federal ministries that are part of the CANdy Governing Entity have the authority to determine who can run a node. <br/>• What are the qualifications and requirements to be a node operator? <br/>• How do we agree or vote on adding a new node operator by governing entity member? <br/>• Who bears the cost to maintain the nodes? <br/>• Are there minimum requirements to be a CANdy node operator? <br/>• What rights do Node Operators have within the CANdy network? <br/>• What responsibilities do Node Operators have within the CANdy network? (SLAs) <br/>• What SLAs or contractual requirements do Node Operators need to meet to provide a Node. <br/>• What are the requirements to establish a new Node?
Maintenance Policies | • Are there ongoing policies that Node Operators need to adhere to? Is this done on an annual basis? <br/>• Is there auditing of Node Operators? What are the audit policies? <br/>• Are there ongoing costs to be node operator?
Offboarding Policies | • Under what circumstances might a Node Operator be offboarded from CANdy? (can you get kicked out?) <br/>• How do we agree or vote on removing a Node Operator from CANdy? <br/>• What are the requirements to offboard a Node Operator? <br/>• What is required to decommission a node?

### Member Management Policies: Stewards 

**General Requirements**
Steward is a title given to entities that are CANdy Node Operators and are not required to have a DID:INDY:CANdy. Any Canadian entity can act as a Steward so long as they have been duly approved to be a Node Operator and continually adhere to the policies for Stewards. 

**Onboarding Policies:**
Stewards must having the voting approval from 3 Trustees within their province to become a CANdy Node Operator.  

**Maintenance Policies:**
* Stewards are responsible for the cost of installing, operating, and maintaining CANdy nodes, infrastructure, and technical teams.
* Stewards must adhere to the policies and requirements outlined in the Node Operator Technical Policies.

**Offboarding Policies:**
A Province's Trustees can vote to offboard an entity within their jurisdiction as Steward from CANdy with three votes. 

***Pending Questions:***
Topic | Question
--- | -------
Onboarding Policies | • Provincial and Federal ministries that are part of the CANdy Governing Entity have the authority to determine who can run a node. <br/>• What are the qualifications and requirements to be a node operator? <br/>• How do we agree or vote on adding a new node operator by governing entity member? <br/>• Who bears the cost to maintain the nodes? <br/>• Are there minimum requirements to be a CANdynode operator? <br/>• What rights do Node Operators have within the CANdy network?  <br/>• What responsibilities do Node Operators have within the CANdynetwork? (SLAs) <br/>• What SLAs or contractual requirements do Node Operators need to meet to provide a Node. <br/>• What are the requirements to establish a new Node?
Maintenance Policies | • Are there ongoing policies that Node Operators need to adhere to? Is this done on an annual basis? <br/>• Is there auditing of Node Operators? What are the audit policies? <br/>• Are there ongoing costs to be node operator?
Offboarding Policies | • Under what circumstances might a Node Operator be offboarded from CANdy? (can you get kicked out?) <br/>• How do we agree or vote on removing a Node Operator from CANdy? <br/>• What are the requirements to offboard a Node Operator? <br/>• What is required to decommission a node?

### Member Management Policies: Endorsers
**General Requirements**
Endorser is a role that can be assigned to a named delegate's unique DID:INDY:CANdy. 

Endorsers participates as XXXX and are responsible for XXX in CANdy. 

Provinces are required to have minimum of one endorser and there is no maximum.

**Onboarding Policies:**
Endorsers must having the voting approval from 3 Trustees within their province to become an Endorser. 

**Maintenance Policies:**
* Endorsers are responsible for the cost of installing, operating, and maintaining CANdy nodes, infrastructure, and technical teams.
* Endorsers must adhere to the policies and requirements outlined in the Endorser Policies.

**Offboarding Policies:**
A Province's Trustees can vote to offboard an entity within their jurisdiction as Endorser from CANdy with three votes. 

***Pending Questions:***
Topic | Question
--- | -------
Onboarding Policies | • Provincial and Federal ministries that are part of the CANdy Governing Entity have the authority to determine who can run a node. <br/>• What are the qualifications and requirements to be a node operator? <br/>• How do we agree or vote on adding a new node operator by governing entity member? <br/>• Who bears the cost to maintain the nodes? <br/>• Are there minimum requirements to be a CANdy node operator? <br/>• What rights do Node Operators have within the CANdynetwork? <br/>• What responsibilities do Node Operators have within the CANdynetwork? (SLAs) <br/>• What SLAs or contractual requirements do Node Operators need to meet to provide a Node. <br/>• What are the requirements to establish a new Node?
Maintenance Policies | • Are there ongoing policies that Node Operators need to adhere to? Is this done on an annual basis? <br/>• Is there auditing of Node Operators? What are the audit policies? <br/>• Are there ongoing costs to be node operator?
Offboarding Policies | • Under what circumstances might a Node Operator be offboarded from CANdy? (can you get kicked out?) <br/>• How do we agree or vote on removing a Node Operator from CANdy? <br/>• What are the requirements to offboard a Node Operator? <br/>• What is required to decommission a node?

### Member Management Policies: Registered Entities
***Pending Questions:***
Topic | Question
--- | -------
Onboarding Policies | • What types of entities can be onboarded to CANdy and provided a DID? (issuers, holders, verifiers, companies, governments, individuals, foreign governments, etc.) <br/>• What are the requirements and qualifications to be onboarded to CANdy? <br/>• What is the process to agree or vote on additinga new registered entity? <br/>• Who can onboard a registered entity? (is this done by the node operator or the governing entity?) <br/>• Are there different levels of membership for registered entities? <br/>• Are there identity verification policies that are required before onboarding an entity? <br/>• Are there costs to the registered entity to be registered on CANdy? <br/>• What rights do registered entities have within the network?  <br/>• What actions can a registered entity take on the CANdy ledger? 
Maintenance Policies | • What are the acceptable uses of the CANdy network for a registered entity? <br/>• Are there ongoing policies that registered entities need to adhere to? <br/>• Are there ongoing costs to stay a member the CANdyentity? <br/>• Who can updated a registered entity’s DID document? 
Offboarding Policies | • In what scenarios might a registered entity be offboarded from the CANdynetwork? <br/>• How do we agree or vote on removing an entity from CANdy? <br/>• What is required to offboard a registered entity?

### Member Management Policies: Ledger Readers
***Pending Questions:***
Topic | Question
--- | -------
Onboarding Policies | • What entities can read the ledger? (assuming publicly available to all) <br/>• What are the minimum requirements and qualifications to be a Ledger Reader <br/>• Are there costs to read the CANdy ledger? (assume no) <br/>• Are there requirements to be a technical integrator with the CANdy network to read and resolve did documents and credential definitions? <br/>• What rights do Ledger Readers members have within the network? (assuming none other than the ability to read ledger)
Maintenance Policies | • Are there ongoing policies that members need to adhere to? Is this done a yearly basis? What are the audit policies? <br/>• Are the maintenance commitments that must be met ongoing to remain a Ledger Reader? <br/>• Are there ongoing costs to be a ledger reader? <br/>• What are the acceptable terms of use to be a Ledger Reader? 
Offboarding Policies | • How do we agree or vote on removing an entity from CANdy? (assume this is not actually possible as ledger is public.) <br/>• What is required to offboard a member? <br/>• Is there a mechanism to prevent someone from accessing the ledger if they are a bad actor / offboarded?

### Voting Methodology
- // todo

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
The CANdy Provisional Governing Authority consists of a Board of Trustees, from participating Canadian Provinces and Territories, that is responsible for the development and maintenance of the CANdy Provisional Governing Framework. Currently, the Governing Authority also acts as the Administering Authority for the CANdy Provisional Governing Framework. (has a DID and DID is embedded with GF)

The contact for petitioners and relying parties of this GF is
* Name ___________
* Title ____________
* Organization ___________
* Email ___________

## Terminology and Notation
[Glossary - General Trust over IP Terms](https://trustoverip.github.io/toip/glossary)

