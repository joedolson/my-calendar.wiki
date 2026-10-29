
Filter WP_User_Query arguments in `mc_get_users()`.

## Auto-generated Example

```php
add_filter(
   'mc_filter_user_arguments',
    function(
        array $args,
        array $count,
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
- *`array`* `$count` The counts of total users by type.
- `string` $group Either 'authors' or 'hosts'. Other variable names: `$group`

## Files

- [includes/general-utilities.php:450](https://github.com/joedolson/my-calendar/blob/master/includes/general-utilities.php#L450)
```php
apply_filters( 'mc_filter_user_arguments', $args, $count, $group )
```



[← All Hooks](Hooks)
