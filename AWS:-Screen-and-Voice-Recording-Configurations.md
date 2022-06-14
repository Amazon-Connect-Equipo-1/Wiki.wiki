_Author: Luis Enrique Zamarripa Marín_

_Created: 31/05/22_

_Last edited: 11/05/22_

# Bankonnect: Screen and Voice Recording

One of the main requirements from Amazon is to record the agent’s screen and the audio of the call. Once recorded, we must merge these elements into a single MP4 file that should be accessible and playable on our application. 

The flow of this functionality, from our application using Amazon Connect, to the final video stored is as follows:

![](https://final-recordings.s3.us-west-2.amazonaws.com/wiki/screen-recording-doc/diagram.png
)

There are 4 main steps to this requirement:

1. Record the agent’s screen
2. Record the call’s audio
3. Merge the two media tracks onto a single file and get a thumbnail for the video
4. Store this file for retrieval on our application

## 1. Record the agent’s screen
To record the agent’s screen, we use a React package called _react-media-recorder_. This module is very easy to use and provides us with an effective way to record a screen.

The way we start the recording is using Amazon Connect Streams. This resource allows us to programmatically interact with Connect’s CCP by embedding it into our application and giving us the ability to add features to certain call events. For instance, there is a function called _onConnected_ that allows us to run code whenver a call is started. What we did, is use _react-media-recorder’s startRecording_ function with this method _(onConnected)_:

```
// Code to be executed once a call starts
// eslint-disable-next-line no-undef
connect.contact(function(contact){
  contact.onConnected(async function(contact){
    startRecording();
```
When the _startRecording_ function is called, the application prompts the agent to select the screen he wishes to record. Once selected, everything resumes normally and the agent can attend the customer without having to worry about anything else.

The way we start the recording is using Amazon Connect Streams. This resource allows us to programmatically interact with Connect’s CCP by embedding it into our application and giving us the ability to add features to certain call events. For instance, there is a function called _onConnected_ that allows us to run code whenever a call is started. What we did, is use _react-media-recorder’s startRecording_ function with this method (_onConnected_):

```
// Code to be executed once a call starts
// eslint-disable-next-line no-undef
connect.contact(function(contact){
  contact.onConnected(async function(contact){
    startRecording();
```
When the _startRecording_ function is called, the application prompts the agent to select the screen he wishes to record. Once selected, everything resumes normally and the agent can attend the customer without having to worry about anything else.

As soon as the call is over and the agent is finished with his After Call Work, the recording is automatically stopped using _react-meadia-recorder’s stopRecording_ function:

```
// Agent subscriptions
// eslint-disable-next-line no-undef
connect.agent(function(agent) {
  // On state change stop recording
  agent.onStateChange(async function(agentStateChange) {
    if(agentStateChange.oldState === "AfterCallWork" &&   gentStateChange.newState === "Available"){
      await stopRecording();
```

The last step is to upload this video track we just recorded to an S3 bucket. To do this, we created a method called _uploadVideo_. This function sends a POST request to a Lambda function called _getSignedURL_. In this request, we also send a JSON with the Contact ID, this is so that we can name our video file as the Contact ID. This ID is provided to us by Amazon Connect Streams. We use this name because it will be helpful later on when we want to retrieve the video and audio tracks to merge them. Since Connect always names the audio files with the Contact ID, we made it so that the video matches. This first request is outlined here:

```
async function uploadVideo(blobUrl, blob) {
    // Endpoint that we will use to retrieve a link that will let us upload the recording to our s3 bucket
    const API_ENDPOINT =
      "https://gmfy1qbiac.execute-api.us-west-2.amazonaws.com/default/getSignedURL";

    // POST petition to lambda
    const response = await fetch(API_ENDPOINT, {
      method: "POST",
      mode: "cors",
      body: JSON.stringify({ contact_id: cid }),
    })
      .then((response) => response.json())
      .then((data) => {
        console.log(data);
        return data;
      })
```

The Lambda sends us a response with an S3 link to upload the file into the bucket using the Contact ID as the name. It is worth noting that this link will alleviate our application from having to do any upload processing; everything will be handled by Lambda’s infrastructure. Due to this, we can ensure that our application will remain functional, it won’t throttle or break down from the processing required to upload a large video file. It wouldn’t matter too much if we were uploading small text files into our bucket, but that is not the case with this requirement.

Once we receive the link to upload to S3, we must create an MP4 file out of the video blob that _react-media-recorder_ provides:

