# Get all: 
**Route:** /users/all

**Request:** GET

**Headers:** [Authorization: token]

**Params:** Example: ?offset=1&limit=10&name=nnn&address=addr&other_address=dsdsds&email=mail&opening_times=123&company_id=ff111&c_type=both&sub_categories[]=fintech&sub_category[]=crowdfunding&expertises[]=credit&expertises[]=retraite&agrements[]=CJA&agrements[]=CIF&user_name=vasya petrov&user_email=admim&pcategory[]=comptables

Possible values for

pcategory: 'tous', 'assureurs', 'avocats', 'patrimoine', 'prets', 'comptables', 'notaires', 'immobilier'

c_type: "concepteur" | "conseiller" | "both"

sub_categories, expertises, agrements can have multiple parameters defined via array (example above)

sub_categories: "classique", "e_brooker", "fintech" , "crowdfunding" , "lendfunding , "institutionnels" 

expertises : "credit", "retraite", "placement", "allocation", "epargne", "investissement", "defiscalisation", "immobilier", "assurance", "investissement_plaisir"

agrements : "CJA", "CIF", "Courtier", "IOSB", "Carte_T"

user_name - user space to divide first and last name

**Results:**

* 200 - Ok:

`{

   "total_count" : 123,


  "users": [

  {

    "id": 1,

    "email": "admin",

    "first_name": null,

    "last_name": null,

    "phone": null,

    "created_at": "2017-06-03T13:41:19.778Z",

    "updated_at": "2017-06-03T13:41:19.778Z",

    "pcategory": null,

    "company": {

    "id": 24,

    "name": "sddsds",

    "address": null,

    "other_address": null,

    "email": null,

    "phone": null,

    "opening_times": null,

    "company_id": null,

    "description": null,

    "links": null,

    "created_at": "2017-06-04T10:41:03.401Z",

    "updated_at": "2017-06-04T10:41:03.401Z",

    "image_id": 1,

    "user_id": 7,

    "sub_category_id": 3,

    "c_type_id": 3,

    "c_type": "both",

    "rate" : 4.3,

    "sub_category": "fintech",

    "agrements": [
         "CJA"
    ],

    "expertises": [
      "credit",
      "retraite"
    ]
  }

  },

...
],

"total_count":228

}`


* 401 - Unauthorized

* 403 - Forbidden

# Get my rates:
**Route:** /users/get_my_rates

**Request:** GET

**Headers:** [Authorization: token]


**Results:**

* 200 - Ok

{

[

  {
        "user_id": 1,
        "rate" : 3.3
  }

]

}

# Rate:
**Route:** /users/rate

**Request:** POST

**Headers:** [Authorization: token]

**Body:**

{

"user_id" : 1,

"rate" : 3

}

**Results:**

* 200 - Ok

* 409 - Already voted

* 403 - Unauthorized

* 422 - Wrong parameters

# Unrate:
**Route:** /users/unrate

**Request:** POST

**Headers:** [Authorization: token]

**Body:**

{

"user_id" : 1

}

**Results:**

* 204 - Ok

* 403 - Unauthorized

* 422 - Wrong parameters

# Like:
**Route:** /users/like

**Request:** POST

**Headers:** [Authorization: token]

**Body:**

{

"user_id" : 1

}

**Results:**

* 200 - Ok

* 409 - Already voted

* 403 - Unauthorized

* 422 - Wrong parameters

# Unlike:
**Route:** /users/unlike

**Request:** POST

**Headers:** [Authorization: token]

**Body:**

{

"user_id" : 1

}

**Results:**

* 200 - Ok

* 403 - Unauthorized

* 422 - Wrong parameters

# Get my likes:
**Route:** /users/get_my_likes

**Request:** GET

**Headers:** [Authorization: token]


**Results:**

* 200 - Ok

{

[

  {
        "user_id": 1
  },

]

}

* 403 - Unauthorized

* 422 - Wrong parameters

# Get by id:
**Route:** /users/info/:id

