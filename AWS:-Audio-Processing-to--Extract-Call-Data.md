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
