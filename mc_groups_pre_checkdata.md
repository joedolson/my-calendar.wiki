
Filter posted event group data prior to running event data checks.

## Auto-generated Example

```php
add_filter(
   'mc_groups_pre_checkdata',
    function(
        {array} $post,
        {string} $action
    ) {
        // Your code here.
        return $post;
    },
    10,
    2
);
```

## Parameters

- *`{array}`* `$post` POST data.
- *`{string}`* `$action` Type of action running.(add, edit, or copy.)

## Returns

`{array}` 

## Files

- [src/my-calendar-group-manager.php:638](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-group-manager.php#L638)
```php
apply_filters( 'mc_groups_pre_checkdata', $post, $action )
```



[← All Hooks](Hooks)
