
Filter post type arguments for My Calendar locations (mc-locations).

## Auto-generated Example

```php
add_filter(
   'mc_location_post_type_args',
    function( array $loc_arguments ) {
        // Your code here.
        return $loc_arguments;
    }
);
```

## Parameters

- *`array`* `$loc_arguments` Post type arguments.

## Returns

`array` 

## Files

- [includes/post-types.php:148](https://github.com/joedolson/my-calendar/blob/master/includes/post-types.php#L148)
```php
apply_filters( 'mc_location_post_type_args', $loc_arguments )
```



[← All Hooks](Hooks)
