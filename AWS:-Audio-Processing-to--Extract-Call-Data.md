_Author: Erick Alberto Bustos Cruz_

_Created: 31/05/2022_		

_Last edited: 08/06/2022_

## 1. Inital data extraction
### 1.1 Receiving data from Amazon Connect
All the data extraction is performed once Amazon Connect provides the audio recording from a certain call in .wav format. Amazon Connect deposits this recordings in the following S3:

`arn:aws:s3:::amazon-connect-b7d5ed773859`

Under the following route:

`s3://amazon-connect-b7d5ed773859/Analysis/Voice/Redacted/`

All the recordings that Amazon Connect uploads to this S3 were redacted using Amazon Connect’s Contact Lens in order to filter out all **sensitive data.** 

### 1.2 Registering a recording

The S3 route where the videos arrive has a trigger that will be executed on all object creation events and will make a Petition to a Lambda Function:

| **Trigger Name**        | **Event types** | **Filters**                    | **Destination type** | *Destination**               |
|-------------------------|-----------------|--------------------------------|----------------------|------------------------------|
| copy-transcribe-trigger | Put             | Analysis/Voice/Redacted/, .wav | Lambda Function      | lambda-transcribe-s3-trigger |

The lambda-transcribe-s3-trigger Lambda Function will perform the following actions:

* Copy the object to another S3 (where it will be matched and merged with its corresponding screen recording)

Destination Bucket:

`arn:aws:s3:::screen-raw-recordings`

Key format for the object name when copied:

`audios/{contact_id}.wav`

* Get already existent call information from Amazon Connect using the Amazon SDK for Python.

Information retrieved

| **Name**             | **Description**                                            |
|----------------------|------------------------------------------------------------|
| Contact ID           | The unique identifier of every call.                       |
| Agent ID             | The unique identifier of the agent that answered the call. |
| Agent Complete Name  | The complete name of the agent that answered the call.     |
| Initial Timestamp    | The date and time when the call started.                   |
| Disconnect Timestamp | The date and time when the call ended.                     |
| Duration of the call | The total duration of the call.                            |

* Register the call in both our MySQL (RDS) database, and in DynamoDB

Into MYSQL `Calls` table:

| **Call**             |
|----------------------|
| Contact ID           |
| Agent ID             |
| Initial Timestamp    |
| Disconnect Timestamp |
| Duration of the call |

Into DynamoDB `Recordings` table:

| **Recording**        |
|----------------------|
| Contact ID           |
| Agent ID             |
| Agent Complete Name  |
| Initial Timestamp    |
| Disconnect Timestamp |
| Duration of the call |

* Send the audio file to Amazon Transcribe to perform a call Analytics Job

```
result = transcribe.start_call_analytics_job(
             CallAnalyticsJobName=job_name,
             Media={
                'MediaFileUri': job_uri
             },
             DataAccessRoleArn=data_access_role,
             OutputLocation=output_location,
             ChannelDefinitions=[
                {
                    'ChannelId': 1, 
                    'ParticipantRole': 'AGENT'
                },
                {
                    'ChannelId': 0, 
                    'ParticipantRole': 'CUSTOMER'
                }
             ]
     ) 
```
The results of the Call Analytics Job will be stored in the following S3:

`s3://transcribe-job-results-group1/JobResults/`

* Send the audio file to Amazon Transcribe to extract a `.vtt` subtitles file.

## 2. Amazon Transcribe Results, Tags, and Relevant Call Information

The S3 route where the job results arrive has a trigger that will be executed on all object creation events and will make a Petition to a Lambda Function:

| **Trigger Name**                     | **Event types** | **Filters**                  | **Destination type** | **Destination**            |
|--------------------------------------|-----------------|------------------------------|----------------------|----------------------------|
| 9dbb5db1-c96e-48ba-ab8f-9a7317c7490b | Put             | JobResults/analytics/, .json | Lambda Function      | dynamodb-update-s3-trigger |

The dynamodb-update-s3-trigger Lambda Function will perform the following actions:

### 2.1 Extract Relevant Call Information

