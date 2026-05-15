
Filter default calendar post type slugs. Default 'mc-events' for events and 'mc-locations' for locations.

## Auto-generated Example

```php
add_filter(
   'mc_event_slug',
    function( {string} $key ) {
        // Your code here.
        return $key;
    }
);
```

## Parameters

- *`{string}`* `$key` Slug.

## Returns

`{string}` 

## Files

- [src/includes/post-types.php:258](https://github.com/joedolson/my-calendar/blob/master/src/includes/post-types.php#L258)
```php
apply_filters( 'mc_event_slug', $key )
```



[← All Hooks](Hooks)
