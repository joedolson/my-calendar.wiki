
Executed an action when a location's post is deleted.

## Auto-generated Example

```php
add_action(
   'mc_delete_location_posts',
    function(
        int $location_id,
        int $post
    ) {
        // Your code here.
    },
    10,
    2
);
```

## Parameters

- *`int`* `$location_id` Location deleted.
- *`int`* `$post` Post ID.

## Files

- [my-calendar-locations.php:266](https://github.com/joedolson/my-calendar/blob/master/my-calendar-locations.php#L266)
```php
do_action( 'mc_delete_location_posts', $location_id, $post )
```



[← All Hooks](Hooks)
