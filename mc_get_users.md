
Bypass mc_get_users return value when getting users in My Calendar.

## Auto-generated Example

```php
add_filter(
   'mc_get_users',
    function(
        bool $return,
        string,
        int $blog_id
    ) {
        // Your code here.
        return $return;
    },
    10,
    3
);
```

## Parameters

- *`bool`* `$return` Default false. Return a non-empty WP_User_Query result to bypass default values.
- `string` $group Either 'authors' or 'hosts'. Other variable names: `$group`
- *`int`* `$blog_id` Site ID (for use in network installs).

## Files

- [src/includes/general-utilities.php:457](https://github.com/joedolson/my-calendar/blob/master/src/includes/general-utilities.php#L457)
```php
apply_filters( 'mc_get_users', false, $group, $blog_id )
```



[← All Hooks](Hooks)
