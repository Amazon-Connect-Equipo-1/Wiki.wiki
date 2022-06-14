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

IMAGE

##2. Record the call audio
Getting the call’s audio is very simple. Fortunately, Amazon Connect already has this functionality, so all we do is setup the necessary block in our Connect Flow. The complex part comes after that, because we send the call recording to the Contact Lens and Transcribe services so that it gets processed (censor personal data, transcribe the call, get the sentiment, get call tags, etc). To learn how our Connect Flow, Contact Lens and Transcribe work on our project, please refer to the following documentation files:

