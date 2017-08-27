# Get all: 
**Route:** /news/all

**Request:** GET

**Headers:** [Authorization: token]

**Params:** Example: ?offset=1&limit=10&title=nnn&description=ffff&c_type=both&sub_categories[]=fintech&sub_category[]=crowdfunding&expertises[]=credit&expertises[]=retraite&agrements[]=CJA&agrements[]=CIF&ncategory[]=toutes&ntype[]=premium&subtitle=kek

Possible values for

ncategory: 'toutes', 'finance', 'ecologique', 'immobilier', 'plaisir'

ntype: 'standart', 'premium'

c_type: "concepteur" | "conseiller" | "both"

sub_categories, expertises, agrements can have multiple parameters defined via array (example above)

sub_categories: "classique", "e_brooker", "fintech" , "crowdfunding" , "lendfunding , "institutionnels" 

expertises : "credit", "retraite", "placement", "allocation", "epargne", "investissement", "defiscalisation", "immobilier", "assurance", "investissement_plaisir"

agrements : "CJA", "CIF", "Courtier", "IOSB", "Carte_T"

**Results:**

* 200 - Ok:
`"[

  "total_count" : 123,
   
  "news": {

    "id": 1,

    "title": "abcd",

    "user_id" : 1,

    "description": "kek",

    "created_at": "2017-06-04T18:31:44.671Z",

    "updated_at": "2017-06-04T18:31:44.671Z",

    "image_id" : 123,
   
    "subtitle" : "eewew",

    "links" : "link1, link2, link3",

    "ncategory" : "toutes",

    "ntype" : "standart"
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

    "image_id" : 123,
   
    "subtitle" : "eewew",

    "links" : "link1, link2, link3",

    "ncategory" : "toutes",

    "ntype" : "standart"
}

* 401 - Unauthorized

* 403 - Forbidden

* 404 - Not found

# Create
**Route:** /news/create

**Request:** POST

**Headers:** [Authorization: token]

**Body:**

Possible values for:

ncategory: 'toutes' | 'finance' | 'ecologique' | 'immobilier' | 'plaisir'

ntype: 'standart' | 'premium'

`
{

  
    "title": "abcd", 
   
    "description" : "kek"

    "base64" : "image base 64",
   
    "subtitle" : "eewew",

    "links" : "link1, link2, link3",

    "ncategory" : "toutes",

    "ntype" : "standart"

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

    "image_id" : 123,
   
    "subtitle" : "eewew",

    "links" : "link1, link2, link3",

    "ncategory" : "toutes",

    "ntype" : "standart"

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

     "base64" : "dsdsdsdsddssdds",
   
    "subtitle" : "eewew",

    "links" : "link1, link2, link3",

    "ncategory" : "toutes",

    "ntype" : "standart"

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

   "image_id" : 123,
   
    "subtitle" : "eewew",

    "links" : "link1, link2, link3",

    "ncategory" : "toutes",

    "ntype" : "standart"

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


