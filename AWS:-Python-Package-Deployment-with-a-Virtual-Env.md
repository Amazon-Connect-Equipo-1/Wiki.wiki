_Author: Diego Alejandro Juárez Ruiz_

_Created: 9/06/2022	_
		
_Last edited: 9/06/2022_

# Deployment of packages in Python using virtual environments

## Description

To use non-standard python libraries in a Lambda function we need to deploy a zip as a package  with the downloaded library. This is possible with a virtual environment created with python3 and deployed using the AWS CLI library. We use this environment to include libraries like “pymysql” in some Lambda functions.

The steps to create and use the virtual environment are the following: 

_Note:_ 
1. We recommend using AWS Cloud9 Service because it already includes the AWS CLI console and we can skip AWS configurations. 
2. It is required to have a linux terminal to run the commands with Bash
3. This tutorial was made with a Linux Machine running Ubuntu 

![p1](https://user-images.githubusercontent.com/79871977/174462479-2eef3257-9807-4cd4-9bb0-e1cf6713f9ec.jpg)


## 1. Create the virtual environment

### 1.1 To build a virtual environment we will need to create a folder where we will store the env. Then navigate to the new directory and install the environment with its name. In this example we called it “envi”.
```pyhton
$ mkdir myproject
$ cd myproject
$ python3 -m venv envi
```
### 1.2 Activate the environment with the next line of code 
```python
$ . envi/bin/activate
```
### or
```python
$~/myproject$ source envi/bin/activate
```
You can have more information in [this link](https://flask.palletsprojects.com/en/2.1.x/installation/)

## 2. Install the dependencies or libraries
### 2.1 Once inside the virtual environment, install the dependencies with the next command:
```python
(envi) ~/myproject$ pip install [Library-name]
```
### 2.2 Deactivate the environment:
```python
(envi) ~/myproject$ deactivate
```
## 3. Create a deployment package with the installed libraries.
### 3.1 Navigate to the folder “sites-packages”  inside the environment’s folders:
_(Note: Change the python version depending on the version that the virtual environment was created)_
```python
~/myproject$ cd envi/lib/python3.8/site-packages
```
### 3.2 Zip the content of the environment using the next line: 
```python
zip -r ../../../../my-deployment-package.zip .
```
This will create a “my-deployment-package.zip” in the “myproject” folder.

## 4. Add the lambda-handler file to the zip
### 4.1 Navigate to the root of the “myproject” folder
```python
~/myproject/envi/lib/python3.8/site-packages$ cd ../../../../
```
### 4.2 Copy and paste the code of the lambda_function file. Remember it has to be in the same “myproject” folder. In the same level as “my-deployment-package” and the “envi” folder. 

![p2](https://user-images.githubusercontent.com/79871977/174462489-be040a1c-9463-4d51-9eb4-1eb840c052e2.jpg)


### 4.3 Run the next command to add the lambda_function.py file to the deployment package zip.
```python
~/myproject$ zip -g my-deployment-package.zip lambda_function.py
```
![p3](https://user-images.githubusercontent.com/79871977/174462523-1f9ff89f-8fa9-47d7-861d-44467f3ea11d.jpg)

## 5. Upload the zip file to the lambda function.

### 5.1 To upload the zip file run the following command. Remember to change the MyLambdaFunction to the actual name of the function.
```python
~/myproject$ aws lambda update-function-code --function-name 
MyLambdaFunction --zip-file fileb://my-deployment-package.zip
```
### 5.2 Check in the AWS Lambda function to see if it was updated. You can either check in the code page or in the “last modified section”
![p4](https://user-images.githubusercontent.com/79871977/174462530-b9820754-a13d-459b-ab9b-3211c21e86f1.jpg)

![p5](https://user-images.githubusercontent.com/79871977/174462532-040aeadc-c060-4101-b149-a728110eabb2.jpg)

### 5.3 If the code was updated correctly you can now use the Lambda function with the libraries installed. 
You can find the complete tutorial and other ways to deploy dependencies with Python into a Lambda Function in [this link](https://docs.aws.amazon.com/lambda/latest/dg/python-package.html) 