The Amazon Transcribe Call Analytics Job provides us with important insights related to every call. The following data is retrieved and processed from the job results: 

| Name                                       | Database Attribute Name         | Description                                                                                                                                                                                                           |
|--------------------------------------------|---------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Agent Interruptions                        | AgentInterruptions              | The number of times the agent interrupted the customer.                                                                                                                                                               |
| Customer Interruptions                     | CustomerInterruptions           | The number of times the customer interrupted the agent.                                                                                                                                                               |
| Non Talktime in Seconds                    | NonTalkTimeSeconds              | Seconds of silence in the call.                                                                                                                                                                                       |
| Overall Agent Quantitative Sentiment       | OverallAgentSentiment           | Value between [-5,+5] where -5 is extreme negative sentiment, and +5 extreme positive sentiment.                                                                                                                      |
| Overall Customer Quantitative Sentiment    | OverallCustomerSentiment        | Value between [-5,+5] where -5 is extreme negative sentiment, and +5 extreme positive sentiment.                                                                                                                      |
| Quantitative Customer Sentiment by Quarter | GraphCustomerSentimentByQuarter | Array of four values between [-5,+5] where -5 is extreme negative sentiment, and +5 extreme positive sentiment, each corresponding every quarter of the call.                                                         |
| Qualitative Customer Sentiment Percentages | GraphCustomerSentimentOverall   | JSON object with the percentages corresponding to the sentiment values present in all customer interactions during the call. E.g:  ``` {    “POSITIVE”: 30,    “NEGATIVE”: 20,    “MIXED”: 40,    “NEUTRAL”: 10 } ``` |

### 2.2 Extract Tags

The system automatically assigns tags to every video. The tags identify calls related to common bank use cases, sentiment patterns, and they also indicate if the problem of the call was solved or not.

#### 2.2.1 Transcribe-generated Tags

Part of the tags are generated using Transcribe Call Analytics Categories. Categories have certain user-predefined rules. When all rules of a category are met in a certain call transcript, Transcribe Call Analytics assigns that tag to the recording and returns it with the job results. All transcribe Call Analytics Categories and their characteristics can be accessed through the AWS Console and are also described here:

| **Tag name**           | **Description**                                                        | **Rules**                                                                                                                                                                                           |
|------------------------|------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| card-declined          | Detects calls where the client reports that his/her card was declined. | Transcript match when the speaker was either. Specific vocabulary and phrases to search for: <ul><li>my card was declined</li><li>my credit card was declined</li><li>declined</li><li>can't pay</li><li>cannot pay</li></ul>                             |
| lost-card              | Detects calls where the client reports he/she lost her card.           | Transcript match when the speaker was the customer. Specific vocabulary and phrases to search for: <ul><li>lost my card</li><li>lost my credit card</li><li>lost</li><li>is missing</li><li>can't find</li><li>cannot find</li><li>find</li></ul>                           |
| stolen-card            | Detects calls where the client reports that his/her card was stolen.   | Transcript match when the speaker was the customer. Specific vocabulary and phrases to search for: <ul><li>my card was stolen</li><li>stolen</li><li>robbed</li><li>stole</li></ul>                                                              |
| cancel-card            | Detects calls where the client wants to cancel a certain card.         | Transcript match when the speaker was either. Specific vocabulary and phrases to search for: <ul><li> cancel my card</li><li>cancel your card</li><li>cancelled your card</li><li>card was cancelled</li><li>cancelled the card </li><li>was cancelled</li></ul>      |
| credit-card            | Detects calls regarding credit cards.                                  | Transcript match when the speaker was either. Specific vocabulary and phrases to search for: <ul><li>credit</li><li>credit card</li></ul>                                                                                       |
| savings-account        | Detects calls regarding debit cards and savings accounts.              | Transcript match when the speaker was either. Specific vocabulary and phrases to search for: <ul><li>savings</li><li>debit</li><li>debit card</li><li>savings account</li></ul>                                                                   |
| insurance              | Detects calls regarding insurance-related issues.                      | Transcript match when the speaker was either. Specific vocabulary and phrases to search for: <ul><li>insurance</li><li>coverage</li><li>damage</li><li>deductible</li><li>insurance policy</li></ul>                                                       |
| withdrawal             | Detects calls related to withdrawing money from an ATM.                | Transcript match when the speaker was either. Specific vocabulary and phrases to search for: <ul><li>withdraw</li><li>withdrawing</li><li>get money</li><li>get cash</li><li>withdrawal</li></ul>                                                         |
| loans                  | Detects calls related to loans.                                        | Transcript match when the speaker was either. Specific vocabulary and phrases to search for: <ul><li>loan</li><li>loans</li><li>borrow</li><li>interest rate</li></ul>                                                                            |
| investments            | Detects calls related to investment portfolios.                        | Transcript match when the speaker was either. Specific vocabulary and phrases to search for: <ul><li>investment</li><li>investments</li><li>portfolio</li><li>stock</li><li>trade</li></ul>                                                                |
| 3rd-party-services     | The user asked for third party services                                | Transcript match when the speaker was either. Specific vocabulary and phrases to search for: <ul><li>service</li><li>services</li><li>police</li><li>oxxo</li><li>taxi</li><li>uber</li><li>uber eats</li></ul>                                                              |
| transfer               | Calls related to making transfers.                                     | Transcript match when the speaker was either. Specific vocabulary and phrases to search for: <ul><li>transfer</li><li>transferring</li></ul>                                                                                    |
| a-entire-call-negative | The agent sentiment was negative during the whole call.                | Detects when the sentiment is negative during the entire call when the speaker was an agent.                                                                                                        |

