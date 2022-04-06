# General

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
`name`: User's desired name (min length 3)  
`password`: The desired password (min length 6, min 1 number [regex: `^(?=.*[A-Za-z])(?=.*\d)[A-Za-z\d]{6,}$`])


**Optional body data:**  
`email`: The user's email address (regex: `^\w+([\.-]?\w+)*@\w+([\.-]?\w+)*(\.\w{2,3})+$`)  


***

## User login


**Endpoint:** `/api/login`  
**Login token required:** no  
**Method:** `POST`  
**Returns:** Signed token for login and verification


**Required body data:**  
`name`: User's unique name  
`password`: User's password (min length 6, min 1 number [regex: `^(?=.*[A-Za-z])(?=.*\d)[A-Za-z\d]{6,}$`])