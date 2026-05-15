## Auto-generated Example

```php
add_action(
   'action_scheduler_failed_to_schedule_next_instance',
    function(
        $action_id,
        $e,
        $action
    ) {
        // Your code here.
    },
    10,
    3
);
```

## Parameters

- `$action_id`
- `$e`
- `$action`

## Files

- [src/vendor/action-scheduler/classes/abstracts/ActionScheduler_Abstract_QueueRunner.php:179](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/abstracts/ActionScheduler_Abstract_QueueRunner.php#L179)
```php
do_action( 'action_scheduler_failed_to_schedule_next_instance', $action_id, $e, $action )
```



[← All Hooks](Hooks)
