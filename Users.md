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

# Get by id:
**Route:** /users/<id>

**Request:** GET

**Headers:** [Authorization: token]

**Results:**

`{
    "id": 7,
    "email": "admin",
    "first_name": null,
    "last_name": null,
    "phone": null,
    "created_at": "2017-06-03T13:41:19.778Z",
    "updated_at": "2017-06-03T13:41:19.778Z"
}`

* 200 - Ok

* 404 - Not found

* 401 - Unauthorized

