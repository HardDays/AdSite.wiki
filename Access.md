# Get user access: 
**Route:** /access/user_access/:id

**Request:** GET

**Headers:** [Authorization: token]

**Results:**

* 200 - Ok:

["can_create_ads", "can_view_ads", "can_delete_ads", "can_update_ads", "can_create_users", "can_view_users", "can_delete_users", "can_update_users", "can_create_user_access", "can_view_user_access", "can_delete_user_access", "can_update_user_access", "can_crud_reviews"]

* 401 - Unauthorized

* 403 - Forbidden

# Get my access: 
**Route:** /access/my_access

**Request:** GET

**Headers:** [Authorization: token]

**Results:**

* 200 - Ok:

["can_create_ads", "can_view_ads", "can_delete_ads", "can_update_ads", "can_create_users", "can_view_users", "can_delete_users", "can_update_users", "can_create_user_access", "can_view_user_access", "can_delete_user_access", "can_update_user_access", "can_crud_reviews"]

* 401 - Unauthorized

* 403 - Forbidden

# Grant admin access: 
**Route:** /access/grant_admin_access/<user_id>

**Request:** POST

**Headers:** [Authorization: token]

**Results:**

* 200 - Ok:

* 401 - Unauthorized

* 403 - Forbidden

* 404 - Not found

# Grant user access: 
**Route:** /access/grant_user_access/<user_id>

**Request:** POST

**Headers:** [Authorization: token]

**Results:**

* 200 - Ok:

* 401 - Unauthorized

* 403 - Forbidden

* 404 - Not found
