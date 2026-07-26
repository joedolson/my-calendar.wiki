
Filter choices available for location accessibility services.

## Auto-generated Example

```php
add_filter(
   'mc_location_access_choices',
    function( array $location_access ) {
        // Your code here.
        return $location_access;
    }
);
```

## Parameters

- *`array`* `$location_access` Array of location choices (numeric keys, string values.)

## Returns

`array` 

## Files

- [includes/deprecated.php:190](https://github.com/joedolson/my-calendar/blob/master/includes/deprecated.php#L190)
```php
apply_filters( 'mc_location_access_choices', $location_access )
```



[← All Hooks](Hooks)
