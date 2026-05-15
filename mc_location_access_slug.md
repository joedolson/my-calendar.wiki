
Filter location access taxonomy slug. Default 'mc-location-access'.

## Auto-generated Example

```php
add_filter(
   'mc_location_access_slug',
    function( {string} $slug ) {
        // Your code here.
        return $slug;
    }
);
```

## Parameters

- *`{string}`* `$slug` Default slug.

## Returns

`{string}` 

## Files

- [src/includes/post-types.php:417](https://github.com/joedolson/my-calendar/blob/master/src/includes/post-types.php#L417)
```php
apply_filters( 'mc_location_access_slug', 'mc-location-access' )
```



[← All Hooks](Hooks)
