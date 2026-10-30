
Filter the fields used to handle MATCH queries in location searches on MyISAM dbs.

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

- *`string`* `$fields` Table columns in locations table.

## Returns

`string` 

## Files

- [my-calendar-location-manager.php:289](https://github.com/joedolson/my-calendar/blob/master/my-calendar-location-manager.php#L289)
```php
apply_filters( 'mc_search_fields', 'location_label,location_city,location_state,location_region,location_country,location_street,location_street2,location_phone' )
```

- [my-calendar-limits.php:48](https://github.com/joedolson/my-calendar/blob/master/my-calendar-limits.php#L48)
```php
apply_filters( 'mc_search_fields', 'event_title,event_desc,event_short,event_registration' )
```

- [my-calendar-locations.php:1464](https://github.com/joedolson/my-calendar/blob/master/my-calendar-locations.php#L1464)
```php
apply_filters( 'mc_search_fields', 'location_label' )
```



[← All Hooks](Hooks)
