# Primary Document

## Business Processes
### Create Connection with Applicant
1. Create Applicant record
1. Enter the Wallet ID
1. Click the "Send Invitation" button
1. The Applicant will receive a request to connect in their wallet

### Request Educational Credentials
* Once the invitation has been sent to the Applicant
1. Select the Applicant record
1. Click the "Request Educational Credentials" button
1. The Applicant will receive a request to send their credetials

### Review Educational Credentials
* Once the Applicant has sent the Education Credentials
1. Select the Applicant record
1. Click the "View Education Credentials" button
1. The system will display the details of the credentials (Details include issuing institution, degree and date)

### Example Proof Request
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