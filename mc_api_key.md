
Filter to control access to the event API. Default 'true'.
API key can be defined in settings, or handled via alternate means.

## Auto-generated Example

```php
add_filter(
   'mc_api_key',
    function( bool $api_key ) {
        // Your code here.
        return $api_key;
    }
);
```

## Parameters

- *`bool`* `$api_key` Return true to allow access. Use filter to control or limit access.

## Returns

`bool` 

## Files

- [my-calendar-api.php:34](https://github.com/joedolson/my-calendar/blob/master/my-calendar-api.php#L34)
```php
apply_filters( 'mc_api_key', true )
```



[← All Hooks](Hooks)
