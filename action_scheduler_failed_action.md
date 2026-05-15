## Auto-generated Example

```php
add_action(
   'action_scheduler_failed_action',
    function(
        $action_id,
        $timeout
    ) {
        // Your code here.
    },
    10,
    2
);
```

## Parameters

- `$action_id`
- `$timeout`

## Files

- [src/vendor/action-scheduler/classes/ActionScheduler_QueueCleaner.php:226](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/ActionScheduler_QueueCleaner.php#L226)
```php
do_action( 'action_scheduler_failed_action', $action_id, $timeout )
```



[← All Hooks](Hooks)