```
// Create MP4 File Blob
let file = await new File([blob], response.fileName, {
  type: "video/mp4",
  lastModified: Date.now(),
});
```

With this MP4 file, we’re ready to send a PUT request using the link generated by the Lambda in the process described above. We attach our video as part of the request’s body: 

```
// Place PUT petition to upload the mp4 to the S3.
    const result = await fetch(response.uploadURL, {
      method: "PUT",
      body: file,
    });
    console.log("Result: ", result);
    return result;
```

The recording is stored on an S3 bucket called screen-raw-recordings, under the videos/ folder:

![](https://final-recordings.s3.us-west-2.amazonaws.com/wiki/screen-recording-doc/screen-raw.png)

## 2. Record the call audio
Getting the call’s audio is very simple. Fortunately, Amazon Connect already has this functionality, so all we do is setup the necessary block in our Connect Flow. The complex part comes after that, because we send the call recording to the Contact Lens and Transcribe services so that it gets processed (censor personal data, transcribe the call, get the sentiment, get call tags, etc). To learn how our Connect Flow, Contact Lens and Transcribe work on our project, please refer to the following documentation files:

Link to AWS: Bankonnect Amazon Connect Instance

Link to AWS: Audio Processing to Extact Call Data

Once that process is done, we have the processed audio file on the same S3 bucket, _screen-raw-recordings_, under the _audios/_ folder:

![](https://final-recordings.s3.us-west-2.amazonaws.com/wiki/screen-recording-doc/screen-raw2.png)

## 3. Merge the two media tracks onto a single file and get a thumbnail for the video

Now that we have both the video and audio files on their respective folders of the S3 bucket, it is time to merge them. To do this, we use a Lambda function called _join-video-audio_.

To merge the media tracks, we use a different AWS service called MediaConvert. This service is used for streaming of different media. It has the ability to create a single file out of different media sources. To understand how MediaConvert works, we must understand Jobs. A Job is a JSON file that indicates to MediaConvert what needs to be done, how it will be done, where to get the inputs from, where to place the output, etc. It is the recipe for our output.

In our case, we always want the same thing to happen to our tracks, to get merged. The only thing that changes from Job to Job is the name of the inputs. What we did was leave the Job the same for all the videos, except that we only modify the name of the inputs in our Lambda function so that the correct files get merged:

```
# Update the job settings with the source video from the S3 event and destination
# paths for converted videos
jobSettings['Inputs'][0]['FileInput'] = 's3://'+ s3_bucket_origin + '/' + key_s3_object_video

jobSettings['Inputs'][0]['AudioSelectors']['Audio Selector 1']['ExternalAudioFileInput'] = 's3://'+ s3_bucket_origin + '/' + key_audio_s3_object
```

It is important to note that we aren’t only processing the final video, we also tell MediaConvert to generate a thumbnail for the video. This thumbnail is generated using the 30th frame of the video. We tell it to do 2 captures because MediaConvert always captures the first frame of the video by default, but this capture isn’t available to us unless we store another thumbnail, so we must tell it to capture another frame. The configuration for that is as follows:

```
"CodecSettings": {
  "Codec": "FRAME_CAPTURE",
  "FrameCaptureSettings": {
    "FramerateNumerator": 30,
    "FramerateDenominator": 30,
    "MaxCaptures": 2
  }
}
```

Once done, we create the MediaConvert Job through the Lambda function and shortly after, we will have a single MP4 file and its thumbnail on the final S3 bucket called _final-recordings_. The video is stored on the _videos/_ folder, and the thumbnail is stored on the _thumbnails/_ folder:

![](https://final-recordings.s3.us-west-2.amazonaws.com/wiki/screen-recording-doc/final-videos.png)

![](https://final-recordings.s3.us-west-2.amazonaws.com/wiki/screen-recording-doc/final-thumb.png)

## 4. Store this file for retrieval on our application

The last thing that the _join-video-audio_ Lambda does is create a record on DynamoDB with the final video and its thumbnail. This is important because our Backend has a service where they gather all the videos so that our Frontend can display them. This is done through DynamoDB, so we must have every video link stored there.

What the Frontend does is use the video link from our S3 bucket to display it in our application. For this to be possible, it is important to note that the S3 bucket needs to be completely public, as well as have the following policy to allow retrieval of the video:

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::final-recordings/*"
        }
    ]
}
```
With these configurations, there will be no issue displaying the video on our application.

This is everything that needs to be done for the screen and voice recordings. We’ve covered from when we’re getting the media tracks, all the way to storing the final video for it to be displayed on our application.