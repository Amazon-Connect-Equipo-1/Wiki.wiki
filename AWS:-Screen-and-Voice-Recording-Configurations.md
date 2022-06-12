_Author: Luis Enrique Zamarripa Marín_

_Created: 31/05/22_

_Last edited: 11/05/22_

# Bankonnect: Screen and Voice Recording

One of the main requirements from Amazon is to record the agent’s screen and the audio of the call. Once recorded, we must merge these elements into a single MP4 file that should be accessible and playable on our application. 

The flow of this functionality, from our application using Amazon Connect, to the final video stored is as follows:

![](https://drive.google.com/file/d/1rjVfHHlUJxnGRzLfqK_FVJ56DXCtWWAs/view?usp=sharing)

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