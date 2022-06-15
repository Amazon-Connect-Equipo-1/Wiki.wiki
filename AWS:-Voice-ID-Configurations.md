_Author: Diego Alejandro Juárez Ruiz_
_Created: 30/05/2022			_
_Last edited: 4/06/2022_

# Bankonnect Voice ID Documentation

## Description
Voice ID is an amazon connect tool that helps the customer to authenticate themselves with their voice. The authentication is made available by some Amazon Connect settings and is used in the bankonnect contact center to make the calls more efficient. 
The process to be authenticated is to enroll in voice id via the agent, speak thought for 30 seconds. Then, when calling again, you can use your voice to authenticate with no need to use your BBVA pin. The agents will already have your information. This will help the agent be more productive since he can skip the information gathering procedure. 

Steps to build and set Voice ID in your Amazon Connect instance:

_(Note: When creating the Lambda functions, it is necessary to install the library pymysql, this can be done in the AWS Cloud 9 service. Using a virtual environment you can install the package and zip it following the next tutorials: _

_For more information and a complete tutorial on how to use the virtual environment go here: _

Link to AWS Python

## 1. Creation of voice ID domain

The first thing to start using Amazon Voice ID is to create a domain of voice id in the amazon connect instance. The Voice ID domain is the secure place where the voice of your clients will be stored and scanned. To create a Voice ID domain follow these steps: 

### 1.1 Navigate to the Amazon connect service in the AWS console 

![](https://final-recordings.s3.us-west-2.amazonaws.com/wiki/voice-id/voice-id-1.jpg)

### 1.2 Click on your Amazon connect instance and in the left side menu click in Voice ID

![](https://final-recordings.s3.us-west-2.amazonaws.com/wiki/voice-id/voice-id2.jpg)

Create a new Voice ID Domain

* Association with encryption keys 
To create a voice id domain you need to have an Encryption key. Thus, we will create 	an encryption key with the KMS AWS service.  

After the KMS association, create the new domain.

![](https://final-recordings.s3.us-west-2.amazonaws.com/wiki/voice-id/voice-id3.jpg)

You will see the next details panel. If you can see an “Active” state in the detailed information, the domain is already working. 

Then configure the contact flow in Amazon Connect. 

## 2. User Id identification by phone number

The first step of the flow is to check the user id with the phone number of the person who is calling. This is made with a “Invoke Lambda Function'' block. This block calls the function “voice-user-id”. To build the flow we will need these next two blocks:

![](https://final-recordings.s3.us-west-2.amazonaws.com/wiki/voice-id/voice-id4.jpg)

### The Lambda function receives the contact attributes. And makes a query to the database.

[This is the used lambda function](https://github.com/Amazon-Connect-Equipo-1/AWS/tree/main/Amazon%20Lambda/check-user-voiceid)

_(Note: To use Lambda function in Amazon Connect it is necessary to add them to the functions list in Amazon Connect instance in AWS console)_

![](https://final-recordings.s3.us-west-2.amazonaws.com/wiki/voice-id/voice-id5.jpg)

### 2.1.1 In the Lambda call, the parameters that are given are the Customer Number. We take that attribute from the system and call it Customer Number.

### 2.1.2 In the “set contact attributes” block, we will receive the value that the Lambda returns. And called it clientId. First section is to store the value and the second is to get the value. 

![](https://final-recordings.s3.us-west-2.amazonaws.com/wiki/voice-id/voice-id6.jpg)

## 3. Voice ID Flow

The next step is to create and configure the “Set Voice ID” block.This block is the one that indicates the system to use the voice of the caller and gives the settings to configure the authentication threshold and response time.It is found in the “Set” session in the Amazon connect contact flow configuration. 

![](https://final-recordings.s3.us-west-2.amazonaws.com/wiki/voice-id/voice-id7.jpg)

![](https://final-recordings.s3.us-west-2.amazonaws.com/wiki/voice-id/voice-id8.jpg)

### 3.1 For our project we include the streaming of all the audio that the caller makes to authenticate with Voice ID. 

![](https://final-recordings.s3.us-west-2.amazonaws.com/wiki/voice-id/voice-id9.jpg)

### 3.2 We set the threshold at 90% because it is important to have a good acceptance of the client's voice. Additionally, the time to respond was set to 10 seconds as the minimum to talk. 

## 4. Authentication flow

### 4.1 To authenticate the client, the “Store contact attributes” block is used to store the input that the user says. 

![](https://final-recordings.s3.us-west-2.amazonaws.com/wiki/voice-id/voice-id10.jpg)


#### 4.1.1 This is used when you ask the client to talk, so he is authenticated. In the settings section, we set the maximum number of digits to 20 and timeout before talk to 16 seconds.

### 4.2 The next step is to include the “Check Voice ID” block, it will check the input stored and give a result. If the stored input matches a voice id entry, it will return “Authenticated”. If the system can’t find a match with an id it will return “Not enrolled”. If the system does not recognize the voice for the id used, it will return “Not Authenticated”. If the system has an error, maybe because the input was not stored, the system will return “Error”. Finally if the client decides to opt out of the Voice id program, the system will return “Opted out” so he is not prompted the options to enroll again. 

![](https://final-recordings.s3.us-west-2.amazonaws.com/wiki/voice-id/voice-id11.jpg)

## 5. Pin authentication to be enrolled in Voice Id

### 5.1 If the system returns a “Not enrolled” or “Not Authenticated” value, the flow will take the user to a prompt where he will be asked if he wants to be authenticated with his client's  BBVA pin. If he says “No”, the user will be taken directly to the agent, but the agent will need to authenticate it manually. If it says “Yes” he will be asked to digit his pin. The pin will be stored and encrypted in a “Get contact attributes” block. If none of those options were selected, the system will get back to the option selector block until the client inputs a correct character. 

![](https://final-recordings.s3.us-west-2.amazonaws.com/wiki/voice-id/voice-id12.jpg)

The complete process of the pin authentication is the next:

![](https://final-recordings.s3.us-west-2.amazonaws.com/wiki/voice-id/voice-id13.jpg)

### 5.2 Add a block called “store customer input”. This block is where the client will digit his pin. 

![](https://final-recordings.s3.us-west-2.amazonaws.com/wiki/voice-id/voice-id14.jpg)

#### 5.2.1 Inside that block set the prompt to tell the customer to enter his pin. Configure the customer input with 4 maximum digits (depending on the length of the pin) and the seconds before timeout.

### 5.3 Add a “set contact attributes” block which will store the digital encrypted pin. 

![](https://final-recordings.s3.us-west-2.amazonaws.com/wiki/voice-id/voice-id15.jpg)

#### 5.3.1 The first section is to tell the system how to store the value and the second section is to tell the system where to obtain it.

### Place the “Invoke Lambda function” block. Select the Lambda function called “check-pin-voiceid”.

[Link is here](https://github.com/Amazon-Connect-Equipo-1/AWS/tree/main/Amazon%20Lambda/check-pin-voiceid)

What the funcion does is check the given pin with the id of the user. If the pin matches the id, the system will prompt the agent as someone authenticated and return an “Authenticated” value. If it does not match, it will return a “Not Authenticated” value. This value will be returned as a variable named: boolAuth in JSON format. 

![](https://final-recordings.s3.us-west-2.amazonaws.com/wiki/voice-id/voice-id16.jpg)

#### 5.4.1 To give the pin to the lambda function we need to add an input parameter. Use the name that we give the value one step before. 

### 5.5 The last step is to store the value that lambda function returns. We store it in a “Set contact attributes” block. 

![](https://final-recordings.s3.us-west-2.amazonaws.com/wiki/voice-id/voice-id17.jpg)

####5.5.1 Define the value as a user-defined type and name it. Then take that attribute from an external source and receive it with the variable “boolAuth” that the code uses to return it. 

### 5.6 We can now know if the user was authenticated by calling the attribute in a “Play Prompt” block. We just need to add the syntax:

`$.Attribute.["Name of variable"]`

![](https://final-recordings.s3.us-west-2.amazonaws.com/wiki/voice-id/voice-id18.jpg)

## Confirmation of authentication

The confirmation of authentication is a prompt alert that the agent receives the first second the call starts. 

If the client is authenticated and not enrolled in voice id, the agent can enroll the client. The option will be there, but if the client is not authenticated, the agents must never enroll the client. 



