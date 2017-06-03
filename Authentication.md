# Login: 
**Route:** /auth/login 

**Request:** POST

**Headers:** [Content-Type: application/json]

**Body: **

`{ 
"email": "kek", 
"password": "cheburek"
}`

**Results: **

* 200 - Ok:

`{ 
"token": "token"
}`

* 401 - Unauthorized

# Logout:
**Route:** /auth/logout

**Request:** POST

**Headers:** [Authorization: token]

**Results: **

* 200 - Ok

* 400 - Bad request

