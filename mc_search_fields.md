
Customize admin search MATCH columns when db is MyISAM.

## Auto-generated Example

```php
add_filter(
   'mc_search_fields',
    function( {string} $fields ) {
        // Your code here.
        return $fields;
    }
);
```

## Parameters

- *`{string}`* `$fields` Comma-separated list of column names.

## Returns

`{string}` 

## Files

- [src/my-calendar-limits.php:39](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-limits.php#L39)
```php
apply_filters( 'mc_search_fields', 'event_title,event_desc,event_short,event_registration' )
```

- [src/my-calendar-locations.php:1465](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-locations.php#L1465)
```php
apply_filters( 'mc_search_fields', 'location_label' )
```

- [src/my-calendar-location-manager.php:288](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-location-manager.php#L288)
```php
apply_filters( 'mc_search_fields', 'location_label,location_city,location_state,location_region,location_country,location_street,location_street2,location_phone' )
```



[← All Hooks](Hooks)
