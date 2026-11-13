
Execute an action when a location is saved.

## Auto-generated Example

```php
add_filter(
   'mc_save_location',
    function(
        int|false $results,
        array $add,
        array $post,
        bool $status
    ) {
        // Your code here.
        return $results;
    },
    10,
    4
);
```

## Parameters

- *`int|false`* `$results` Result of database insertion. Row ID or false.
- *`array`* `$add` Array of location parameters to add.
- *`array`* `$post` POST array.
- *`bool`* `$status` Whether the location should be published. Default true.

## Returns

`int` Before priority 10, returns the location ID; after priority 10 returns the location post ID. Sorry.

## Files

- [my-calendar-locations.php:463](https://github.com/joedolson/my-calendar/blob/master/my-calendar-locations.php#L463)
```php
apply_filters( 'mc_save_location', $insert_id, $add, $post, $status )
```



[← All Hooks](Hooks)
