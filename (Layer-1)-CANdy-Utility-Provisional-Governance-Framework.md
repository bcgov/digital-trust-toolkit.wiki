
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
0.1 | May 24, 2022 | Initial page creation and set up | Andrei Saikouski, IBM
0.2 | May 30, 2022 | Page updates and minor revisions | Andrei Saikouski, IBM

# Primary Document
## Introduction
This governance framework document has been developed in accordance with the [Trust Over IP's Governance Metamodel Specification](https://trustoverip.org/permalink/ToIP-Governance-Metamodel-Specification-V1.0-2021-12-21.pdf).
This framework has been developed by select representatives from the provinces of British Columbia, Ontario, and Quebec in collaboration with IBM Consulting and others as an example Layer 1 governance framework for the CANdy Verifiable Credential Utility.

## Purpose
The purpose of this GF is to enable human and technical trust through the policies and procedures used to establish and operate the Governing Entity and the public CANdyDID utility 

## Objectives
The objectives of this Provisional Governance Framework are as follows:
- Support the initialization activities for *July 26th, 2022*
- Define a governing framework that will enable the creation of the CANdy Governing Entity and Governing Authority
- Reliably provide the information that is needed about the credential issuing service (government program) and the structure (definition) of credentials that are issued.
- Demonstrate draft governing framework in action through pilots following initialization of the CANdy utility
- Maintain provincial sovereignty over their jurisdictional administration, operation, and management of the CANdyledger and Registered Entities in accordance with the governance framework.

## Scope

### Governed Roles
The governed roles in the trust community are as follows:
- **Governing Authority:** The governing authority for the CANdy Network is made up of members from British Columbia, Ontario, and  Quebec and is responsible for the development and maintenance of the CANdy Provisional Governing Framework. Currently, the Governing Authority also acts  as the Administering Authority for the CANdy Provisional Governing Framework *(has a DID and DID is embedded with GF)*
- **Trustee:** Delegated authority that is responsible for the onboarding and management of Stewards and Endorsers and operations of the network (update auth roles, add / remove stewards & endorsers, manage network)
- **Steward / Node Operator:** Permissioned, technical operator of a CANdy peer that is responsible for initializing and maintaining a CANdy peer and submitting transactions to the ledger *(does not necessarily have a DID)*
- **Endorsers:** Type of node operator that is responsible for signing ledger transactions for DID document, schema, and credential definition events from known, trusted entities _(does not necessarily have a DID)_
- **Registered Entity:** made up of entities with a DID:CANdy – the entity could issue, hold, and  verify *(has DID)*
- **Ledger Readers:** made up of unregistered entities that can read the DID:CANdy to resolve DID documents *(does not have a DID)*

### Other Relevant Stakeholders
The following are other relevant stakeholders of the trust community:
- // todo

### Technical Summary
Item | Details
----- | ----------
Technical Protocol | The CANdyUtility is built to conform to the following standards and protocols: <br/>• HyperLedgerIndy v1.12.4 (or higher) <br/>• W3C DID Corev1.0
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
The Governing Entity shall only consist of representatives from provincial and federal Canadian government ministries / bodies. 
The CANdyProvisional Governing Entity is comprised of British Columbia, Ontario, and Quebec. 

***Pending Questions:***
Topic | Question
--- | -------
Onboarding Policies | • How do we agree or vote on adding a new entity (province)? <br/>• Are there different levels of membership within the Governing Entity (founder vs. non-founder) <br/>• Are there costs to join the CANdy entity?•Are there minimum requirements to be a member of the CANdy governing entity <br/>• What rights do Governing Entity members have within the network?
Maintenance Policies | • Are there ongoing policies that members need to adhere to? Is this done a yearly basis? What are the audit policies? <br/>• Are the maintenance commitments that must be met ongoing to remain a Governing Entiy Member? <br/>• Are there ongoing costs to join the CANdy entity?
Offboarding Policies | • How do we agree or vote on removing an entity from CANdy? <br/>• What is required to offboard a member?

### Member Management Policies: Trustees
***Pending Questions:***
Topic | Question
--- | -------
Onboarding Policies | • Provincial and Federal ministries that are part of the CANdy Governing Entity have the authority to determine who can run a node. <br/>• What are the qualifications and requirements to be a node operator? <br/>• How do we agree or vote on adding a new node operator by governing entity member? <br/>• Who bears the cost to maintain the nodes? <br/>• Are there minimum requirements to be a CANdy node operator? <br/>• What rights do Node Operators have within the CANdy network? <br/>• What responsibilities do Node Operators have within the CANdy network? (SLAs) <br/>• What SLAs or contractual requirements do Node Operators need to meet to provide a Node. <br/>• What are the requirements to establish a new Node?
Maintenance Policies | • Are there ongoing policies that Node Operators need to adhere to? Is this done on an annual basis? <br/>• Is there auditing of Node Operators? What are the audit policies? <br/>• Are there ongoing costs to be node operator?
Offboarding Policies | • Under what circumstances might a Node Operator be offboarded from CANdy? (can you get kicked out?) <br/>• How do we agree or vote on removing a Node Operator from CANdy? <br/>• What are the requirements to offboard a Node Operator? <br/>• What is required to decommission a node?

### Member Management Policies: Stewards / Node Operators
***Pending Questions:***
Topic | Question
--- | -------
Onboarding Policies | • Provincial and Federal ministries that are part of the CANdy Governing Entity have the authority to determine who can run a node. <br/>• What are the qualifications and requirements to be a node operator? <br/>• How do we agree or vote on adding a new node operator by governing entity member? <br/>• Who bears the cost to maintain the nodes? <br/>• Are there minimum requirements to be a CANdynode operator? <br/>• What rights do Node Operators have within the CANdy network?  <br/>• What responsibilities do Node Operators have within the CANdynetwork? (SLAs) <br/>• What SLAs or contractual requirements do Node Operators need to meet to provide a Node. <br/>• What are the requirements to establish a new Node?
Maintenance Policies | • Are there ongoing policies that Node Operators need to adhere to? Is this done on an annual basis? <br/>• Is there auditing of Node Operators? What are the audit policies? <br/>• Are there ongoing costs to be node operator?
Offboarding Policies | • Under what circumstances might a Node Operator be offboarded from CANdy? (can you get kicked out?) <br/>• How do we agree or vote on removing a Node Operator from CANdy? <br/>• What are the requirements to offboard a Node Operator? <br/>• What is required to decommission a node?

### Member Management Policies: Endorsers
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
Onboarding Policies | • What entities can read the ledger? (assuming publicly available to all) <br/>• What are the minimum requirements and qualifications to be a Ledger Reader <br/>• Are there costs to read the CANdyledger? (assume no) <br/>• Are there requirements to be a technical integrator with the CANdynetwork to read and resolve did documents and credential definitions? <br/>• What rights do Ledger Readers members have within the network? (assuming none other than the ability to read ledger)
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
| • What are the technical requirements for a CANdynode? |
| • What are the maintenance requirements for a CANdynode? |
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

## Governing Authority
The governing authority for the CANdy Network is made up of members from British Columbia, Ontario, and Quebec and is responsible for the development and maintenance of the CANdy Provisional Governing Framework. Currently, the Governing Authority also acts as the Administering Authority for the CANdy Provisional Governing Framework.

The contact for petitioners and relying parties of this GF is
* Name ___________
* Title ____________
* Organization ___________
* Email ___________

## Terminology and Notation
[Glossary - General Trust over IP Terms](https://trustoverip.github.io/toip/glossary)
