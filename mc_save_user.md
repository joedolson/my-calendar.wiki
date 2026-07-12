
Execute action when saving My Calendar data in a user profile.

## Auto-generated Example

```php
add_action(
   'mc_save_user',
    function(
        object $int,
        array $_POST
    ) {
        // Your code here.
    },
    10,
    2
);
```

## Parameters

- *`object`* `$int` Edited user ID.
- *`array`* `$_POST` POST data.

## Files

- [my-calendar-categories.php:1063](https://github.com/joedolson/my-calendar/blob/master/my-calendar-categories.php#L1063)
```php
do_action( 'mc_save_user', $edit_id, $_POST )
```



[← All Hooks](Hooks)
