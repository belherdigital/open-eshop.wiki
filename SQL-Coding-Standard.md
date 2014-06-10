#SQL coding standard for OC 2.0

= Common =

No usage of camel case, *everything lower case*.

To separate words usage of underscore symbol *_*.

Default charset and collation ‘utf8’.



= Table names =

    * Always plural (when need)
    * Prefix {{{prefix_table_name}}}
    * Examples
        * Simple table: oc_users
        * 1-N relation table: oc_user_categories
        * N-M relation table: oc_users_locations


= Fields =

    * Singular (except when they’re plural... i.e. glasses)
    * Descriptive to the content
    * Default NULL, if is numeric 0
    * If type DATE default CURRENT_TIMESTAMP
    * Varchar for any variable data < 255
    * Text for huge amount (remember can’t create index at InnoDB, try to avoid text type)
    * If needed, comment (about structure)

= Primary Key *PK* =

    * Singular
    * Autoincrement
    * id_[table_name_singular]
    * SELECT id_user FROM users
    * Ex: id_user → id_user_payment



= Foreign Key fields *FK* =

    * id_[foreign_table_name_singular]
    * SELECT u.id_user FROM  users u JOIN site s ON u.id_site = s.id_site WHERE s.id_site = 1
    * Ex: id_site_categories
    
= Indexes *IK* =

    * [table_name]_IK_[field_name] [more than one AND]
    * EX: oc_posts_IK_id_user_AND_id_post 



= FK index name =

    * [current_table_name]_FK_[foreign_primary_key_field]_AT_[foreign_table_name]
   *  Ex: users_FK_id_site_AT_sites



= Unique index name =

    [table_name]_UK_[field_name] [more than one AND]
    EX: oc_posts_UK_id_user_AND_id_post 