# Table of content
[Models](#odels)  
1. [User](#user-model)

[Routes](#routes)  
1. [Routes General](#routes-general)  
1.1. [Authentication](#authentication)  
1.2. [Endpoints without authentication](#endpoints-without-authentication)  
2. [User management](#user-management)  
2.1 [User registering](#user-register)  
2.2 [User login](#user-login)  
2.3 [User existence check](#user-existence-check)

[List management](#list-management)  
1. [List overview](#list-overview)  
1. [List creation](#list-creation)  

# Models<a name="models"></a>

## User<a name="user-model"></a>
|column name | data type | min length | max length | unique | null allowed | default     | additionals | validation regex |
|------------|-----------|------------|------------|--------|--------------|-------------|-------------|------------------|
|username    | String    | 3          | 64         | true   | false        | not defined |             | `^.{3,64}$`        |
|email       | String    | 6          | 255        | false  | true         | NULL        |             | `^(?!.{256,})\w+([.-]?\w+)@\w+([.-]?\w+)(.\w{2,3})+$` |
|password    | String    | 6          | 255        | false  | false        | not defined | min 1 number| `^(?=.*[A-Za-z])(?=.*\d)[A-Za-z\d]{6,}$` |

# Routes<a name="routes"></a>
## Routes general<a name="routes-general"></a>

**Endpoint:** `/api/`  
**Body data type:** `json`  

### Authentication<a name="authentication"></a>
For authentication, a cookie named `accessToken` has to be set with the token you receive by calling `/api/login/` and `/api/register/` as value.


### Endpoints without authentication<a name="endpoints-without-authentication"></a>
* `/api/login/`
* `/api/register/`
* `/api/username/`

***

## User management<a name="user-management"></a>


### Register a new user<a name="user-register"></a>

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

### User login<a name="user-login"></a>

**Endpoint:** `/api/login`  
**Login token required:** no  
**Method:** `POST`  
**Returns:** Signed token for login and verification

**Required body data:**  
`username`: User's unique name  
`password`: User's password


***

### User existence check<a name="user-existence-check"></a>

**Endpoint:** `/api/username/check/<username>`  
**Notice**: Replace `<username>` in URI with username to check  
**Login token required:** no  
**Method:** `GET`  
**Returns:** JSON if username exists or not  
**Required body data:** none  
**Example:**  
```
{
    "exists": false
}
```


***

##  List management<a name="list-management"></a>

### Overview of all lists<a name="list-overview"></a>
Shows all lists the user is participating

**Endpoint:** `/api/shoppinglist`  
**Login token required:** yes  
**Method:** `GET`  
**Returns:** Array of all lists with *id*, *name*, if list is *deleted* and the *count* of different items on it  
**Required body data:** none  
**Example:**  
```
[
    {
        "id": 1,
        "name": "Test",
        "deleted": false,
        "itemsCount": 1
    }
]
```

***

### Creating a new list<a name="list-creation"></a>
Creates a new shopping list with the user as owner

**Endpoint:** `/api/shoppinglist`  
**Login token required:** yes  
**Method:** `POST`  
**Returns:** *Status 201* if created successfully  
**Required body data:**  
`listname`: The list's name  

**Optional body data:**  
`alias`: The user's desired alias

**Example:**  
```
{
    "listname": "Test list 1",
    "alias": "Testuser 1"
}
```