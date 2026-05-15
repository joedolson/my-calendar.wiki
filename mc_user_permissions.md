
Filter permissions for users editing a category.

## Auto-generated Example

```php
add_filter(
   'mc_user_permissions',
    function(
        {array},
        {int} $category,
        {int} $user
    ) {
        // Your code here.
        return {array};
    },
    10,
    3
);
```

## Parameters

- `{array}` $permissions User meta data for this user's category permissions. Other variable names: `$permissions`
- *`{int}`* `$category` Category ID.
- *`{int}`* `$user` User ID.

## Returns

`{array}` Array of categories this user can edit.

## Files

- [src/my-calendar-event-manager.php:1145](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-event-manager.php#L1145)
```php
apply_filters( 'mc_user_permissions', $permissions, $category, $user )
```



[← All Hooks](Hooks)
