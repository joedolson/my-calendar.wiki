
Add custom column table headers to Location Manager.

## Auto-generated Example

```php
add_filter(
   'mc_location_manager_headers',
    function( {string} $headers ) {
        // Your code here.
        return $headers;
    }
);
```

## Parameters

- *`{string}`* `$headers` HTML output. Appends HTML in the end column of the location manager table row.

## Returns

`{string}` 

## Files

- [src/my-calendar-location-manager.php:375](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-location-manager.php#L375)
```php
apply_filters( 'mc_location_manager_headers', '' )
```



[← All Hooks](Hooks)
