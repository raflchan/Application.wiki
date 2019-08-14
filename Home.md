



# API Documentation

## Content
[1. Auth](https://github.com/raflchan/Application/wiki#auth)  
[2. Register](https://github.com/raflchan/Application/wiki#register)  
[3. UserAPI](https://github.com/raflchan/Application/wiki#userapi)  

***

# Auth

**All requests to the Auth API go to `/auth`.**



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
* **OK (200)**: successfully created account  
The account has been created.

* **Unprocessable Entity (422)**:  username taken  
The requested username is already taken, no new account has been created.

***

# UserAPI

## getOwnedDevices
### Request
Method: **GET**

Header:
>Session-Token: **`Session Token`**  
>Type: getOwnedDevices
### Response
* **OK (200)**: **`Devices`**  
Successful request, the devices are attached as payload and encoded as JSON.

## getVerifyToken
### Request
Method: **GET**

Header:
>Session-Token: **`Session Token`**  
>Type: getVerifyToken
### Response
* **OK (200)**: `Verification Token`  
Successful request, the **`Verification Token`** is attached as payload.

## login
### Request
Method: **POST**

Header:  
>Type: login

Payload:  
>username=**`USERNAME`**   
>password=**`PASSWORD`**

### Response
* **OK (200)**: **`Session Token`**  
Successful login, the **`Session Token`** is attached as payload.

* **Unauthorized (401)**: invalid username/password  
Unsuccessful login due to invalid credentials.

## verifyVerificationToken
### Request
Method:**GET**

Header:
>Verification-Token: **`Verification Token`**  
>Type: verifyVerificationToken

## Response
* **OK (200)**: valid verification token  
The **`VerificationToken`** is valid.

* **Unauthorized (403)**: invalid verification token  
The **`VerificationToken`** is invalid.



