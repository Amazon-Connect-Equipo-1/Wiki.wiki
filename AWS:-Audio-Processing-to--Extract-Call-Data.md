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
