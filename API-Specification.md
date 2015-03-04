## SMS Gateway Api Documentation


> Note:  All Requests are using http basic authentication Need to send app ID and secret key as username and password. 
> 
> Incase of admin api URLS we need to send the username and password of admin user

##### Table of Contents  
* [For Applications](#for-applications) 
    * [Send SMS](#send-sms)
    * [Get SMS Status](#get-sms-status)
* [For Admin](#for-admin) 
    * [Get all applications](#get-all-applications)
    * [Register a new application](#register-a-new-application)
    * [Get Application Information](#get-application-information)
    * [Disable application](#disable-application)
    * [Enable/Reenable application](#enable/Reenable-application)
    * [Change the sms limit of the application](#change-the-sms-limit-of-the-application)

- - -

## For Applications

### Send SMS

```POST /message``` - For sending sms from an application .

##### Inputs

| Name | Type | Description |
|--------|--------|---------|
| sender 	   | object | a javascript object which contain both name and id of the sender. This is application specific and sms-gateway app is not checking the  validity of the application |
| recipients | array of string | List of phone numbers |
|message|string|message to be sent|

**Example**

```json
{
	"sender": {
		"name": "Bob Smith",
		"id": "121313"
	},
	"recipients": ["055 0840 7317","0934 861 9007","(0151) 545 1812"],
	"message": "This is from new sms-gateway"
}
```

##### Output

```json
{
 "message": {
   "id": "12345ABC",
   "sender": {
     "name": "Bob Smith",
     "id": "121313"
   },
   "message": "This is from new sms-gateway",
    "messageStatus":[
      {"phonenumber": "055 0840 7317" ,"status": "sending" },
      {"phonenumber": "0934 861 9007" ,"status": "sending" },
      {"phonenumber": "(0151) 545 1812" ,"status": "sending" }
    ]
  }
}
```

_ _ _

### Get SMS Status

```GET /message/{id}``` - For getting the status of the message 

##### Output

```json
{
 "message": {
   "id": "12345ABC",
   "sender": {
     "name": "Bob Smith",
     "id": "121313"
   },
   "message": "This is from new sms-gateway",
    "messageStatus":[
      {"phonenumber": "055 0840 7317" ,"status": "sent" },
      {"phonenumber": "0934 861 9007" ,"status": "received" },
      {"phonenumber": "(0151) 545 1812" ,"status": "failed" }
    ]
  }
}
```
```Status : sending | sent | received | failed ``` 

> NOTE: received or failed status will be available only if the SMS gateway provider returns this information.



- - -

## For Admin

### Get all applications

```GET /admin/application``` - For getting all applications details

##### Output

```js
{
 "applications":[
   {
     "name": "NewApp",
     "secretKey": "should be a good password",
     "active": true,
     "send": {
       "limit": 200000,
       "count": 0,
       "reset": 1372700873
     }
   },
  /*....rest of the applications ..*/
 ]
}
```

### Register a new application

```POST /admin/application``` - For creating new application for the SMS gateway

##### Inputs

| Name | Type | Description |
|--------|--------|---------|
| name 	   | string | name of the application ( app id)  |
| secretKey | string | a password for this application to send sms |

```json
{
"name": "NewApp",
"secretKey": "should be a good password"
}
```

##### Output

Response Code:  ```201```

```json
{
 "name": "NewApp",
 "secretKey": "should be a good password",
 "active": true,
 "send": {
   "limit": 200000,
   "count": 0,
   "reset": 1372700873
 }
}
```

### Get Application Information

```GET /admin/application/{appName}``` - For getting the details of a registered application


##### Output

```json
{
 "name": "NewApp",
 "active": true,
 "secretKey": "should be a good password",
 "send": {
   "limit": 200000,
   "count": 100,
   "reset": 1372700873
 }
}
```

### Disable application

```POST /admin/application/{appName}/disable``` For disable application account for sending SMS
##### Output

```json
{
 "name": "NewApp",
 "active": false,
 "secretKey": "should be a good password",
 "send": {
   "limit": 200000,
   "count": 100,
   "reset": 1372700873
 }
}
```

### Enable/Reenable application

```POST /admin/application/{appName}/enable``` For re-enable application account for sending SMS
##### Output

```json
{
 "name": "NewApp",
 "active": true,
 "secretKey": "should be a good password",
 "send": {
   "limit": 200000,
   "count": 100,
   "reset": 1372700873
 }
}
```
### Change the sms limit of the application

```POST /admin/application/{appName}/limit``` For changing the current sms limit of the application

##### Inputs

| Name | Type | Description |
|--------|--------|---------|
| limit  | integer | update the current sms limit of the application |

```
{
"limit": 200100
}
```

##### Output

```json
{
 "name": "NewApp",
 "active": true,
 "secretKey": "should be a good password",
 "send": {
   "limit": 200100,
   "count": 100,
   "reset": 1372700873
 }
}
```