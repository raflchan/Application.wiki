
# API Documentation

## Content

 
[1. API](https://github.com/raflchan/Application/wiki#userapi)  
&nbsp;&nbsp;&nbsp;&nbsp;[1.1 getOwnedDevices](https://github.com/raflchan/Application/wiki#getowneddevices)  
&nbsp;&nbsp;&nbsp;&nbsp;[1.2 getVerifyToken](https://github.com/raflchan/Application/wiki#getverifytoken)  
&nbsp;&nbsp;&nbsp;&nbsp;[1.3 login](https://github.com/raflchan/Application/wiki#login)  
&nbsp;&nbsp;&nbsp;&nbsp;[1.4 Register](https://github.com/raflchan/Application/wiki#register)  
&nbsp;&nbsp;&nbsp;&nbsp;[1.5 verifyVerificationToken](https://github.com/raflchan/Application/wiki#verifyverificationtoken)  

***


# API
**All requests to the API go to `https://app.rafl.cf/api`**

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

## register
### Request
Method: ***POST**

Header:  
>Type: register

Payload:  
>username=**`USERNAME`**  
>password=**`PASSWORD`**

### Response
* **OK (200)**: successfully created account  
The account has been created.

* **Unprocessable Entity (422)**:  username taken  
The requested username is already taken, no new account has been created.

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



