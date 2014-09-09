* following [@neo22s' comment (@#issue279)](https://github.com/open-classifieds/open-eshop/pull/279#issuecomment-54114358)

# Add configs into DB for future references

To add configs we can use later with `core::config('group_name.config_key')` 
we do it similarly like this update function in file https://github.com/open-classifieds/open-eshop/blob/master/oc/classes/controller/panel/update.php#L16 thanks to a function called `action_*vv*` with *vv* = current installation version _without .dot_, e.g. for version `1.6`, it gives `function action_16()`

As example, to add configs for future references, it has to be done in `$configs = array` as shown here: https://github.com/open-classifieds/open-eshop/blob/master/oc/classes/controller/panel/update.php#L177

Works Great!

Otherwise, without having to run a new install/refresh, we can do it in DB, as shown by the following SQL example:
```sql
INSERT INTO `oe_config` VALUES (
`group_name` = 'general',
`config_key` = 'cdn_merge_http_requests',
`config_value` = '1') ;
```