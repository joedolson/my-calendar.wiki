## Auto-generated Example

```php
add_action(
   'action_scheduler_unexpected_shutdown',
    function(
        $action_id,
        $error
    ) {
        // Your code here.
    },
    10,
    2
);
```

## Parameters

- `$action_id`
- `$error`

## Files

- [src/vendor/action-scheduler/classes/ActionScheduler_FatalErrorMonitor.php:91](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/ActionScheduler_FatalErrorMonitor.php#L91)
```php
do_action( 'action_scheduler_unexpected_shutdown', $this->action_id, $error )
```



[← All Hooks](Hooks)
