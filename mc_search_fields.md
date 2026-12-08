
Customize admin search MATCH columns when db is MyISAM.

## Auto-generated Example

```php
add_filter(
   'mc_search_fields',
    function( string $fields ) {
        // Your code here.
        return $fields;
    }
);
```

## Parameters

- *`string`* `$fields` Comma-separated list of column names.

## Returns

`string` 

## Files

- [my-calendar-locations.php:1601](https://github.com/joedolson/my-calendar/blob/master/my-calendar-locations.php#L1601)
```php
apply_filters( 'mc_search_fields', 'location_label' )
```

- [my-calendar-limits.php:48](https://github.com/joedolson/my-calendar/blob/master/my-calendar-limits.php#L48)
```php
apply_filters( 'mc_search_fields', 'event_title,event_desc,event_short,event_registration' )
```

- [my-calendar-location-manager.php:283](https://github.com/joedolson/my-calendar/blob/master/my-calendar-location-manager.php#L283)
```php
apply_filters( 'mc_search_fields', 'location_label,location_city,location_state,location_region,location_country,location_street,location_street2,location_phone' )
```



[← All Hooks](Hooks)