#### 2.2.2 Sentiment Tags

Non-Transcribe-generated tags are processed using a script that analyzes the transcript of a call searching for certain characteristics. The script uses the user interaction as an unit, being the 100% all customer interactions during the call. Every interaction is assigned a sentiment value restricted to POSITIVE, NEGATIVE, NEUTRAL and MIXED. Nevertheless, all sentiment tags focus on the POSITIVE and NEGATIVE sentiment data because they are most relevant for management decisions. 

| **Tag name**           | **Description**                                                                                       | **Rules**                                                                                                                                                                                  |
|------------------------|-------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| c-entire-call-negative | The client sentiment was negative during the whole call.                                              | The predominant sentiment during the first and second half of the customer interactions was NEGATIVE.                                                                                      |
| c-entire-call-positive | The client sentiment was positive during the whole call.                                              | The predominant sentiment during the first and second half of the customer interactions was POSITIVE.                                                                                      |
| c-negative-to-positive | The client sentiment changed from negative to positive between the first and second half of the call. | The predominant sentiment during the first half of the customer interactions was NEGATIVE, but the predominant sentiment during the second half of the customer interactions was POSITIVE. |
| c-positive-to-negative | The client sentiment changed from positive to negative between the first and second half of the call. | The predominant sentiment during the first half of the customer interactions was POSITIVE, but the predominant sentiment during the second half of the customer interactions was NEGATIVE. |
| ended-positive         | The client sentiment changed from neutral to positive between the first and second half of the call.  | There was no predominant POSITIVE or NEGATIVE sentiment during the first half of the call, but the predominant sentiment during the second half of the customer interactions was POSITIVE. |
| ended-negative         | The client sentiment changed from neutral to negative between the first and second half of the call.  | There was no predominant POSITIVE or NEGATIVE sentiment during the first half of the call, but the predominant sentiment during the second half of the customer interactions was NEGATIVE  |

#### 2.2.3 Problem Solved Tags

Problem solved tags extract the information provided during the end-of-the-call survey.

| **Tag name**       | **Description**                                | **Rules**                                                                   |
|--------------------|------------------------------------------------|-----------------------------------------------------------------------------|
| problem-solved     | The call solved the customer’s problem.        | The customer indicated that his/her problem was solved during the call.     |
| problem-not-solved | The call did not solve the customer’s problem. | The customer indicated that his/her problem was not solved during the call. |

### 2.3 Upload Tags and Call information to the Database

The last step is updating the corresponding entry with the new call information in DynamoDB. 
