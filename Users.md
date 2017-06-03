# Get all: 
**Route:** /users

**Request:** GET

**Headers:** [Authorization: token]

**Results:**

* 200 - Ok:

`{
  {
    "id": 7,
    "email": "admin",
    "first_name": null,
    "last_name": null,
    "phone": null,
    "created_at": "2017-06-03T13:41:19.778Z",
    "updated_at": "2017-06-03T13:41:19.778Z"
  },
}`

* 401 - Unauthorized

* 403 - Forbidden

# Get by id:
**Route:** /users/id

**Request:** GET

**Headers:** [Authorization: token]

**Results:**

* 200 - Ok

`{
    "id": id,
    "email": "admin",
    "first_name": null,
    "last_name": null,
    "phone": null,
    "created_at": "2017-06-03T13:41:19.778Z",
    "updated_at": "2017-06-03T13:41:19.778Z"
}`

* 404 - Not found

* 401 - Unauthorized

* 403 - Forbidden

# Create:
**Route:** /users

**Request:** POST

**Headers:** [Content-Type: application/json]

**Body:**
`{
"user": {
 "email": "email",
 "password": "password",
 "first_name": null,
 "last_name": null,
 "phone": null,
},

"company": {
    "id": id,
    "name": "kek",
    "address": null,
    "other_address": null,
    "email": null,
    "phone": null,
    "opening_times": null,
    "company_id": null,
    "description": null,
    "links": null,
    "sub_category_id": 228
}
}`

Company - optional, for client it not needed

**Results:**

* 200 - Ok

`{"user": {
    "id": id,
    "email": "email",
    "first_name": null,
    "last_name": null,
    "phone": null,
    "created_at": "2017-06-03T13:41:19.778Z",
    "updated_at": "2017-06-03T13:41:19.778Z"
},

"company": {
     "id": 1,
    "name": "kek",
    "address": null,
    "other_address": null,
    "email": null,
    "phone": null,
    "opening_times": null,
    "company_id": null,
    "description": null,
    "links": null,
    "created_at": "2017-06-02T17:26:00.879Z",
    "updated_at": "2017-06-02T17:26:00.879Z",
    "logo_file_name": null,
    "logo_content_type": null,
    "logo_file_size": null,
    "logo_updated_at": null,
    "user_id": 1,
    "sub_category_id": 228
}
}
`

* 422 - Wrong parameters

# Update: 
**Route:** /users/id

**Request:** PUT

**Headers:** [Authorization: token]

**Results:**

* 200 - Ok:

`{
 "user": {
 "email": "email",
 "password": "password",
 "first_name": null,
 "last_name": null,
 "phone": null,
  }
}`

* 401 - Unauthorized

* 403 - Forbidden

# Delete: 
**Route:** /users/id

**Request:** DELETE

**Headers:** [Authorization: token]

**Results:**

* 200 - Ok

* 401 - Unauthorized

* 403 - Forbidden

* 404 - Not found

