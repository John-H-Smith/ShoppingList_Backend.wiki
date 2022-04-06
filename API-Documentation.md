Endpoint: `/api/`
Body data type: `json`

# User management
## Register a new user


**Endpoint:** `/api/register`  
**Login token required:** no  
**Method:** `POST`  
**Returns:** Signed token for login and verification


**Required body data:**  
`name`: User's desired name (min length 3)  
`password`: The desired password (min length 6, min 1 number)


**Optional body data:**  
`email`: The user's email address  


