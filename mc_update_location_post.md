
Executed an action when a location post is updated.

## Auto-generated Example

```php
add_filter(
   'mc_update_location_post',
    function(
        {int} $post_id,
        {array} $post,
        {array} $data,
        {int} $location_id
    ) {
        // Your code here.
        return $post_id;
    },
    10,
    4
);
```

## Parameters

- *`{int}`* `$post_id` Post ID.
- *`{array}`* `$post` POST Array of data sent to create post.
- *`{array}`* `$data` Data for this location.
- *`{int}`* `$location_id` Location ID.

## Files

- [src/my-calendar-locations.php:61](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-locations.php#L61)
```php
apply_filters( 'mc_update_location_post', $post_id, $_POST, $data, $location_id )
```



[← All Hooks](Hooks)
