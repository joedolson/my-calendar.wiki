
Executed an action when a location post is created.

## Auto-generated Example

```php
add_action(
   'mc_create_location_post',
    function(
        {int} $post_id,
        {array} $post,
        {array} $data,
        {int} $location_id
    ) {
        // Your code here.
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

- [src/my-calendar-locations.php:115](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-locations.php#L115)
```php
do_action( 'mc_create_location_post', $post_id, $post, $data, $location_id )
```



[← All Hooks](Hooks)
