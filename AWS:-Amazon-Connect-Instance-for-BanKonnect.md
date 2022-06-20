_Author: Edna Jacqueline Zavala Ortega_

_Created: 30/05/2022_
	
_Last edited: 18/06/2022_

# Amazon Connect Instance for BanKonnect

## 1. Description
This Amazon Connect Instance was created for the BanKonnect Application developed for the Amazon Capstone in 2022. It includes integrations with several Lambda functions and Amazon Lex. Also, Voice ID and Contact Lens were configured to enrich the customer experience inside the application.

## 2. Main Information
Instance Alias: itesm2022amazonconnect

Access URL: [https://itesm2022amazonconnect.my.connect.aws/](https://itesm2022amazonconnect.my.connect.aws/)

Region: us-west-2 (Oregon)

Phone Number: +52 800 323 1023

S3 Bucket: amazon-connect-b7d5ed773859

Lambda Functions:
* check-pin-voiceid (ARN: arn:aws:lambda:us-west-2:559202700801:function:check-pin-voiceid)
* check-user-voiceid (ARN: arn:aws:lambda:us-west-2:559202700801:function:check-user-voiceid)

## 3. Contact Flows
Contact flows integrate Voice ID, Contact Lens and several Lambda functions to provide a better customer experience. The main idea was to allow customers to authenticate with Voice ID if they were already enrolled. If not, they may choose to authenticate with their PIN, which is necessary if they are interested in enrolling for Voice ID during the call (this is an action performed by the agents). The possibility to not authenticate was also added, as clients may be in a hurry and may not be able to authenticate with either Voice ID or their PIN. 

It was necessary for agents to know at the beginning of a call if the client is authenticated or not (especially if they have to enroll the customer for Voice ID), which is why Amazon Connect Streams were used to show Amazon Connect information to the agent inside the application. This information is contained in the User Defined attribute “boolAuth”. It is important to mention that its value changes throughout the **BBVA Lambda Connect-VoiceID-Contact-Flow.** The client’s ID is also shown inside the application using the System’s attribute “Customer ID”.

Also, Amazon Connect recording behavior is enabled with Contact Lens to automatically detect Personal Identifiable Information (PII) such as SSN, account number and remove PII from the voice recordings. These voice recordings, as well as the transcripts, are stored in the S3 bucket associated with the instance, but they can also be reproduced from the Amazon Connect Interface.

A more detailed description of every contact flow of the instance is included below:

### [1] BBVA Lambda Connect-VoiceID-Contact-Flow:

The main purpose of this contact flow is to enable Voice ID or client’s PIN authentication.

This flow starts with a series of prompts to welcome the client, followed by calling the Lambda function “check-user-voiceid” through the block “Invoque AWS Lambda function”. This Lambda receives as input the System’s attribute “Customer Number” and uses it to get the client’s ID from the relational database hosted in Amazon RDS. 

Also, the User Defined attribute “boolAuth” is created with the initial value of “Not Authenticated”. 

![1](https://user-images.githubusercontent.com/79871977/174531379-e16ba70d-b8f3-4419-a59c-45d364725087.jpg)

The source code for this Lambda Function can be found [here](https://github.com/Amazon-Connect-Equipo-1/AWS/tree/main/Amazon%20Lambda/check-user-voiceid)

It is important to mention that the package PyMySQL was required to connect to RDS to compare the stored client’s PIN with the client’s input. In order to incorporate this package into the source code, it was necessary to create a **virtual environment** to install the package. A virtual environment is a self-contained directory tree that contains a Python installation for a particular version of Python, plus a number of additional packages.


The rest of the contact flow contains the Voice ID configuration, as well as the block “Transfer to flow” which sends the customer to the “**BBVA queue configurations flow**”.

![2](https://user-images.githubusercontent.com/79871977/174531530-4402d0d6-9451-4a13-9343-73f611200a99.jpg)

For more information about the Voice ID functionality please check the [following link](https://docs.google.com/document/d/10oBdtz-JU11uEcV-EFs_FJuC1x5ZW-DRLztdj-1JyIs/edit?usp=sharing)

### [2] BBVA queue configurations flow:

This flow sets the working queue and checks the working hours to transfer the client to an agent. It also sets a customer flow, a disconnect flow and enables the recording and analysis behavior with Contact Lens. Finally, if the capacity allows it, transfers the client to an agent. 

More details about the disconnect and whisper flow are included in further sections of this document.

![3](https://user-images.githubusercontent.com/79871977/174531695-3511a873-bc83-403b-a5cb-e52c9885fe09.jpg)

### [3] BBVA Default customer queue:

This flow contains an audio played when a customer is waiting in queue. It is called inside the “**BBVA queue configurations flow**” through a “Set customer queue flow”.

![4](https://user-images.githubusercontent.com/79871977/174531779-462ec120-f873-4ad9-b336-b871e2662a84.jpg)

### [4] BBVA Default customer whisper

This flow implements an audio played to the customer while transferring to an agent.  It is called inside the “**BBVA queue configurations flow**” through a “Set whisper flow”.

![5](https://user-images.githubusercontent.com/79871977/174531877-26aeac76-2428-4b79-991a-7316e8139d8d.jpg)

### [5] BBVA On Demand Survey:

This flow implements a post-call survey to ask customers if their issue was solved after the call. The answer to this is stored in the User Defined attribute “solvedIssue”, which is later accessed through boto3 (Python SDK for development with AWS cloud services) in the Lambda function “dynamodb-update-s3-trigger”.

A loop is implemented using the Timeout, Default and “Pressed *” conditions in the input. This means that the survey will play until a valid input from the customer is received. Different prompts are included to provide feedback to the customer: whether the input is not valid (Default), the time for waiting for the answer is over (Timeout) or an error has occurred (Error).

It is important to consider that the client may end the call and miss the survey, which implies that the attribute may have a value of “NA”. This condition is handled by the application back-end and it is registered as a not solved problem.

The code of this lambda function can be found in the [following link](https://github.com/Amazon-Connect-Equipo-1/AWS/tree/main/Amazon%20Lambda/dynamodb-update-s3-trigger)

This flow is called inside the “**BBVA queue configurations flow**” through the block “Set disconnect flow”.

![6](https://user-images.githubusercontent.com/79871977/174532013-0dc3aef0-b307-443d-a77c-780be98fa777.jpg)

### [6] Default agent hold:

Audio played for the agent when on hold.

![7](https://user-images.githubusercontent.com/79871977/174532077-c1d05e1f-ed79-491b-94ab-eab4cf9a2233.jpg)

### [7] Default agent whisper:

Default whisper played to the agent.

![8](https://user-images.githubusercontent.com/79871977/174532119-ccfcd64f-0b53-4f10-a100-56ca46f78235.jpg)

### [8] Default customer hold

Default audio the customer hears while on hold.

![9](https://user-images.githubusercontent.com/79871977/174532182-4b7efb82-292c-441e-b329-28bb9fc49c10.jpg)

