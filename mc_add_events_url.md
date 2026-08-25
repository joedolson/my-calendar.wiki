
Filter URL displayed for 'Add Event' link in adminbar. Return empty value to disable.

## Auto-generated Example

```php
add_filter(
   'mc_add_events_url',
    function( string $url ) {
        // Your code here.
        return $url;
    }
);
```

## Parameters

- *`string`* `$url` Admin URL for adding events.

## Returns

`string` 

## Files

- [my-calendar-core.php:1372](https://github.com/joedolson/my-calendar/blob/master/my-calendar-core.php#L1372)
```php
apply_filters( 'mc_add_events_url', admin_url( 'admin.php?page=my-calendar' ) )
```

- [my-calendar-core.php:1447](https://github.com/joedolson/my-calendar/blob/master/my-calendar-core.php#L1447)
```php
apply_filters( 'mc_add_events_url', admin_url( 'admin.php?page=my-calendar' ) )
```



[← All Hooks](Hooks)
