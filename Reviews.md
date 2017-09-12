# Get all: 
**Route:** /reviews/all

**Request:** GET

**Results:**

* 200 - Ok:
`

[

   {

    "id": 1,

    "title": "abcd",

    "body" : "body",

    "author": "name",

    "created_at": "2017-06-04T18:31:44.671Z",

    "updated_at": "2017-06-04T18:31:44.671Z",

    "user_id" : 123
  
  },

...

]

`

# Get info ad: 
**Route:** /reviews/info/:id

**Request:** GET

**Results:**

* 200 - Ok:

{

   "id": 1,

    "title": "abcd",

    "body" : "body",

    "author": "name",

    "created_at": "2017-06-04T18:31:44.671Z",

    "updated_at": "2017-06-04T18:31:44.671Z",

    "user_id" : 123
}

* 401 - Unauthorized

* 404 - Not found

# Create
**Route:** /reviews/create

**Request:** POST

**Headers:** [Authorization: token]

**Body:**
`
{

    "title": "abcd",

    "body" : "body",

    "author": "name"
}
`

**Results:**

* 200 - Ok:

{

   "id": 1,

    "title": "abcd",

    "body" : "body",

    "author": "name",

    "created_at": "2017-06-04T18:31:44.671Z",

    "updated_at": "2017-06-04T18:31:44.671Z",

    "user_id" : 123

}

* 401 - Unauthorized

* 403 - Forbidden

# Update
**Route:** /reviews/update/:id

**Request:** PUT

**Headers:** [Authorization: token]

**Body:**

`
{

    "title": "abcd",

    "body" : "body",

    "author": "name",

}
`

**Results:**

* 200 - Ok:

{

  "id": 1,

    "title": "abcd",

    "body" : "body",

    "author": "name",

    "created_at": "2017-06-04T18:31:44.671Z",

    "updated_at": "2017-06-04T18:31:44.671Z",

    "user_id" : 123,
}

* 401 - Unauthorized

* 403 - Forbidden

* 404 - Not found

# Delete
**Route:** /reviews/delete/:id

**Request:** DELETE

**Headers:** [Authorization: token]

**Results:**

* 204 - Ok, deleted

* 401 - Unauthorized

* 403 - Forbidden

* 404 - Not found


