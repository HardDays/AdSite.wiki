# Get all: 
**Route:** /ads/all

**Request:** GET

**Headers:** [Authorization: token]

**Params:** ?**Params:** Example: ?offset=1&limit=10&title=nnn&description=ffff&address=fff&c_type=both&sub_categories[]=fintech&sub_category[]=crowdfunding&expertises[]=credit&expertises[]=retraite&agrements[]=CJA&agrements[]=CIF&user_id=1

Possible values for

c_type: "concepteur" | "conseiller" | "both"

sub_categories, expertises, agrements can have multiple parameters defined via array (example above)

sub_categories: "classique", "e_brooker", "fintech" , "crowdfunding" , "lendfunding , "institutionnels" 

expertises : "credit", "retraite", "placement", "allocation", "epargne", "investissement", "defiscalisation", "immobilier", "assurance", "investissement_plaisir"

agrements : "CJA", "CIF", "Courtier", "IOSB", "Carte_T"


**Results:**

* 200 - Ok:
`"{

  "total_count" : 123,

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


