# Primary Document
## Introduction
This governance document has been developed in accordance with the [Trust Over IP's Governance Metamodel Specification](https://trustoverip.org/permalink/ToIP-Governance-Metamodel-Specification-V1.0-2021-12-21.pdf).
This governance document has been developed by the Mines Digital Trust team as an example Layer 4 governance document for the Traction Showcase example (Alice/Faber/Acme).

## Terminology and Notation
[Glossary - General Trust over IP Terms](https://trustoverip.github.io/toip/glossary)

## Localization
1. The standard language for this document is American English. 

## Governing Authority
**ACME Corporation** is the governing authority and party legally responsible for developing, maintaining and implementing the Governance Framework.

The contact for petitioners and relying parties of this GF is
* Name: Mines Digital Trust team
* Title ____________
* Organization ___________
* Email minesdigitaltrust@gov.bc.ca

## Purpose
This governance document outlines all Verifiable Credentials exchanges that have been integrated with the ACME Recruitment application. Note that the ACME Recruitment application is a demonstration integration in the Traction Showcase (Alice/Faber/Acme).
ACME Recruitment is a web application used for managing the intake of job applicants to ACME corporation. The Educational Degree Credential (and potentially other credentials in the future) are verified during the processing of background checks on applicants.

## Scope
The GF covers the following components:

### Key Roles
* Recruiter: A primary user of the ACME Recruitment application. This person connects to applicants and requests education credentials from applicants. 
* Applicant: A person who has applied for a job with ACME Corp.
* Educational Institution: An organization where the applicant received educational credentials from.

### Key Processes
#### Create Connection with Applicant
1. Create Applicant record
1. Enter the Wallet ID
1. Click the "Send Invitation" button
1. The Applicant will receive a request to connect in their wallet

#### Request Educational Credentials
* Once the invitation has been sent to the Applicant
1. Select the Applicant record
1. Click the "Request Educational Credentials" button
1. The Applicant will receive a request to send their credentials

#### Review Educational Credentials
* Once the Applicant has sent the Education Credentials
1. Select the Applicant record
1. Click the "View Education Credentials" button
1. The system will display the details of the credentials (Details include issuing institution, degree and date)

### Key Trust Decisions
The trust decisions made under this GF are the qualification and determination of the Governing Authority. 

#### Trusted Issuers
The list of Trusted Issuers of the Educational Degree credential is available at: [Directory of Educational Institutions in Canada](https://www.cicic.ca/868/search_the_directory_of_educational_institutions_in_canada.canada)
| Issuer Name | Wallet DID | Ledger |
|-------------|------------|--------|
| Faber University | dskhfk23948 | BCovrin |

#### Supporting Governance Frameworks
The ACME Corporation adheres to the following Governance Frameworks to ensure interoperability:
* Layer 3 - [Educational Degree Credential Governance Framework](https://github.com/bcgov/bc-vcpedia/wiki/(Traction-Showcase)-Degree-Credential-Governance-Framework)
* Layer 2 - [BC Gov Traction Agency Governance Framework](https://github.com/bcgov/bc-vcpedia/wiki/(Traction-Showcase-Layer-2)-BC-Gov-Traction-Agency-Governance-Framework)

### Out of Scope
* Any business processes or procedures within the ACME Recruitment application that do not use Verifiable Credential exchanges.

## Objectives 
The objective of this Governance Framework is to define the rules, requirements, processes and artifacts that enable:
* The Educational Degree Credential to be received from Applicants, so that Applicants can prove their educational achievement to ACME. 

## Principles 
The Principles Underlying this GF follow agreed-upon principles for the _________________
1. Transparency
1. Digital Sovereignty
1. Security
1. Confidence
1. Synchronization

[TODO] - Need to add a section around data privacy and management, something around only requesting minimal data, data is stored in a secure database, data transfers are encrypted

## General Requirements
The General Requirements section is reserved for policies that apply generally to the Governance Framework as a whole and not just in the context of a particular controlled document. 
* All articles concerning Educational Degrees must remain private and not sold to third parties.
* All governing parties shall implement responsible use policies that apply to the use of educational achievement info.
* All Recruiters shall abide by a Code of Conduct

# Revisions
A key design principle of the ToIP stack model is to “design for change”. In most cases, GFs are “living documents” that need to evolve as their trust community evolves. There, the ToIP governance Architecture Specification has strict requirements for document versioning.
* Revisions to the governance document must be approved by the Governing Authority
* Any revisions to the governance document must be communicated on the ACME Recruitment website (where applicant's initiate applications)

## Schedule of Controlled Documents
The following documents are included as appendices:
1. Glossary
1. Risk Assessment
1. Trust Assurance and Certification
1. Governance Requirements
1. Business Requirements
1. Information Trust Requirements
1. Inclusion, Equity and Accessibility Requirements
1. Legal Agreements

# Controlled Documents
## Glossary
In the field of Digital Identity, trust and governance, a well-defined glossary is essential. Glossaries ensure that all stakeholders – businesses, legal, technical and operational – share a collective understanding of the terms used within a GF. 
A GF includes a glossary that includes terms in the following three general categories
1. TOIP Core Terms that describe the common components of the TOIP model
1. TOIP Governance Terms are specialized terms used to describe TOIP governance concepts
1. GF Specific Terms are terms needed in the context of this GF. This is included in the __________ .

## Risk Assessment
The Governing Authority will develop strategies to mitigate risk. There are risks associated with establishing and maintaining a healthy trust community: technical risks, business risks, governance risks, regulatory risks, etc. 

## Trust Assurance and Certification
While a detailed risk assessment is warranted for this GF, for the first draft of the GF, _____ has identified the following audit criteria to be assessed by an auditor
* Availability Controls for ____________
* Policies and controls for _______________
* Review of background checks for_______________

## Governance Requirements
Trust in a GF requires a Governing Authority. This trust is rooted in the foundational governance documents for the governing authority itself. 
This includes
1. ________
1. ________

## Business Requirements
Many business requirements will frow directly from the objectives. Policies in this section will outline business rules common to any business or industry organization. Business rules will apply in the specific context of the GF in order to govern specific actions taken by specific actors performing specific roles and processes within the ____________ and _________ Trust Community. 
The Business rules for Scope 1 GHC Emissions Credential Issuance are:
1. __________
1. __________
1. __________

## Technical Requirements
The structure of the ToIP stack graphically illustrates that governance is only half of what is required for interoperability within and between trust communities. The other half s technical interoperability. This is the responsibility of the ToIP technology.
The Technical policies for the Degreee GF are the following: 
1. The DID for _________ must be ________-
1. The DID for __________ must be __________
1. The Verifiable Credential format for _______ and ___________ must be 
1. All Verifiable Presentations of _________- and _____________ must use privacy preserving standards
1. The User interface for obtaining, processing and presenting __________ and _________ credentials
1. Must be translate into all human languages
1. Must go through proof testing
1. Should ______________
1. Must ________________

### Presentation definitions
DIF-compliant Presentation Definitions following (https://identity.foundation/presentation-exchange/) that are used are registered at the following locations:
1.  Educational Achievement Query v1.0, where id is: ______ and the definition is at:
1.  ______ , where the id is: ______ and the definition is at:

#### Example Proof Request
```
   proof_req = {
        "requested_attributes": [
            {
                "name": "degree",
                "restrictions": [{"cred_def_id": faber.cred_def_id}],
            },
            {
                "name": "date",
                "restrictions": [{"cred_def_id": faber.cred_def_id}],
            },
        ],
        "requested_predicates": [
            {
                "name": "age",
                "p_type": ">",
                "p_value": 18,
                "restrictions": [{"cred_def_id": faber.cred_def_id}],
            }
        ],
    }
```

## Information Trust Requirements
The members of the trust community need to mitigate against a common set of threats that could impact members. ___________ will adopt the following information trust policies, across the five Trust Services Criteria: 
1. Information security shall____________
1. Information availability shall ______________
1. Information process integrity shall _____________
1. Information confidentiality shall __________________
1. Information privacy shall _________________

# Inclusion, Equity and Accessibility Requirements
This final category of requirements is especially important for digital trust communities – important enough that this category of controlled document is REQUIRED in a ToIP – compliant GF. 
Policies in this category are 
1. ____________
1. ____________
1. ____________

## Legal Agreements
Legal agreements will be drafted in accordance with CAS policies and procedures. These agreements will outline contractual commitments between the governing authority and the governed parties playing various roles. 
CAS requires the following legal agreements
1. ___________________
1. ___________________
1. ____________________

