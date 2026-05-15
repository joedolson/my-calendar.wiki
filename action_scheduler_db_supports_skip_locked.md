
Filter whether the database supports the SKIP LOCKED modifier for queries.

## Auto-generated Example

```php
add_filter(
   'action_scheduler_db_supports_skip_locked',
    function( bool $is_supported ) {
        // Your code here.
        return $is_supported;
    }
);
```

## Parameters

- *`bool`* `$is_supported` Whether SKIP LOCKED is supported.

## Files

- [src/vendor/action-scheduler/classes/data-stores/ActionScheduler_DBStore.php:1065](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/data-stores/ActionScheduler_DBStore.php#L1065)
```php
apply_filters( 'action_scheduler_db_supports_skip_locked', $is_supported )
```



[← All Hooks](Hooks)
