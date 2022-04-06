Endpoint: `/api/`
Body data type: `json`

## User management
### Register a new user
Endpoint: `/api/register`  
Login token required: no  
Method: `POST`


Required body data:  
`name:` User's desired name  
`password`: The desired password


Optional body data:  
`email`: The user's email address  
Returns: Signed token for login and verification