**Request:** GET

**Headers:** [Authorization: token]

**Results:**

* 200 - Ok

`{
    "id": 1,

    "email": "admin",

    "first_name": null,

    "last_name": null,

    "phone": null,

    "created_at": "2017-06-03T13:41:19.778Z",

    "updated_at": "2017-06-03T13:41:19.778Z",

    "company": {

    "id": 24,

    "name": "sddsds",

    "address": null,

    "other_address": null,

    "email": null,

    "phone": null,

    "opening_times": null,

    "company_id": null,

    "description": null,

    "links": null,

    "created_at": "2017-06-04T10:41:03.401Z",

    "updated_at": "2017-06-04T10:41:03.401Z",

    "image_id": 1,

    "user_id": 7,

    "sub_category_id": 3,

    "c_type_id": 3,

    "c_type": "both",

    "sub_category": "fintech"

     "agrements": [
         "CJA"
    ],

    "expertises": [
      "credit",
      "retraite"
    ]
  }

}`

* 404 - Not found

* 401 - Unauthorized

* 403 - Forbidden

# Get my info:
**Route:** /users/my_info

**Request:** GET

**Headers:** [Authorization: token]

**Results:**

* 200 - Ok

`{
    "id": 1,

    "email": "admin",

    "first_name": null,

    "last_name": null,

    "phone": null,

    "created_at": "2017-06-03T13:41:19.778Z",

    "updated_at": "2017-06-03T13:41:19.778Z",

    "company": {

    "id": 24,

    "name": "sddsds",

    "address": null,

    "other_address": null,

    "email": null,

    "phone": null,

    "opening_times": null,

    "company_id": null,

    "description": null,

    "links": null,

    "created_at": "2017-06-04T10:41:03.401Z",

    "updated_at": "2017-06-04T10:41:03.401Z",

    "image_id": 1,

    "user_id": 7,

    "sub_category_id": 3,

    "c_type_id": 3,

    "c_type": "both",

    "sub_category": "fintech"

     "agrements": [
         "CJA"
    ],

    "expertises": [
      "credit",
      "retraite"
    ]
  }

}`

* 404 - Not found

* 401 - Unauthorized

* 403 - Forbidden

# Create:
**Route:** /users/create

**Request:** POST

**Headers:** [Content-Type: application/json]

**Body:**

`{

  "user": {

    "email": "admin",

    "password" : "password",

    "first_name": null,

    "last_name": null,

    "phone": null,

    "pcategory": 'tous' | 'assureurs' | 'avocats' | 'patrimoine' | 'prets' | 'comptables' | 'notaires' | 'immobilier' | null

  },

 "company": {

    "name": "sddsds",

    "address": null,

    "other_address": null,

    "email": null,

    "phone": null,

    "opening_times": null,

    "company_id": null,

    "description": null,

    "links": null,

    "base64" : "bsdsadsad2",

    "c_type": "concepteur" | "conseiller" | "both",

    "sub_category": "classique" | "e_brooker" | "fintech" | "crowdfunding" | "lendfunding | "institutionnels",

  }

 "expertises" : ["credit", "retraite", "placement", "allocation", "epargne", "investissement", "defiscalisation", "immobilier", "assurance", "investissement_plaisir"]

"agrements" : ["CJA", "CIF", "Courtier", "IOSB", "Carte_T"]

}`

company, agrements, expertises - optional, if it's investor user

**Results:**

* 201 - Created

`{
    "id": 1,

    "email": "admin",

    "first_name": null,

    "last_name": null,

    "phone": null,

    "created_at": "2017-06-03T13:41:19.778Z",

    "updated_at": "2017-06-03T13:41:19.778Z",

    "company": {

    "id": 24,

    "name": "sddsds",

    "address": null,

    "other_address": null,

    "email": null,

    "phone": null,

    "opening_times": null,

    "company_id": null,

    "description": null,

    "links": null,

    "created_at": "2017-06-04T10:41:03.401Z",

    "updated_at": "2017-06-04T10:41:03.401Z",

    "image_id": 1,

    "user_id": 7,

    "sub_category_id": 3,

    "c_type_id": 3,

    "c_type": "both",

    "sub_category": "fintech"

    "agrements": [
         "CJA"
    ],

    "expertises": [
      "credit",
      "retraite"
    ]

  }

}`

