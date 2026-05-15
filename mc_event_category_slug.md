
Filter event category taxonomy slug. Default 'mc-event-category'.

## Auto-generated Example

```php
add_filter(
   'mc_event_category_slug',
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

- [src/includes/post-types.php:372](https://github.com/joedolson/my-calendar/blob/master/src/includes/post-types.php#L372)
```php
apply_filters( 'mc_event_category_slug', 'mc-event-category' )
```



[← All Hooks](Hooks)
