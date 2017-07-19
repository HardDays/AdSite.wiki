# Get by id:
**Route:** /images/info/:id

**Request:** GET

**Headers:** [Authorization: token]

**Results:**

* 200 - Ok

`{
    "id": 1,

    "base64": "aadssaddsaads",

    "created_at": "2017-06-03T13:41:19.778Z",

    "updated_at": "2017-06-03T13:41:19.778Z",

}`

* 404 - Not found

* 401 - Unauthorized

* 403 - Forbidden
