
Filter to test access to the event API. Default 'true'.

## Auto-generated Example

```php
add_filter(
   'mc_api_key',
    function( {bool} $api_key ) {
        // Your code here.
        return $api_key;
    }
);
```

## Parameters

- *`{bool}`* `$api_key` Return true to allow access. Use filter to control or limit access.

## Returns

`{bool}` 

## Files

- [src/my-calendar-api.php:33](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-api.php#L33)
```php
apply_filters( 'mc_api_key', true )
```



[← All Hooks](Hooks)
