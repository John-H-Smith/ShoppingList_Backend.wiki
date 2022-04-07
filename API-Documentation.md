# Models

## User
|column name | data type | min length | max length | unique | null allowed | default     | additionals | validation regex |
|------------|-----------|------------|------------|--------|--------------|-------------|-------------|------------------|
|username    | String    | 3          | 64         | true   | false        | not defined |             | `^.{3,64}$`        |
|email       | String    | 6          | 255        | false  | true         | NULL        |             | `^(?!.{256,})\w+([.-]?\w+)@\w+([.-]?\w+)(.\w{2,3})+$` |
|password    | String    | 6          | 255        | false  | false        | not defined | min 1 number| `^(?=.*[A-Za-z])(?=.*\d)[A-Za-z\d]{6,}$` |

# Routes General

Endpoint: `/api/`  
Body data type: `json`


***

# User management


## Register a new user


**Endpoint:** `/api/register`  
**Login token required:** no  
**Method:** `POST`  
**Returns:** Signed token for login and verification


**Required body data:**  
`username`: User's desired name  
`password`: The desired password


**Optional body data:**  
`email`: The user's email address


***

## User login


**Endpoint:** `/api/login`  
**Login token required:** no  
**Method:** `POST`  
**Returns:** Signed token for login and verification


**Required body data:**  
`username`: User's unique name  
`password`: User's password