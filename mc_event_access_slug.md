
Filter event access taxonomy slug. Default 'mc-event-access'.

## Auto-generated Example

```php
add_filter(
   'mc_event_access_slug',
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

- [src/includes/post-types.php:393](https://github.com/joedolson/my-calendar/blob/master/src/includes/post-types.php#L393)
```php
apply_filters( 'mc_event_access_slug', 'mc-event-access' )
```



[← All Hooks](Hooks)