* 422 - Wrong parameters

# Change password: 
**Route:** /users/change_password

**Request:** PUT

**Headers:** [Authorization: token]

**Body:**

`{

  "old_password" : "ssddsds",  
  "new_password" : "dsdssdds"

}`

**Results:**

* 200 - Ok:

`{

  "user": {

    "email": "admin",

    "first_name": null,

    "last_name": null,

    "phone": null,

  },

`{
    "id": 1,

    "email": "admin",

    "first_name": null,

    "last_name": null,

    "phone": null,

    "created_at": "2017-06-03T13:41:19.778Z",

    "updated_at": "2017-06-03T13:41:19.778Z",

    "company": {

    "id": 24,

    "name": "sddsds",

    "address": null,

    "other_address": null,

    "email": null,

    "phone": null,

    "opening_times": null,

    "company_id": null,

    "description": null,

    "links": null,

    "created_at": "2017-06-04T10:41:03.401Z",

    "updated_at": "2017-06-04T10:41:03.401Z",

    "image_id": 1,

    "user_id": 7,

    "sub_category_id": 3,

    "c_type_id": 3,

    "c_type": "both",

    "sub_category": "fintech"

    "agrements": [
         "CJA"
    ],

    "expertises": [
      "credit",
      "retraite"
    ]

  }

}`

* 403 -Forbidden

# Update: 
**Route:** /users/update/:id

**Request:** PUT

**Headers:** [Authorization: token]

**Body:**

`{

  "user": {

    "email": "admin",

    "password" : "password",

    "first_name": null,

    "last_name": null,

    "phone": null,

  },

 "company": {

    "name": "sddsds",

    "address": null,

    "other_address": null,

    "email": null,

    "phone": null,

    "opening_times": null,

    "company_id": null,

    "description": null,

    "links": null,

    "base64": "fddfdf",

    "c_type": "concepteur" | "conseiller" | "both",

    "sub_category": "classique" | "e_brooker" | "fintech" | "crowdfunding" | "lendfunding | "institutionnels",

  }

 "expertises" : ["credit", "retraite", "placement", "allocation", "epargne", "investissement", "defiscalisation", "immobilier", "assurance", "investissement_plaisir"]

"agrements" : ["CJA", "CIF", "Courtier", "IOSB", "Carte_T"]

}`

**Results:**

* 200 - Ok:

`{

  "user": {

    "email": "admin",

    "first_name": null,

    "last_name": null,

    "phone": null,

  },

`{
    "id": 1,

    "email": "admin",

    "first_name": null,

    "last_name": null,

    "phone": null,

    "created_at": "2017-06-03T13:41:19.778Z",

    "updated_at": "2017-06-03T13:41:19.778Z",

    "company": {

    "id": 24,

    "name": "sddsds",

    "address": null,

    "other_address": null,

    "email": null,

    "phone": null,

    "opening_times": null,

    "company_id": null,

    "description": null,

    "links": null,

    "created_at": "2017-06-04T10:41:03.401Z",

    "updated_at": "2017-06-04T10:41:03.401Z",

    "image_id": 1,

    "user_id": 7,

    "sub_category_id": 3,

    "c_type_id": 3,

    "c_type": "both",

    "sub_category": "fintech"

    "agrements": [
         "CJA"
    ],

    "expertises": [
      "credit",
      "retraite"
    ]

  }

}`


* 401 - Unauthorized

* 403 - Forbidden

# Delete: 
**Route:** /users/delete/:id

**Request:** DELETE

**Headers:** [Authorization: token]

**Results:**

* 204 - Ok, no content

* 401 - Unauthorized

* 403 - Forbidden

* 404 - Not found

