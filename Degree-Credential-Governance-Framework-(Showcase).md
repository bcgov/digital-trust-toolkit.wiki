# Primary Document
## Introduction
This framework describes the credential used in the Traction Showcase (Alive/Faber/Acme). The credential is for describing the achievement of a student from an educational institution.

## Schema details
This is the JSON schema for the credential:
```
cred_type: anoncreds
cred_protocol: v1.0
cred_def_id: TRkyiVh7EqzPpb915R27iV:3:CL:173039:degree_21.87.73
credential: {
    "@id": "107bf51f-5e41-4f02-ad24-6a6d982e0e67",
    "@type": "https://didcomm.org/issue-credential/1.0/propose-credential",
    "comment": "TBD comment goes here",
    "cred_def_id": "TRkyiVh7EqzPpb915R27iV:3:CL:173039:degree_21.87.73",
    "credential_proposal":
    {
        "@type": "https://didcomm.org/issue-credential/1.0/credential-preview",
        "attributes":
        [
            {
                "name": "student_id",
                "value": "AS1234567"
            },
            {
                "name": "name",
                "value": "Alice Smith"
            },
            {
                "name": "date",
                "value": "24-06-2021"
            },
            {
                "name": "degree",
                "value": "Maths"
            },
            {
                "name": "age",
                "value": "24"
            }
        ]
    },
    "schema_id": "TRkyiVh7EqzPpb915R27iV:2:degree schema:21.87.73"
}
```