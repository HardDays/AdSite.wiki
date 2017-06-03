# Register:
**Route:** /register

**Request:** POST

**Headers:** [Content-Type: application/json]

**Body:**
{
"user": {
 "email": "email",
 "password": "password",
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
    "links": null
  }
 "agrements" : ["CJA", "CIF", "Courtier", "IOSB", "Carte_T"], 
 "expertises" : ["credit", "retraite", "placement", "allocation", "epargne", "investissement", 
			  "defiscalisation", "immobilier", "assurance", "investissement_plaisir"],
 "sub_category" : "classique" | "e_brooker" | "fintech" | "crowdfunding" | "lendfunding | "institutionnels"
}
}

**Results:**

* 201 - Ok:

{
  "user": {
    "id": 44,
    "email": "ttttttttttttttt",
    "first_name": null,
    "last_name": null,
    "phone": null,
    "created_at": "2017-06-03T18:39:45.862Z",
    "updated_at": "2017-06-03T18:39:45.862Z"
  },
  "company": {
    "id": 17,
    "name": "sddsds",
    "address": null,
    "other_address": null,
    "email": null,
    "phone": null,
    "opening_times": null,
    "company_id": null,
    "description": null,
    "links": null,
    "created_at": "2017-06-03T18:39:45.910Z",
    "updated_at": "2017-06-03T18:39:45.910Z",
    "logo_file_name": null,
    "logo_content_type": null,
    "logo_file_size": null,
    "logo_updated_at": null,
    "user_id": 44,
    "sub_category_id": 1
  }
}

* 422 - Wrong parameters