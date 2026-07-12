
Customize the MATCH fields for a MyISAM boolean search query.

## Auto-generated Example

```php
add_filter(
   'mc_search_fields',
    function( string $values ) {
        // Your code here.
        return $values;
    }
);
```

## Parameters

- *`string`* `$values` Comma-separated list of columns.

## Returns

`string` 

## Files

- [my-calendar-locations.php:1466](https://github.com/joedolson/my-calendar/blob/master/my-calendar-locations.php#L1466)
```php
apply_filters( 'mc_search_fields', 'location_label' )
```

- [my-calendar-location-manager.php:289](https://github.com/joedolson/my-calendar/blob/master/my-calendar-location-manager.php#L289)
```php
apply_filters( 'mc_search_fields', 'location_label,location_city,location_state,location_region,location_country,location_street,location_street2,location_phone' )
```

- [my-calendar-limits.php:39](https://github.com/joedolson/my-calendar/blob/master/my-calendar-limits.php#L39)
```php
apply_filters( 'mc_search_fields', 'event_title,event_desc,event_short,event_registration' )
```



[← All Hooks](Hooks)
