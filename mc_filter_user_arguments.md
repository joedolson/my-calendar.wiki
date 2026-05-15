
Filter WP_User_Query arguments in `mc_get_users()`.

## Auto-generated Example

```php
add_filter(
   'mc_filter_user_arguments',
    function(
        array $args,
        int $count,
        string
    ) {
        // Your code here.
        return $args;
    },
    10,
    3
);
```

## Parameters

- *`array`* `$args` Array of arguments.
- *`int`* `$count` The count of total users.
- `string` $group Either 'authors' or 'hosts'. Other variable names: `$group`

## Files

- [src/includes/general-utilities.php:474](https://github.com/joedolson/my-calendar/blob/master/src/includes/general-utilities.php#L474)
```php
apply_filters( 'mc_filter_user_arguments', $args, $count, $group )
```



[← All Hooks](Hooks)
