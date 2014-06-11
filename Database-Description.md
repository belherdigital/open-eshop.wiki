# Open eShop Database Description

![](http://i.imgur.com/L9hWdht.png)

Currently Open eShop uses 17 tables.

##### Table of Contents

* [oe_roles](#table-oe_roles)
* [oe_access](#table-oe_access)
* [oe_users](#table-oe_users)
* [oe_categories](#table-oe_categories)
* [oe_visits](#table-oe_visits)
* [oe_config](#table-oe_config)
* [oe_content](#table-oe_content)
* [oe_products](#table-oe_products)
* [oe_orders](#table-oe_orders)
* [oe_licenses](#table-oe_licenses)
* [oe_downloads](#table-oe_downloads)
* [oe_tickets](#table-oe_tickets)
* [oe_coupons](#table-oe_coupons)
* [oe_posts](#table-oe_posts)
* [oe_forums](#table-oe_forums)
* [oe_reviews](#table-oe_reviews)
* [oe_affiliates](#table-oe_affiliates)

<a id="Table:_oe_roles"></a>
## Table oe_roles

Roles that can be assigned to users.

### Fields

<dl>
  <dt>id_role</dt>
  <dd>Unique field used as identifier.</dd>
  <dt>name</dt>
  <dd>Role name. Must be unique.</dd>
  <dt>description</dt>
  <dd>Short role description.</dd>
  <dt>date_created</dt>
  <dd>Timestamp *** in other tables called created TODO refactor.</dd>
</dl>

### Usage

Roles are used to manage user access to Open eShop components. Roles can be added, edited or removed at `/oc-panel/role`.

### Relations

Each user has a role assigned.

### Version

1.0 or higher.

### Schema

| Field        | Type             | Null | Key | Default           | Extra          |
|--------------|------------------|------|-----|-------------------|----------------|
| id_role      | int(10) unsigned |      | PRI |                   | auto_increment |
| name         | varchar(45)      | YES  | UNI | NULL              |                |
| description  | varchar(245)     | YES  |     | NULL              |                |
| date_created | timestamp        |      |     | current_timestamp |                |

#### Indexes

| Keyname          | Type    | Cardinality | Field   |
|------------------|---------|-------------|---------|
| PRIMARY          | PRIMARY | 3           | id_role |
| oe_roles_UK_name | UNIQUE  | None        | name    |

<a id="Table:_oe_access"></a>
## Table oe_access

Access to Open eShop components according to the role.

### Fields

<dl>
  <dt>id_access</dt>
  <dd>Unique field used as identifier.</dd>
  <dt>id_role</dt>
  <dd>ID of the rol.</dd>
  <dd>Roles are defined in oe_roles table.</dd>
  <dt>access</dt>
  <dd>Here you specify the controller you want to give access. ex: controller.* gives permissions to all the action in the controller. controller.actionname gives only permission to the function "actionname" in controller "controller".</dd>
</dl>

### Usage

Table used to manage access to Open eShop components according to the role. Component access can be edited at `/oc-panel/role` after editing a role.

### Relations

Each role has defined access to components.

### Version

1.0 or higher.

### Schema

| Field     | Type             | Null | Key | Default | Extra          |
|-----------|------------------|------|-----|---------|----------------|
| id_access | int(10) unsigned |      | PRI |         | auto_increment |
| id_role   | int(10) unsigned |      |     |         |                |
| access    | varchar(100)     |      |     |         |                |

#### Indexes

| Keyname | Type    | Cardinality | Field     |
|---------|---------|-------------|-----------|
| PRIMARY | PRIMARY | 8           | id_access |

<a id="Table:_oe_users"></a>
## Table oe_users

Information about all users registered.

### Fields

<dl>
  <dt>id_user</dt>
  <dd>Unique field used as identifier.</dd>
  <dt>name</dt>
  <dd>name of the user</dd>
  <dt>seoname</dt>
  <dd>SEO friendly name of the user.</dd>
  <dd>Must be unique.</dd>
  <dt>email</dt>
  <dd>Email of the user.</dd>
  <dd>Must be unique.</dd>
  <dt>paypal_email</dt>
  <dd>Paypal email of the user for payments.</dd>
  <dt>password</dt>
  <dd>Hashed password of the user.</dd>
  <dd>Password is encripted in the DB on save of the model.</dd>
  <dt>status</dt>
  <dd>Status of the user.</dd>
  <dd>0 user inactive.</dd>
  <dd>1 user active.</dd>
  <dd>5 user tagged as spam.</dd>
  <dt>id_role</dt>
  <dd>The role ID assigned to the user.</dd>
  <dd>Roles are defined in oe_roles table.</dd>
  <dt>created</dt>
  <dd>Date and time of user creation.</dd>
  <dt>last_modified</dt>
  <dd>Date last time the user was modified.</dd>
  <dt>logins</dt>
  <dd>Number of times user has logged.</dd>
  <dt>last_login</dt>
  <dd>Date and time of the last time the user logged.</dd>
  <dt>last_ip</dt>
  <dd>IP address of the last time the user logged.</dd>
  <dd>Stored as Long.</dd>
  <dt>user_agent</dt>
  <dd>Sha1 hashed user agent of the user.</dd>
  <dt>token</dt>
  <dd>Unique token for user autologin.</dd>
  <dt>token_created</dt>
  <dd>Date and time of token creation.</dd>
  <dt>token_expires</dt>
  <dd>Date and time of token expiration.</dd>
  <dt>hybridauth_provider_name</dt>
  <dd>Name of the provider if user logged using "Social Login".</dd>
  <dt>hybridauth_provider_uid</dt>
  <dd>User provider identifier using "Social Login".</dd>
  <dt>signature</dt>
  <dd>Email signature of the user.</dd>
</dl>

### Usage

Table used to manage all users registered. Users can be added, edited or removed at `/oc-panel/user`.

### Relations

Each user has a role assigned.

### Version

1.0 or higher.

### Schema

| Field                    | Type             | Null | Key     | Default           | Extra          |
|--------------------------|------------------|------|---------|-------------------|----------------|
| id_user                  | int(10) unsigned |      | PRI     |                   | auto_increment |
| name                     | varchar(145)     | YES  |         | NULL              |                |
| seoname                  | varchar(145)     | YES  | UNI     | NULL              |                |
| email                    | varchar(145)     |      | UNI     |                   |                |
| paypal_email             | varchar(145)     | YES  |         | NULL              |                |
| password                 | varchar(64)      |      |         |                   |                |
| status                   | int(1)           |      |         | 0                 |                |
| id_role                  | int(10) unsigned | YES  |         | 1                 |                |
| created                  | timestamp        |      |         | current_timestamp |                |
| last_modified            | datetime         | YES  |         | NULL              |                |
| logins                   | int(10) unsigned |      |         | 0                 |                |
| last_login               | datetime         | YES  |         | NULL              |                |
| last_ip                  | float            | YES  |         | NULL              |                |
| user_agent               | varchar(40)      | YES  |         | NULL              |                |
| token                    | varchar(40)      | YES  | UNI     | NULL              |                |
| token_created            | datetime         | YES  |         | NULL              |                |
| token_expires            | datetime         | YES  |         | NULL              |                |
| hybridauth_provider_name | varchar(40)      | YES  | UNI PT1 | NULL              |                |
| hybridauth_provider_uid  | varchar(245)     | YES  | UNI PT2 | NULL              |                |
| signature                | varchar(245)     | YES  |         | NULL              |                |

#### Indexes

| Keyname                      | Type    | Cardinality | Field                                                 |
|------------------------------|---------|-------------|-------------------------------------------------------|
| PRIMARY                      | PRIMARY | 1           | id_user                                               |
| oe_users_UK_email            | UNIQUE  | 1           | email                                                 |
| oe_users_UK_token            | UNIQUE  | 1           | token                                                 |
| oe_users_UK_seoname          | UNIQUE  | 1           | seoname                                               |
| oe_users_UK_provider_AND_uid | UNIQUE  | 1 <br> 1    | hybridauth_provider_name <br> hybridauth_provider_uid |

<a id="Table:_oe_categories"></a>
## Table oe_categories

Categories that can be assigned to products.

### Fields

<dl>
  <dt>id_category</dt>
  <dd>Unique field used as identifier.</dd>
  <dt>name</dt>
  <dd>Name of the category.</dd>
  <dt>order</dt>
  <dd>Assigned display order of the category.</dd>
  <dt>created</dt>
  <dd>Date and time of category creation.</dd>
  <dt>id_category_parent</dt>
  <dd>If category is a child category, ID of the category parent, 0 if not.</dd>
  <dt>parent_deep</dt>
  <dd>Sublevel number of the category from category parent.</dd>
  <dt>seoname</dt>
  <dd>SEO friendly name of the category.</dd>
  <dd>Must be unique.</dd>
  <dt>description</dt>
  <dd>Short category description.</dd>
</dl>

### Usage

Categories can be added, edited or removed at `/oc-panel/category`.

### Relations

Each product has a category assigned.

### Version

1.0 or higher.

### Schema

| Field              | Type               | Null | Key | Default           | Extra                       |
|--------------------|--------------------|------|-----|-------------------|-----------------------------|
| id_category        | int(10) (unsigned) |      | PRI |                   | auto_increment              |
| name               | varchar(145)       |      |     |                   |                             |
| order              | int(2) (unsigned)  |      |     | 0                 |                             |
| created            | timestamp          |      |     | current_timestamp | on update current_timestamp |
| id_category_parent | int(10) (unsigned) |      |     | 0                 |                             |
| parent_deep        | int(2) (unsigned)  |      |     | 0                 |                             |
| seoname            | varchar(145)       |      | UNI |                   |                             |
| description        | varchar(255)       | YES  |     | NULL              |                             |

#### Indexes

| Keyname                   | Type    | Cardinality | Field       |
|---------------------------|---------|-------------|-------------|
| PRIMARY                   | PRIMARY | 1           | id_category |
| oe_categories_IK_seo_name | UNIQUE  | 1           | seoname     |

<a id="Table:_oe_visits"></a>
## Table oe_visits

Log product visits.

### Fields

<dl>
  <dt>id_visit</dt>
  <dd>Unique field used as identifier.</dd>
  <dt>id_product</dt>
  <dd>ID of the product visited.</dd>
  <dd>Products are defined in oe_products table.</dd>
  <dt>id_user</dt>
  <dd>User ID who visited the product page.</dd>
  <dd>Only if logged in.</dd>
  <dt>id_affiliate</dt>
  <dd>Afilliate ID if visit comes from a afilliate.</dd>
  <dt>created</dt>
  <dd>Date and time of the visit.</dd>
  <dt>ip_address</dt>
  <dd>IP address of the visit.</dd>
</dl>

### Usage

Table used to generate statistics.

### Relations

Each visit is assigned to a product.

### Version

1.0 or higher.

### Schema

| Field        | Type               | Null | Key | Default           | Extra          |
|--------------|--------------------|------|-----|-------------------|----------------|
| id_visit     | int(10) (unsigned) |      | PRI |                   | auto_increment |
| id_product   | int(10) (unsigned) | YES  | IND | NULL              |                |
| id_user      | int(10) (unsigned) | YES  | IND | NULL              |                |
| id_affiliate | int(10) (unsigned) | YES  | IND | NULL              |                |
| created      | timestamp          |      |     | current_timestamp |                |
| ip_address   | float              | YES  |     | NULL              |                |

#### Indexes

| Keyname                 | Type    | Cardinality | Field      |
|-------------------------|---------|-------------|------------|
| PRIMARY                 | PRIMARY | 0           | id_visit   |
| oe_visits_IK_id_user    | INDEX   | none        | id_user    |
| oe_visits_IK_id_product | INDEX   | none        | id_product |

<a id="Table:_oe_config"></a>
## Table oe_config

Configuration settings are stored in table oe_config.

### Fields

<dl>
  <dt>group_name</dt>
  <dd>Each configuration belongs to a group name.</dd>
  <dt>config_key</dt>
  <dd>Unique configuration key used as identifier.</dd>
  <dt>config_value</dt>
  <dd>Configuration value.</dd>
</dl>

### Usage

Table used to store all configuration settings. General configuration located at `oc-panel/settings/general`. Payments configuration located at `oc-panel/settings/payment`. Email configuration located at `oc-panel/settings/email`. Product configuration located at `oc-panel/settings/product`. Affiliates configuration located at `oc-panel/settings/affiliates`.

### Relations

None.

### Version

1.0 or higher.

### Schema

| Field        | Type         | Null | Key | Default | Extra |
|--------------|--------------|------|-----|---------|-------|
| group_name   | varchar(128) |      |     |         |       |
| config_key   | varchar(128) |      |     |         |       |
| config_value | float        | YES  |     | NULL    |       |

#### Indexes

| Keyname                                | Type    | Cardinality | Field          |
|----------------------------------------|---------|-------------|----------------|
| PRIMARY                                | PRIMARY | 80          | config_key     |
| oe_config_IK_group_name_AND_config_key | UNIQUE  | none<br>80  | group_name<br>config_key     |

<a id="Table:_oe_content"></a>
## Table oe_content

Information about all pages, FAQs and email templates created.

### Fields

<dl>
  <dt>id_content</dt>
  <dd>Unique field used as identifier.</dd>
  <dt>locale</dt>
  <dd>Locale assigned to content.</dd>
  <dt>order</dt>
  <dd>Assigned display order of the content post</dd>
  <dd>Only for pages.</dd>
  <dt>title</dt>
  <dd>Name of the content post.</dd>
  <dt>seotitle</dt>
  <dd>SEO friendly name of the content post</dd>
  <dd>Must be unique.</dd>
  <dt>description</dt>
  <dd>Full description of the content post.</dd>
  <dt>from_email</dt>
  <dd>Email address used to send emails</dd>
  <dd>Only for emails.</dd>
  <dt>created</dt>
  <dd>Date and time of content creation.</dd>
  <dt>type</dt>
  <dd>Type of content, can be page, email or help.</dd>
  <dd>email – content is an email template.</dd>
  <dd>help – content is a FAQ.</dd>
  <dt>status</dt>
  <dd>Status of the content post.</dd>
  <dd>0 is inactive.</dd>
  <dd>1 is active.</dd>
</dl>

### Usage

Pages can be added, edited, removed or change status at `/oc-panel/content/page`. Email templates can be added, edited, removed at `/oc-panel/content/email`. FAQ can be added, edited, removed or change status at `/oc-panel/content/help`.

### Relations

None.

### Version

1.0 or higher.

### Schema

| Field       | Type                    | Null | Key | Default           | Extra                       |
|-------------|-------------------------|------|-----|-------------------|-----------------------------|
| id_content  | int(10) unsigned        |      | PRI |                   | auto_increment              |
| locale      | varchar(8)              |      |     | en_US             |                             |
| order       | int(2) unsigned         |      |     | 0                 |                             |
| title       | varchar(145)            |      |     |                   |                             |
| seotitle    | varchar(145)            |      |     |                   |                             |
| description | text                    | YES  |     | NULL              |                             |
| from_email  | varchar(145)            | YES  |     | NULL              |                             |
| created     | timestamp               |      |     | current_timestamp | on update current_timestamp |
| type        | enum(page, email, help) |      |     |                   |                             |
| status      | tinyint(1)              |      |     | 0                 |                             |

#### Indexes

| Keyname | Type    | Cardinality | Field      |
|---------|---------|-------------|------------|
| PRIMARY | PRIMARY | 11          | id_content |

<a id="Table:_oe_products"></a>
## Table oe_products

Information about all products created.

### Fields

<dl>
  <dt>id_product</dt>
  <dd>Unique field used as identifier.</dd>
  <dt>id_user</dt>
  <dd>User ID who created the product.</dd>
  <dt>id_category</dt>
  <dd>Category ID assigned to the product.</dd>
  <dt>title</dt>
  <dd>Title of the product.</dd>
  <dt>seotitle</dt>
  <dd>SEO friendly title of the product.</dd>
  <dd>Must be unique.</dd>
  <dt>skins</dt>
  <dd>Comma separated product skins.</dd>
  <dt>url_demo</dt>
  <dd>URL of product demo.</dd>
  <dt>description</dt>
  <dd>Full description of the product.</dd>
  <dt>email_purchase_notes</dt>
  <dd>Notes that user will receive by email when complete purchase.</dd>
  <dt>version</dt>
  <dd>Product version.</dd>
  <dt>currency</dt>
  <dd>Currency used for price.</dd>
  <dt>price</dt>
  <dd>Product price.</dd>
  <dt>price_offer</dt>
  <dd>Price used as an offer.</dd>
  <dt>offer_valid</dt>
  <dd>Offer experiation date.</dd>
  <dt>featured</dt>
  <dd>Date until the product will be featured.</dd>
  <dt>created</dt>
  <dd>Date and time when product was added.</dd>
  <dt>updated</dt>
  <dd><dd>Date and time when product was updated.</dd></dd>
  <dt>status</dt>
  <dd>Prodcut status.</dd>
  <dd>0 is inactive (not displayed).</dd>
  <dd>1 is active.</dd>
  <dt>has_images</dt>
  <dd>If the product has images.</dd>
  <dd>0 if no images, 1 if has at least one image.</dd>
  <dt>file_name</dt>
  <dd>Encoded product file name.</dd>
  <dt>support_days</dt>
  <dd>How many days will have professional support.</dd>  
  <dt>licenses</dt>
  <dd>Numer of licenses for the product.</dd>
  <dt>license_days</dt>
  <dd>How many days the product license will be valid.</dd>
  <dd>NULL - Never expires.</dd>
  <dt>rate</dt>
  <dd>Product rate based on reviews.</dd>
  <dt>affiliate_percentage</dt>
  <dd>Comission percentage that affiliate will have for the product.</dd>
</dl>

### Usage

Prodcuts can be added, edited, removed or change status at `oc-panel/product`.

### Relations

Each product has assigned a user ID and a category ID.

### Version

1.0 or higher.

### Schema

| Field                | Type             | Null | Key | Default           | Extra          |
|----------------------|------------------|------|-----|-------------------|----------------|
| id_product           | int(10) unsigned |      | PRI |                   | auto_increment |
| id_user              | int(10) unsigned | YES  |     | NULL              |                |
| id_category          | int(10) unsigned | YES  |     | NULL              |                |
| title                | varchar(145)     |      |     |                   |                |
| seotitle             | varchar(145)     |      |     |                   |                |
| skins                | varchar(245)     |      |     |                   |                |
| url_demo             | varchar(145)     |      |     |                   |                |
| description          | text             |      |     |                   |                |
| email_purchase_notes | text             |      |     |                   |                |
| version              | varchar(10)      |      |     |                   |                |
| currency             | char(3)          |      |     |                   |                |
| price                | decimal(10,2)    |      |     | 0.00              |                |
| price_offer          | decimal(10,2)    |      |     | 0.00              |                |
| offer_valid          | datetime         | YES  |     | NULL              |                |
| featured             | datetime         | YES  |     | NULL              |                |
| created              | timestamp        |      |     | current_timestamp |                |
| updated              | datetime         | YES  |     | NULL              |                |
| status               | tinyint(1)       |      |     | 0                 |                |
| has_images           | tinyint(1)       |      |     | 0                 |                |
| file_name            | varchar(40)      | YES  |     | NULL              |                |
| support_days         | int(10)          |      |     | 0                 |                |
| licenses             | int(10)          |      |     | 1                 |                |
| license_days         | int(10)          |      |     | 0                 |                |
| rate                 | float(4,2)       | YES  |     | NULL              |                |
| affiliate_percentage | decimal(14,3)    |      |     | 0.000             |                |

#### Indexes

| Keyname                    | Type    | Cardinality | Field       |
|----------------------------|---------|-------------|-------------|
| PRIMARY                    | PRIMARY | 0           | id_product  |
| oe_products_IK_id_user     | INDEX   | none        | id_user     |
| oe_products_IK_id_category | INDEX   | none        | id_category |

<a id="Table:_oe_orders"></a>
## Table oe_orders

Information about all orders generated.

### Fields

<dl>
  <dt>id_order</dt>
  <dd>Unique field used as identifier.</dd>
  <dt>id_user</dt>
  <dd>User ID assigned to the order.</dd>
  <dd>Users are defined in oe_users table.</dd>
  <dt>id_product</dt>
  <dd>Product ID assigned to the order.</dd>
  <dd>Products are defined in oe_prodcuts table.</dd>
  <dt>id_coupon</dt>
  <dd>Coupon ID assigned to the order (if any).</dd>
  <dd>Coupons are defined in oe_coupons table.</dd>
  <dt>paymethod</dt>
  <dd>Payment method.</dd>
  <dt>created</dt>
  <dd>Date and time of order creation.</dd>
  <dt>currency</dt>
  <dd>Currency code used for payment.</dd>
  <dt>amount</dt>
  <dd>Order amount.</dd>
  <dt>ip_address</dt>
  <dd>Client IP address.</dd>
  <dd>Stored as Long.</dd>
  <dt>txn_id</dt>
  <dd>Paypal transaction ID</dd>
  <dt>pay_date</dt>
  <dd>Date and time of order payment.</dd>
  <dt>support_date</dt>
  <dd>Date which support will end.</dd>
  <dt>status</dt>
  <dd>Status of the order.</dd>
  <dd>0 – Default creation status.</dd>
  <dd>1 – Order paid.</dd>
  <dd>5 – Tried to paid but not succeed.</dd>
  <dd>99 – Refunded order.</dd>
  <dt>notes</dt>
  <dd>Order notes</dd>
</dl>

### Usage

Table used to manage orders and payments.

### Relations

Each order has an user and product assigned.

### Version

1.0 or higher.

### Schema

| Field        | Type             | Null | Key | Default           | Extra          |
|--------------|------------------|------|-----|-------------------|----------------|
| id_order     | int(10) unsigned |      | PRI |                   | auto_increment |
| id_user      | int(10) unsigned |      | IND |                   |                |
| id_product   | int(10) unsigned | YES  |     | NULL              |                |
| id_coupon    | int(10) unsigned | YES  |     | NULL              |                |
| paymethod    | varchar(20)      | YES  |     | NULL              |                |
| created      | timestamp        |      |     | current_timestamp |                |
| currency     | char(3)          |      |     |                   |                |
| amount       | decimal(14,3)    |      |     | 0.000             |                |
| ip_address   | float            | YES  |     | NULL              |                |
| txn_id       | varchar(255)     | YES  |     | NULL              |                |
| pay_date     | datetime         | YES  |     | NULL              |                |
| support_date | datetime         | YES  |     | NULL              |                |
| status       | tinyint(1)       |      | IND | 0                 |                |
| notes        | varchar(245)     | YES  |     | NULL              |                |

#### Indexes

| Keyname              | Type    | Cardinality | Field    |
|----------------------|---------|-------------|----------|
| PRIMARY              | PRIMARY | 0           | id_order |
| oe_orders_IK_id_user | INDEX   | none        | id_user  |
| oe_orders_IK_status  | INDEX   | none        | status   |

<a id="Table:_oe_licenses"></a>
## Table oe_licenses

Store licenses generated for each purchase.

### Fields

<dl>
  <dt>id_license</dt>
  <dd>Unique field used as identifier.</dd>
  <dt>id_product</dt>
  <dd>Product ID associated to the license.</dd>
  <dt>id_user</dt>
  <dd>User ID associated to the license.</dd>
  <dt>id_order</dt>
  <dd>Order ID associated to the license.</dd>
  <dt>license</dt>
  <dd>Unique license string generated to identify the license.</dd>
  <dt>domain</dt>
  <dd>Domain from which the license is being activated.</dd>
  <dt>ip_address</dt>
  <dd>IP address from which the license is being activated or verified.</dd>
  <dt>created</dt>
  <dd>License creation time.</dd>
  <dt>active_date</dt>
  <dd>Time when license was activated.</dd>
  <dt>valid_date</dt>
  <dd>Time when the license will no longer valid.</dd>
  <dt>license_check_date</dt>
  <dd>Last time license was verified.</dd>
  <dd>Status of the license.</dd>
  <dd>0 is inactive.</dd>
  <dd>1 is active.</dd>
</dl>

### Usage

Table used to manage licenses generated by product purchases.

### Relations

Each license has a product ID, User ID and Order ID associated.

### Version

1.0 or higher.

### Schema

| Field              | Type             | Null | Key | Default           | Extra          |
|--------------------|------------------|------|-----|-------------------|----------------|
| id_license         | int(10) unsigned |      | PRI |                   | auto_increment |
| id_product         | int(10) unsigned |      |     |                   |                |
| id_user            | int(10) unsigned |      | IND |                   |                |
| id_order           | int(10) unsigned |      |     |                   |                |
| license            | varchar(40)      | YES  | UNI | NULL              |                |
| domain             | varchar(255)     | YES  |     | NULL              |                |
| ip_address         | float            | YES  |     | NULL              |                |
| created            | timestamp        |      |     | current_timestamp |                |
| active_date        | datetime         | YES  |     | NULL              |                |
| valid_date         | datetime         | YES  |     | NULL              |                |
| license_check_date | datetime         | YES  |     | NULL              |                |
| status             | tinyint(1)       |      |     | 0                 |                |

#### Indexes

| Keyname                | Type    | Cardinality | Field      |
|------------------------|---------|-------------|------------|
| PRIMARY                | PRIMARY | 0           | id_license |
| oe_licenses_UK_license | INDEX   | none        | license    |
| oe_licenses_IK_id_user | INDEX   | none        | id_user    |

<a id="Table:_oe_downloads"></a>
## Table oe_downloads

Log user's product downloads.

### Fields

<dl>
  <dt>id_download</dt>
  <dd>Unique field used as identifier.</dd>
  <dt>id_order</dt>
  <dd>Order ID associated to the download.</dd>
  <dt>id_user</dt>
  <dd>User ID who downloaded the product.</dd>
  <dt>created</dt>
  <dd>Date and time of product downlaod.</dd>
  <dt>ip_address</dt>
  <dd>IP address who downloaded the product.</dd>
</dl>

### Usage

Log everytime a user downloaded his product.

### Relations

Each download has an user and order assigned.

### Version

1.0 or higher.

### Schema

| Field       | Type             | Null | Key | Default           | Extra          |
|-------------|------------------|------|-----|-------------------|----------------|
| id_download | int(10) unsigned |      | PRI |                   | auto_increment |
| id_order    | int(10) unsigned |      | IND |                   |                |
| id_user     | int(10) unsigned |      | IND |                   |                |
| created     | timestamp        |      |     | current_timestamp |                |
| ip_address  | float            | YES  |     | NULL              |                |

#### Indexes

| Keyname                  | Type    | Cardinality | Field       |
|--------------------------|---------|-------------|-------------|
| PRIMARY                  | PRIMARY | 0           | id_download |
| oe_downloads_IK_id_user  | INDEX   | none        | id_user     |
| oe_downloads_IK_id_order | INDEX   | none        | id_order    |

<a id="Table:_oe_tickets"></a>
## Table oe_tickets

Stores support tickets and replies.

### Fields

<dl>
  <dt>id_ticket</dt>
  <dd>Unique field used as identifier.</dd>
  <dt>id_ticket_parent</dt>
  <dd>If ticket is a reply, ID of ticket parent. 0 if not.</dd>
  <dt>id_product</dt>
  <dd>Product ID assigned to the ticket.</dd>
  <dt>id_order</dt>
  <dd>Order ID assigned to the ticket.</dd>
  <dt>id_user</dt>
  <dd>User ID assigned to the ticket.</dd>
  <dt>id_user_support</dt>
  <dd>User ID of the agent assigned to the ticket.</dd>
  <dt>title</dt>
  <dd>Title for the ticket.</dd>
  <dt>description</dt>
  <dd>Description for the ticket.</dd>
  <dt>created</dt>
  <dd>Date and time of user creation.</dd>
  <dt>read_date</dt>
  <dd>Time when ticket was read.</dd>
  <dt>ip_address</dt>
  <dd>IP Address of user created the ticket in Long.</dd>
  <dt>status</dt>
  <dd>Ticket status.</dd>
  <dd>0 - Default status.</dd>
  <dd>1 - Support read the ticket.</dd>
  <dd>5 - Waiting for an answer, support anwered.</dd>
  <dd>10 - Ticket closed.</dd>
</dl>

### Usage

Table used to manage support tickets

### Relations

Each ticket has a product ID, order ID and user ID.

### Version

1.0 or higher.

### Schema

| Field            | Type             | Null | Key | Default           | Extra          |
|------------------|------------------|------|-----|-------------------|----------------|
| id_ticket        | int(10) unsigned |      | PRI |                   | auto_increment |
| id_ticket_parent | int(10) unsigned | YES  | IND | NULL              |                |
| id_product       | int(10) unsigned |      | IND |                   |                |
| id_order         | int(10) unsigned |      |     |                   |                |
| id_user          | int(10) unsigned |      | IND |                   |                |
| id_user_support  | int(10) unsigned | YES  |     | NULL              |                |
| title            | varchar(145)     |      |     |                   |                |
| description      | text             | YES  |     |                   |                |
| created          | timestamp        |      |     | current_timestamp |                |
| read_date        | datetime         | YES  |     | NULL              |                |
| ip_address       | float            | YES  |     | NULL              |                |
| status           | tinyint(1)       |      |     | 0                 |                |

#### Indexes

| Keyname                        | Type    | Cardinality | Field            |
|--------------------------------|---------|-------------|------------------|
| PRIMARY                        | PRIMARY | 0           | id_ticket        |
| oe_tickets_IK_id_user          | INDEX   | none        | id_user          |
| oe_tickets_IK_id_ticket_parent | INDEX   | none        | id_ticket_parent |
| oe_tickets_IK_id_product       | INDEX   | none        | id_product       |

<a id="Table:_oe_coupons"></a>
## Table oe_coupons

Information about product coupons created.

### Fields

<dl>
  <dt>id_coupon</dt>
  <dd>Unique field used as identifier.</dd>
  <dt>id_product</dt>
  <dd>Product ID associated to coupon.</dd>
  <dt>name</dt>
  <dd>Name for the coupon.</dd>
  <dt>notes</dt>
  <dd>Coupon notes.</dd>
  <dt>discount_amount</dt>
  <dd>Fixed discount amount to be applied.</dd>
  <dt>discount_percentage</dt>
  <dd>Discount percentage to be applied.</dd>
  <dt>number_coupons</dt>
  <dd>Number of coupons to apply discount.</dd>
  <dt>valid_date</dt>
  <dd>Coupon valid date.</dd>
  <dt>created</dt>
  <dd>Date and time of coupon creation.</dd>
  <dt>status</dt>
  <dd>Status of the coupon.</dd>
  <dd>0 is inactive.</dd>
  <dd>1 is active.</dd>
</dl>

### Usage

Coupons can be added, edited, removed or change status at `oc-panel/coupon`.

### Relations

Each coupon has assigned a Product ID.

### Version

1.0 or higher.

### Schema

| Field               | Type             | Null | Key | Default           | Extra          |
|---------------------|------------------|------|-----|-------------------|----------------|
| id_coupon           | int(10) unsigned |      | PRI |                   | auto_increment |
| id_product          | int(10) unsigned | YES  |     | NULL              |                |
| name                | varchar(145)     |      | UNI |                   |                |
| notes               | varchar(245)     | YES  |     | NULL              |                |
| discount_amount     | decimal(14,3)    |      |     | 0.000             |                |
| discount_percentage | decimal(14,3)    |      |     | 0.000             |                |
| number_coupons      | int(10)          | YES  |     | NULL              |                |
| valid_date          | datetime         | YES  |     | NULL              |                |
| created             | timestamp        |      |     | current_timestamp |                |
| status              | tinyint(1)       |      |     | 0                 |                |

#### Indexes

| Keyname            | Type    | Cardinality | Field       |
|--------------------|---------|-------------|-------------|
| PRIMARY            | PRIMARY | 0           | id_download |
| oe_coupons_UK_name | UNIQUE  | 0           | name        |

<a id="Table:_oe_posts"></a>
## Table oe_posts

Stores Blog Posts and Forum Topics/Replies depending on the information.

### Fields

<dl>
  <dt>id_post</dt>
  <dd>Unique field used as identifier.</dd>
  <dt>id_user</dt>
  <dd>User ID who created the forum topic or blog post.</dd>
  <dt>id_post_parent</dt>
  <dd>Topic ID assigned to the forum post or 0 if it's a topic.</dd>
  <dt>id_forum</dt>
  <dd>Forum ID assigned to the forum topic/reply. If NULL is a Blog Post.</dd>
  <dt>title</dt>
  <dd>Title of the forum/blog topic.</dd>
  <dt>seotitle</dt>
  <dd>SEO friendly title of the forum or blog topic.</dd>
  <dd>Must be unique.</dd>
  <dt>description</dt>
  <dd>Full description of the forum or blog.</dd>
  <dt>created</dt>
  <dd>Date and time of forum topic/blog creation.</dd>
  <dt>ip_address</dt>
  <dd>IP address who created the forum topic/blog.</dd>
  <dt>status</dt>
  <dd>Status</dd>
  <dd>0 is inactive. 1 is active.</dd>
</dl>

### Usage

Forum topics can be edited, removed at `/oc-panel/topic` or in the front end. Blog can be added or edited at `/oc-panel/blog`.

### Relations

Each forum topic has an user and forum assigned.

### Version

1.0 or higher.

### Schema

| Field          | Type             | Null | Key | Default           | Extra          |
|----------------|------------------|------|-----|-------------------|----------------|
| id_post        | int(10) unsigned |      | PRI |                   | auto_increment |
| id_user        | int(10) unsigned |      | IND |                   |                |
| id_post_parent | int(10) unsigned | YES  | IND | NULL              |                |
| id_forum       | int(10) unsigned | YES  | IND | NULL              |                |
| title          | varchar(245)     |      |     |                   |                |
| seotitle       | varchar(245)     |      | UNI |                   |                |
| description    | text             |      |     |                   |                |
| created        | timestamp        |      |     | current_timestamp |                |
| ip_address     | float            | YES  |     | NULL              |                |
| status         | tinyint(1)       |      |     | 0                 |                |

#### Indexes

| Keyname                    | Type    | Cardinality | Field          |
|----------------------------|---------|-------------|----------------|
| PRIMARY                    | PRIMARY | 0           | id_post        |
| oe_posts_UK_seotitle       | UNIQUE  | 0           | seotitle       |
| oe_posts_IK_id_user        | INDEX   | none        | id_user        |
| oe_posts_IK_id_post_parent | INDEX   | none        | id_post_parent |
| oe_posts_IK_id_forum       | INDEX   | none        | id_forum       |

<a id="Table:_oe_forums"></a>
## Table oe_forums

Forums that can be assigned to forum posts.

### Fields

<dl>
  <dt>id_forum</dt>
  <dd>Unique field used as identifier.</dd>
  <dt>name</dt>
  <dd>Name of the forum.</dd>
  <dt>order</dt>
  <dd>Assigned display order of the forum.</dd>
  <dt>created</dt>
  <dd>Date and time of forum creation.</dd>
  <dt>id_forum_parent</dt>
  <dd>If forum is a child forum, ID of the forum parent, 0 if not.</dd>
  <dt>parent_deep</dt>
  <dd>Sublevel number of the forum from forum parent.</dd>
  <dt>seoname</dt>
  <dd>SEO friendly name of the forum.</dd>
  <dd>Must be unique.</dd>
  <dt>description</dt>
  <dd>Short forum description.</dd>
</dl>

### Usage

Forums can be added, edited or removed at `/oc-panel/forum`.

### Relations

Each forum post has a forum assigned.

### Version

1.0 or higher.

### Schema

| Field           | Type             | Null | Key | Default           | Extra          |
|-----------------|------------------|------|-----|-------------------|----------------|
| id_forum        | int(10) unsigned |      | PRI |                   | auto_increment |
| name            | varchar(145)     |      |     |                   |                |
| order           | int(2) unsigned  |      |     | 0                 |                |
| created         | timestamp        |      |     | current_timestamp |                |
| id_forum_parent | int(10) unsigned |      |     | 0                 |                |
| parent_deep     | int(2) unsigned  |      |     | 0                 |                |
| seoname         | varchar(145)     |      | UNI |                   |                |
| description     | varchar(255)     | YES  |     | NULL              |                |

#### Indexes

| Keyname               | Type    | Cardinality | Field    |
|-----------------------|---------|-------------|----------|
| PRIMARY               | PRIMARY | 0           | id_forum |
| oe_forums_IK_seo_name | UNIQUE  | none        | seoname  |

<a id="Table:_oe_reviews"></a>
## Table oe_reviews

Store user submitted product reviews.

### Fields

<dl>
  <dt>id_review</dt>
  <dd>Unique field used as identifier.</dd>
  <dt>id_user</dt>
  <dd>User ID who submitted the review.</dd>
  <dt>id_order</dt>
  <dd>Order ID associated to the review.</dd>
  <dt>id_product</dt>
  <dd>Product ID associated to the review.</dd>
  <dt>rate</dt>
  <dd>Rate submitted with the review.</dd>
  <dd>5 is the maximum rate.</dd>
  <dt>description</dt>
  <dd>Short review description.</dd>
  <dt>created</dt>
  <dd>When the review was submitted.</dd>
  <dt>ip_address</dt>
  <dd>IP adresss who submitted the review.</dd>
  <dt>status</dt>
  <dd>Review status.</dd>
  <dd>0 inactive</dd>
  <dd>1 active</dd>
</dl>

### Usage

A user can add a review to his purchase from his purchases panel.

### Relations

Each forum post has a user, order and product assigned.

### Version

1.0 or higher.

### Schema

| Field       | Type             | Null | Key | Default           | Extra          |
|-------------|------------------|------|-----|-------------------|----------------|
| id_review   | int(10) unsigned |      | PRI |                   | auto_increment |
| id_user     | int(10) unsigned |      | IND |                   |                |
| id_order    | int(10) unsigned |      | IND |                   |                |
| id_product  | int(10) unsigned |      | IND |                   |                |
| rate        | int(2) unsigned  |      |     | 0                 |                |
| description | varchar(1000)    |      |     |                   |                |
| created     | timestamp        |      |     | current_timestamp |                |
| ip_address  | float            | YES  |     | NULL              |                |
| status      | tinyint(1)       |      |     | 0                 |                |

#### Indexes

| Keyname                  | Type    | Cardinality | Field      |
|--------------------------|---------|-------------|------------|
| PRIMARY                  | PRIMARY | 0           | id_review  |
| oe_reviews_IK_id_user    | INDEX   | none        | id_user    |
| oe_reviews_IK_id_order   | INDEX   | none        | id_order   |
| oe_reviews_IK_id_product | INDEX   | none        | id_product |

<a id="Table:_oe_affiliates"></a>
## Table oe_affiliates

Stores information about affiliates commissions.

### Fields

<dl>
  <dt>id_affiliate</dt>
  <dd>Unique field used as identifier.</dd>
  <dt>id_user</dt>
  <dd>User ID associated to the commission.</dd>
  <dt>id_order</dt>
  <dd>Order ID associated to the commission.</dd>
  <dt>id_order_payment</dt>
  <dd>Order ID associated to commission payment.</dd>
  <dt>id_product</dt>
  <dd>Product ID associated to the commission.</dd>
  <dt>percentage</dt>
  <dd>Comission percentage.</dd>
  <dd>Same as product affiliate percentage.</dd>
  <dt>amount</dt>
  <dd>Commission for the affiliate.</dd>
  <dt>currency</dt>
  <dd>Amount currency.</dd>
  <dd>Same as product currency.</dd>
  <dt>created</dt>
  <dd>Date which commission was generated.</dd>
  <dt>date_to_pay</dt>
  <dd>Date which affiliate will get paid.</dd>
  <dt>date_paid</dt>
  <dd>Date which affiliate received payment.</dd>
  <dt>ip_address</dt>
  <dd>IP address who made product purchase.</dd>
  <dt>status</dt>
  <dd>Status of the commission.</dd>
  <dd>0 - Created.</dd>
  <dd>1 - Paid.</dd>
  <dd>5 - Tried to paid but not succeed.</dd>
  <dd>66 - Fraud.</dd>
  <dd>99 - Money Refunded.</dd>
</dl>

### Usage

Table used to manage generated affiliate commissions including payments.

### Relations

Each commission has a user, order and product assigned.

### Version

1.0 or higher.

### Schema

| Field            | Type             | Null | Key | Default           | Extra          |
|------------------|------------------|------|-----|-------------------|----------------|
| id_affiliate     | int(10) unsigned |      | PRI |                   | auto_increment |
| id_user          | int(10) unsigned |      | IND |                   |                |
| id_order         | int(10) unsigned |      | IND |                   |                |
| id_order_payment | int(10) unsigned | YES  |     | NULL              |                |
| id_product       | int(10) unsigned |      | IND |                   |                |
| percentage       | decimal(14,3)    |      |     | 0.000             |                |
| amount           | decimal(14,3)    |      |     | 0.000             |                |
| currency         | char(3)          |      |     |                   |                |
| created          | timestamp        |      |     | current_timestamp |                |
| date_to_pay      | datetime         | YES  |     | NULL              |                |
| date_paid        | datetime         | YES  |     | NULL              |                |
| ip_address       | float            | YES  |     | NULL              |                |
| status           | tinyint(1)       |      |     | 0                 |                |

#### Indexes

| Keyname                     | Type    | Cardinality | Field        |
|-----------------------------|---------|-------------|--------------|
| PRIMARY                     | PRIMARY | 0           | id_affiliate |
| oe_affiliates_IK_id_user    | INDEX   | none        | id_user      |
| oe_affiliates_IK_id_order   | INDEX   | none        | id_order     |
| oe_affiliates_IK_id_product | INDEX   | none        | id_product   |