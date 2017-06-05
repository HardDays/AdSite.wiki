# Get all: 
**Route:** /ads/all

**Request:** GET

**Headers:** [Authorization: token]

**Params:** ?offset=1&limit=10&title=title&description=descr&address=addr&c_type=both&sub_category=fintech&expertises[]=credit&expertises[]=retraite&agrements[]=CJA&agrements[]=CIF&user_id=1

all parameters are optional, possible values for category, exp., agrement, c_type look in user registration

**Results:**

* 200 - Ok:
`"{

  ads": [

  {

    "id": 1,

    "title": "abcd",

    "description": "kek",

    "address": null,

    "user_id": 67,

    "c_type_id": 3,

    "sub_category_id": 3,

    "created_at": "2017-06-04T18:31:44.671Z",

    "updated_at": "2017-06-04T18:31:44.671Z",

    "sub_category": "fintech",

    "agrements": [],

    "expertises": []

  },

...

]

}
`

# Get info ad: 
**Route:** /ads/info/:id

**Request:** GET

**Headers:** [Authorization: token]

**Results:**

* 200 - Ok:

{

  "id": 1,

  "title": "abcd",

  "description": "kek",

  "address": null,

  "user_id": 67,

  "c_type_id": 3,

  "sub_category_id": 3,

  "created_at": "2017-06-04T18:31:44.671Z",

  "updated_at": "2017-06-04T18:31:44.671Z",

  "sub_category": "fintech",

  "agrements": [],

  "expertises": []

}

* 401 - Unauthorized

* 403 - Forbidden

* 404 - Not found

# Create
**Route:** /ads/create

**Request:** POST

**Headers:** [Authorization: token]

**Body:**

`
{

"ad":{ 
  
   "title": "abcd", 
   
   "description" : "kek"

}

}
`

**Results:**

* 200 - Ok:

{

  "id": 1,

  "title": "abcd",

  "description": "kek",

  "address": null,

  "user_id": 67,

  "c_type_id": 3,

  "sub_category_id": 3,

  "created_at": "2017-06-04T18:31:44.671Z",

  "updated_at": "2017-06-04T18:31:44.671Z",

  "sub_category": "fintech",

  "agrements": [],

  "expertises": []

}

* 401 - Unauthorized

* 403 - Forbidden

# Update
**Route:** /ads/update/:id

**Request:** PUT

**Headers:** [Authorization: token]

**Body:**

`
{

"ad":{ 
  
   "title": "abcd", 
   
   "description" : "kek"

}

}
`

**Results:**

* 200 - Ok:

{

  "id": 1,

  "title": "abcd",

  "description": "kek",

  "address": null,

  "user_id": 67,

  "c_type_id": 3,

  "sub_category_id": 3,

  "created_at": "2017-06-04T18:31:44.671Z",

  "updated_at": "2017-06-04T18:31:44.671Z",

  "sub_category": "fintech",

  "agrements": [],

  "expertises": []

}

* 401 - Unauthorized

* 403 - Forbidden

* 404 - Not found

# Delete
**Route:** /ads/delete/:id

**Request:** DELETE

**Headers:** [Authorization: token]

**Results:**

* 204 - Ok, deleted

* 401 - Unauthorized

* 403 - Forbidden

* 404 - Not found


