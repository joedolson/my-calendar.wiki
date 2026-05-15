
Execute custom bulk actions.

## Auto-generated Example

```php
add_action(
   'mc_do_bulk_actions',
    function(
        string $action,
        array $ids
    ) {
        // Your code here.
    },
    10,
    2
);
```

## Parameters

- *`string`* `$action` Declared action.
- *`array`* `$ids` Array of event IDs being requested.

## Files

- [src/my-calendar-event-manager.php:114](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-event-manager.php#L114)
```php
do_action( 'mc_do_bulk_actions', $action, $ids )
```



[← All Hooks](Hooks)
