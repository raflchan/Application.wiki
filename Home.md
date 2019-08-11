

# API Documentation

## Content
[1. Auth](https://github.com/raflchan/Application/wiki#auth)  
[2. ControllerAPI](https://github.com/raflchan/Application/wiki#controllerapi)  
[3. Register](https://github.com/raflchan/Application/wiki#register)  
[4. UserAPI](https://github.com/raflchan/Application/wiki#userapi)  

***

# Auth

**All requests to the Auth API go to `/auth`.**

## login
### Request
Method: **POST**


Payload:  
>username: USERNAME  
>password: PASSWORD

### Response
* **OK (200)**: **`Session Token`**  
Successful login, the **`Session Token`** is attached as payload.

* **Unauthorized (400)**: login failed due to incorrect username/password  
Unsuccessful login due to invalid credentials.

***

# ControllerAPI

**All requests to the ControllerAPI go to `/controllerapi` must contain the header `Token` with a Token (ID of the device).**

## verifyUserToken
### Request

Method: **POST**

Headers:  
>Type: verifyUserToken

Payload: `the to be verified token`  

### Response
* **OK (200)**: valid token

* **Unauthorized (400)**: no such token

***

# Register

**All requests to the Register API go to `/register`.**

## register
### Request
Method: **POST**

Payload:  
>username: USERNAME  
>password: PASSWORD

### Response
**OK (200)**: successfully created account  
The account has been created.

**Unprocessable Entity (422)**:  username taken  
The requested username is already taken, no new account has been created.

***

# UserAPI

**All requests to the UserAPI have to contain the header `Cookie` with a valid `Session Token`.**

## getVerifyToken
### Request
Method: **GET**

Header:
>Cookie: **`Session Token`**  
>Type: getVerifyToken
### Response
**OK (200)**: `Verification Token`  
Successful request, the **`Verification Token`** is attached as payload.

## getOwnedDevices
### Request
Method: **GET**

Header:
>Cookie: **`Session Token`**  
>Type: getOwnedDevices
### Response
**OK (200)**: `Devices`  
Successful request, the devices are attached as payload and encoded as JSON.