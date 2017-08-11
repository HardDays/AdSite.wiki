# Get all: 
**Route:** /news/all

**Request:** GET

**Headers:** [Authorization: token]

**Params:** ?title=bbb&description=aaa&limit=10&offset=1, optional

**Results:**

* 200 - Ok:
`"[

  {

    "id": 1,

    "title": "abcd",

    "user_id" : 1,

    "description": "kek",

    "created_at": "2017-06-04T18:31:44.671Z",

    "updated_at": "2017-06-04T18:31:44.671Z"
  },

...

]

`

# Get info ad: 
**Route:** /news/info/:id

**Request:** GET

**Headers:** [Authorization: token]

**Results:**

* 200 - Ok:

{

  "id": 1,

  "title": "abcd",
  
  "user_id" : 1,

  "description": "kek",

  "created_at": "2017-06-04T18:31:44.671Z",

  "updated_at": "2017-06-04T18:31:44.671Z"
}

* 401 - Unauthorized

* 403 - Forbidden

* 404 - Not found

# Create
**Route:** /news/create

**Request:** POST

**Headers:** [Authorization: token]

**Body:**

`
{

  
   "title": "abcd", 
   
   "description" : "kek"

}
`

**Results:**

* 200 - Ok:

{

  "id": 1,

  "title": "abcd",

  "description": "kek",

  "user_id": 67,

  "created_at": "2017-06-04T18:31:44.671Z",

  "updated_at": "2017-06-04T18:31:44.671Z"

}

* 401 - Unauthorized

* 403 - Forbidden

# Update
**Route:** /news/update/:id

**Request:** PUT

**Headers:** [Authorization: token]

**Body:**

`
{


  
   "title": "abcd", 
   
   "description" : "kek"



}
`

**Results:**

* 200 - Ok:

{

  "id": 1,

  "title": "abcd",

  "description": "kek",

  "user_id": 1,

  "created_at": "2017-06-04T18:31:44.671Z",

  "updated_at": "2017-06-04T18:31:44.671Z"

}

* 401 - Unauthorized

* 403 - Forbidden

* 404 - Not found

# Delete
**Route:** /news/delete/:id

**Request:** DELETE

**Headers:** [Authorization: token]

**Results:**

* 204 - Ok, deleted

* 401 - Unauthorized

* 403 - Forbidden

* 404 - Not found


