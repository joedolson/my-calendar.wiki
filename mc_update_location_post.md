
Executed an action when a location post is updated.

## Auto-generated Example

```php
add_filter(
   'mc_update_location_post',
    function(
        int $post_id,
        array $post,
        array $data,
        int $location_id
    ) {
        // Your code here.
        return $post_id;
    },
    10,
    4
);
```

## Parameters

- *`int`* `$post_id` Post ID.
- *`array`* `$post` POST Array of data sent to create post.
- *`array`* `$data` Data for this location.
- *`int`* `$location_id` Location ID.

## Files

- [my-calendar-locations.php:134](https://github.com/joedolson/my-calendar/blob/master/my-calendar-locations.php#L134)
```php
apply_filters( 'mc_update_location_post', $post_id, $post, $data, $location_id )
```



[← All Hooks](Hooks)
